# browser-use-go

基于 Go 与 Gemini 的 Browser Use 底层原理学习与实验项目。

## 依赖红线

全项目除 Go 标准库外，仅引入 2 个轻量外部依赖：
- `github.com/coder/websocket`：CDP WebSocket 全双工通信
- `golang.org/x/image`：截图缩放与 SoM（Set-of-Mark）编号标注绘制

## 目录结构

```text
browser-use-go/
├── go.mod
├── cmd/runner/main.go        # 命令行入口与实验开关
├── internal/
│   ├── cdp/                  # 阶段一：进程拉起、WS 客户端、JSON-RPC、输入与截图原语
│   ├── perception/           # 阶段二：截图压缩、DOM 精简、AXTree 解析、SoM 绘制、Token 统计
│   ├── agent/                # 阶段三：Gemini REST 客户端、显式状态机、事件稳定器、防环
│   ├── policy/               # 阶段四：域名白名单、高危元素反查、终端人工确认
│   └── obs/                  # 贯穿全程：CDP 报文日志、trace.jsonl、HTML 回放与 Chrome Trace 导出
├── tests/pages/              # 各阶段本地可控故障/边界 HTML+JS 实验页
└── runs/                     # 实验产物（截图、JSONL 轨迹、HTML 报告）
```

## 常用命令（Go 新手速查）

```powershell
# 编译检查整个项目
go build ./...

# 运行命令行入口
go run ./cmd/runner

# 运行单元测试（带并发竞态检测）
go test -race ./...

# 整理依赖（新增或删除 import 后执行）
go mod tidy
```
