# `browser-use-go` 项目宪法（AGENTS.md）

> 本文件在每次会话启动时自动加载，所有在此仓库中工作的 Agent 必须无条件遵守以下硬性约束。  
> 完整需求与系统架构见根目录 `DESIGN.md`。

---

## 1. 项目定位

- **目标**：分四个阶段构建一个**真正可用于真实网页任务的单二进制 Go Browser Use 引擎**（CLI + 可嵌入 Go 包），而非一次性实验脚本。
- **唯一设计基线**：`DESIGN.md` 为架构、接口、动作空间与可观测性契约的权威依据；如需调整核心设计，须先与用户确认并同步更新 `DESIGN.md`。

---

## 2. 不可逾越的硬性红线

1. **拒绝黑盒浏览器封装**：严禁引入 `chromedp`、`go-rod/rod`、`playwright-go`、`tebeka/selenium` 等任何高层浏览器自动化库。所有浏览器控制必须基于原生 **Chrome DevTools Protocol (CDP)** 实现。
2. **极简依赖红线**：全项目除 Go 标准库外，**仅允许 2 个外部依赖**：
   - `github.com/coder/websocket`（CDP WebSocket 通信）
   - `golang.org/x/image`（图像缩放与 SoM 绘制）
   - **未经用户明确批准，严禁 `go get` 引入任何第三个外部包**（包括各类 LLM SDK、CLI 框架、日志库等）。
3. **感知与决策路线**：
   - 使用 **多模态识图（SoM 标注图 + 交互元素表 + 正文摘要）+ Gemini REST `Function Calling`**，直连 `net/http`，不引入第三方 SDK。
   - 真实交互走 `Input.dispatchMouseEvent` / `Input.dispatchKeyEvent` / `Input.insertText`（确保 `isTrusted === true`），除非明确用于 `<select>` 等原生控件兜底，否则不用 JS `element.click()` 替代真实点击。
4. **确定性优先于模型自觉**：
   - 页面就绪判定必须使用事件驱动稳定器（`Network` + `Page` + DOM 静默防抖 + 硬超时），禁止用大段固定 `time.Sleep` 敷衍。
   - 安全拦截必须在 `POLICY_CHECK` 阶段由 Go 确定性代码执行（域名策略 + `DOM.getNodeForLocation` 实时反查 + 终端 HITL 确认），绝不依赖模型提示词自觉。
5. **人机校验边界**：不实现任何 CAPTCHA / 反爬绕过逻辑；遇到登录墙、2FA 或人机校验时，统一走 `ask_human` 人工接管流程。

---

## 3. 架构与包依赖纪律

目录结构与包职责固定如下，**严禁循环依赖**：

```text
cmd/runner          # CLI 入口、参数解析、信号处理、运行编排
internal/cdp        # 阶段一：Chromium 生命周期、WS JSON-RPC、输入原语、坐标系换算
internal/perception # 阶段二：截图压缩、AXTree+DOMSnapshot 融合、SoM 绘制、PageState
internal/agent      # 阶段三：Gemini REST 客户端、显式状态机、事件稳定器、滑窗与防环
internal/policy     # 阶段四：域名白/黑名单、高危元素实时反查、HITL 确认
internal/obs        # 贯穿全程：slog、trace.jsonl、meta.json、report.html、Perfetto 导出
```

**允许的依赖方向**：
- `cmd/runner` → `agent`, `perception`, `policy`, `cdp`, `obs`
- `agent` → `perception`, `policy`, `cdp`, `obs`
- `perception` / `policy` → `cdp`, `obs`
- `cdp` → `obs`
- `obs` → 仅依赖 Go 标准库

---

## 4. Go 工程与并发安全准则

1. **地道 Go 与显式错误**：基于 Go 1.23+；禁止忽略 `error`（`_ = err`）；向上传播错误时用 `fmt.Errorf("...: %w", err)` 保留上下文。
2. **全程 `context.Context`**：所有阻塞操作（进程启动、WS 读写、CDP `Call`、HTTP 请求、稳定器等待）必须接收并响应 `ctx.Done()`。
3. **无泄漏与可靠回收**：
   - CDP WebSocket 采用**单读 Goroutine + 并发安全挂起表**模型；连接关闭时必须唤醒所有挂起调用，不得阻塞或泄漏 goroutine。
   - 浏览器退出时按会话模式正确清理：
     - 临时隔离模式：优雅 `Browser.close` → 超时按进程树强杀（Windows `taskkill /T /F` / Unix 进程组）→ 删除临时目录；
     - `--profile-dir` 持久化模式：只关进程，**绝不删除用户目录**；
     - `--cdp-url` 附着模式：只断 WebSocket，**绝不杀外部浏览器进程**。
4. **跨平台兼容**：开发环境为 Windows，但代码须同时兼容 Windows / macOS / Linux（路径用 `filepath`，全选快捷键区分 `Ctrl+A` / `Meta+A`，进程回收分平台构建标签）。
5. **敏感信息与产物隔离**：严禁硬编码 API Key；`runs/` 目录产物与本地 Chrome Profile 不纳入版本控制。

---

## 5. 验证与推进纪律

1. **阶段推进**：严格按 `阶段一 → 阶段二 → 阶段三 → 阶段四` 顺序实现，先完成当前阶段验收标准（见 `DESIGN.md` 第 7 节）再进入下一阶段，不做提前过度抽象。
2. **每次改动必过门禁**：
   - `go build ./...` 编译通过；
   - `go test -race ./...` 全部通过且零竞态告警。
3. **测试优先可控**：核心逻辑（JSON-RPC 多路复用、坐标换算、AXTree/DOMSnapshot 融合、SoM 渲染、状态机跃迁、防环器、策略规则）必须有不依赖外网和真实 API Key 的单元测试；浏览器集成测试使用 `tests/pages/` 下的本地确定性页面。
