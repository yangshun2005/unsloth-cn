# Studio 中的 GitHub Copilot 订阅

Studio 可通过官方 [Copilot SDK 和 GitHub OAuth 流程](https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/github-oauth)使用每位用户的 GitHub Copilot 订阅。用量归属于已登录用户，并受其套餐额度和组织策略约束。个人订阅连接不能与其他 Studio 账户共享。

## 在 Studio 中连接

1. 打开 **Settings → Connections → GitHub Copilot**，选择 **Connect in browser**。
2. Studio 会复制登录代码并打开 GitHub。在 GitHub 中粘贴代码、批准访问，然后返回 Studio。登录卡片上也有 **Copy code** 和 **Open GitHub** 按钮。
3. 选择 **Start chat**，在新对话中使用已启用的 Copilot 模型。要更改启用的模型，使用 **Models** 并选择 **Save connection**。

## 发布版本与自托管配置

Studio 需要 Python 3.11 或更高版本，以及随 Studio 依赖安装的 Copilot SDK。要在官方构建中启用登录，需在 `unslothai` GitHub 组织下注册一个启用 **Device Flow** 的 OAuth 应用，并将 `backend/routes/github_copilot_auth.py` 中的 `GITHUB_COPILOT_CLIENT_ID` 设为该应用的公开 Client ID。常规 Studio 构建已包含此默认值。Device Flow 仅使用公开 ID。在配置 ID 之前，Copilot 卡片会从 Connections 中隐藏（已有连接仍然可见）。

本地测试或自托管覆盖时，可在 Studio 后端环境中将 `UNSLOTH_GITHUB_COPILOT_CLIENT_ID` 设为启用设备流的应用的公开 ID。该值优先于源码中的默认值。

SDK 在首次使用时会下载其固定版本的 Copilot 运行时。后端需要能访问 GitHub Releases 和 Copilot 服务。请求在独立的运行时进程中执行，使用临时状态和显式用户令牌；Studio 不使用服务器所有者的 Copilot CLI 登录。

令牌和待处理的设备凭据存储在 Studio 加密的、按账户隔离的凭据保险库中。浏览器只会收到登录代码和流程 ID。当 GitHub 提供刷新令牌时，Studio 会刷新即将过期的令牌；若授权过期，会提示你重新连接。**Disconnect locally** 会删除已保存的令牌并取消待处理的登录。若要同时在 GitHub 撤销 OAuth 授权，请在 GitHub 账户的已授权 OAuth 应用中移除该应用。

## 支持的行为

此集成支持文本聊天、流式传输、模型发现和令牌用量报告。会话引擎由 SDK 负责；Studio 在新请求中以对话记录形式提供编辑后的聊天历史，而不是重新生成此前的回答。系统指令单独提供。

目前不支持图片、Studio 工具、JSON 模式以及采样/输出上限覆盖。SDK 工具、工作区发现和主机权限请求均已禁用。此连接不会将 Copilot 暴露为不受限制的 OpenAI 兼容代理，也不使用 `copilot-api` 或私有 Copilot 端点。

SDK 的软件许可证不替代用户的 Copilot 服务协议。请在适用的订阅条款范围内使用本文档所述的集成。