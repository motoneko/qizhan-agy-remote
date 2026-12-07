# 栖站 agy 遥控台

通过栖站网页或手机 PWA 查看、恢复和控制本机 **agy / Antigravity** 会话。连接程序启动本机 `agy acp --stdio`，任务在自己的电脑上执行；服务器负责认证和消息中转。

公开源码采用 [MIT](LICENSE)。第三方组件及其许可见 [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES) 和 [THIRD_PARTY_GO_LICENSES.txt](THIRD_PARTY_GO_LICENSES.txt)。本项目不附带 agy 程序、Google 登录凭据、个人会话或生产配置。

## 可以做什么

- 查看在线设备，按授权目录浏览和搜索最近 30 天活跃的已保存会话。
- 恢复历史、新建会话、发送文本和 agy 原生斜杠指令。
- 实时查看回复及工具过程，按轮折叠、懒加载历史，支持 Markdown、代码和公式。
- 任务执行中排队、停止任务，以及单次权限批准或拒绝。
- 复用栖站登录、TOTP 控制授权、一次性设备配对与设备撤销。
- 桌面和移动端界面、全屏/专注模式；使用 Animal Island UI。

当前实现通过 ACP 恢复已保存会话，不能接管另一个终端正在执行的进程。请避免同时从多个客户端向同一会话发送任务。「当前已打开」只表示本连接程序已加载的会话。模型沿用本机 agy 设置；不提供 Codex Fast、归档、图片输入等未适配功能。真实接入已在 WSL 验证，其他系统仍需安装可用的 agy CLI。

## 与 Codex 遥控台的关系

本仓库从 [qizhan-codex-remote](https://github.com/motoneko/qizhan-codex-remote) 的已审核提交 `1a4b44e523d33f7d8c61126d289dfb3a25cb5f7f` 发布。保留完整共享中转、连接程序、界面和测试，使本仓库能够独立构建；无需下载另一个仓库的源文件。Go 模块名、内部二进制名称和 `/codex/` 协议路径保留兼容性，不代表 agy 依赖 Codex 登录。Codex 专用功能的参考说明见 [docs/CODEX.md](docs/CODEX.md)。

## 接入自己的站点

需要配套的 [personal-ai-portal](https://github.com/motoneko/personal-ai-portal) 进行登录保护和签名代理；relay 不应直接暴露给浏览器。按 [部署与回滚](docs/DEPLOY.md) 初始化自己的网关密钥、TOTP 和数据卷，再部署共享 relay。

网站的 `/agy/` 登录后进入 `/codex/?provider=agy`。同一个 relay 可以同时连接 Codex 和 agy 设备，页面按 provider 分开显示。已有 Codex relay 的站点只需使用包含 ACP 支持的版本，无需再启动第二个容器或覆盖原设备绑定。

## 绑定 WSL / Linux

先在本机安装并登录 agy，确认 `agy acp --stdio` 可用。构建工具需要 Go 1.27；前端开发另需 Node.js 24。

```bash
go build -trimpath -o bin/qizhan-agent ./cmd/agent
```

在自己的站点打开 `/agy/`，解锁控制后进入「绑定 agy 设备」生成一次性配对码。在本机运行以下命令，并在提示时粘贴配对码：

```bash
./bin/qizhan-agent pair \
  --provider agy \
  --relay 'https://your-portal.example' \
  --name 'WSL · agy' \
  --config "$HOME/.qizhan-agy/agent.json" \
  --projects '/absolute/path/to/project'

./bin/qizhan-agent run --config "$HOME/.qizhan-agy/agent.json"
```

多个允许目录用分号分隔，目录必须存在。可通过 `--agy-binary /absolute/path/to/agy` 指定可执行文件。配置使用独立目录，避免覆盖原 Codex 绑定；不要共享或提交 `agent.json`。连接程序运行时，电脑和 WSL 必须保持运行。

如需自动启动，将上述 `run` 命令配置为当前用户的 systemd 服务，并确保其 PATH 能找到 agy。WSL 未启用用户级 systemd 时可保留终端运行；不要用 root 启动或复制其他用户的登录凭据。

## 开发与验证

```bash
npm ci
npm run build
go test -race ./...
go vet ./...
node --test tests/timeline.mjs tests/api.mjs tests/interactions.mjs
```

浏览器集成使用 `go run ./cmd/test-fixture` 启动本地隔离测试环境，再运行 `npm run test:browser` 和 `node tests/agy.mjs`。完整 GitHub Actions 包括 Linux、Windows、macOS、浏览器和容器检查。

真实 ACP 模型测试可设置 `QIZHAN_TEST_AGY=/path/to/agy`，运行 `go test ./internal/bridge -run TestACPReal -v`；它会创建临时测试会话并消耗少量模型额度。日常 CI 使用测试服务，不携带个人登录配置。

所有功能改动经分支与 PR，最新提交的全部适用 CI 通过后再合入。安全边界见 [架构文档](docs/ARCHITECTURE.md)。
