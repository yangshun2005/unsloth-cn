# Unsloth Studio 中的 MCP

## 连接 Blender MCP

Blender MCP **默认禁用**。Unsloth Studio 在首次启用/测试时会下载一个固定版本、经校验和验证的运行时，并缓存在后端机器上。无需命令、Git 或 pip 安装。后续启动直接使用缓存，无需联网。Blender 插件需单独安装。Unsloth Studio 的 Python 包或桌面构建中不包含任何 MCP 归档或源码。

1. 打开 **Manage MCP servers → Blender**，确认执行警告并选择 **Enable Blender MCP**。聊天需使用支持工具且已启用 MCP 的模型。
2. 打开 **Setup help → Download Blender add-on**，前往 [Blender 官方页面](https://www.blender.org/lab/mcp-server/)。
3. 在 Blender 5.1+ 中，启用 **Preferences → System → Network → Allow Online Access**。将网站的安装按钮拖入 Blender 两次：第一次添加 Blender Lab 仓库，第二次安装 MCP。或者，添加仓库后在 **Get Extensions** 中搜索 **MCP**。
4. 启用并启动插件桥接，保持 Blender 打开，然后点击 **Test connection**。

绿点表示 Blender 已连接；琥珀色表示仅 MCP 服务器已连接。Setup help 仍在同一个 Blender 条目中。高级设置可配置桥接端口（默认 `9876`）和可选的 Blender 可执行文件。此端口不是 HTTP URL。

桥接使用 **Unsloth Studio 后端机器**上的回环地址，而非远程浏览器。Unsloth Studio 在设置期间不会安装或启动 Blender。已批准的工具可运行 Python、写入文件并启动后台 Blender。现有工具权限仍然适用；外部模型提供商会收到工具结果。请保持未认证的桥接仅限本地。

下载的运行时不含大型 API/手册参考语料及其三个离线文档工具。官方源码为 https://projects.blender.org/lab/blender_mcp （GPL-3.0-or-later）。固定版本和 SHA-256 位于 `backend/integrations/blender/runtime.py`。下载会先暂存并验证再激活；失败时服务器保持禁用，可通过 **Enable Blender MCP** 重试。仅打开对话框或启动 Unsloth Studio 不会下载任何内容。

## 连接 Unity、Unreal Engine、Godot、Figma 或 Roblox Studio

这些**默认禁用**，工作方式与 Blender 类似：打开聊天的 MCP 菜单，选择 **Unity** 或 **Unreal Engine**（Godot、Figma 和 Roblox Studio 在 **More** 下），确认执行警告并选择 **Enable**。每个应用运行自己的 MCP 服务器，因此 Unsloth Studio 不下载任何内容：它连接后端机器上的 `http://127.0.0.1:<port>/mcp`，对于 Roblox Studio 则启动 Studio 自带的启动器。

Unity、Unreal Engine、Godot 和 Blender MCP 在 Unsloth 沙箱之外运行代码，即使开启 **Sandbox High** 也是如此。这些代码可访问应用能访问的任何文件，包括项目之外的文件。在 **Run automatically** 模式下，已启用的 MCP 工具可无需询问直接运行。

| 应用 | MCP 服务器 | 默认端口 | 说明 |
|---|---|---|---|
| Unity | [MCP for Unity](https://github.com/CoplayDev/unity-mcp) | 8080 | 在 **Window → MCP for Unity** 中以 HTTP 传输启动服务器。编辑器加入后（`/api/instances`），**Test connection** 变绿。 |
| Unreal Engine | Epic 的 [Unreal MCP](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor) 插件（UE 5.8+） | 8000 | 在 Edit > Plugins 中开启 **Unreal MCP** 和 **All Toolsets**（5.8 中默认关闭）；无认证。对于社区 [EngineWire](https://github.com/ChiR24/Unreal_mcp) 插件，在高级设置中设置端口 3000 和项目文件夹：Unsloth 每次连接时读取 `Saved/MCP/capability-token` 并作为 `X-MCP-Capability-Token` 发送。 |
| Godot 4 | [Godot MCP Native](https://github.com/yurineko73/Godot-MCP-Native) | 9080 | 从 AssetLib（4.7 中为 Asset Store）安装，启用插件，然后在其 **MCP** 标签页点击 **Start Server**（或勾选 **Auto Start**）。它监听所有网络接口，因此在共享网络上请开启其认证令牌，并改为以 `Authorization: Bearer <token>` 头添加为自定义服务器。 |
| Figma | Figma 桌面应用，Dev Mode **Enable desktop MCP server** | 3845 | 只读（不写入画布）；需要 Dev 或 Full 席位。支持 Windows 和 macOS。 |
| Roblox Studio | Studio 内置：**Assistant → Manage MCP Servers → Enable Studio as MCP server** | stdio | Unsloth 运行 `%LOCALAPPDATA%\Roblox\mcp.bat`（Windows）或 `RobloxStudio.app/Contents/MacOS/StudioMCP`（macOS）。 |

这些行始终列出。当 Unsloth Studio 在后端机器上找不到编辑器时（PATH、标准应用文件夹、Unity Hub 编辑器、Epic 启动器安装），其行显示 **Not installed**；编辑器安装到其他位置后仍可打开并工作。

与 Blender 一样，这些工具在此计算机的编辑器中运行代码，因此遵循与本地命令相同的门控：仅限所有者，且在 Remote access 或 LAN access 开启时关闭。高级设置可更改端口。工具命名为 `mcp__<id>__*`（`unity`、`unreal`、`godot`、`figma`、`roblox`）。

## 大型工具目录

一个服务器可能暴露数十个工具，带有长描述和深度嵌套的参数 Schema：仅 Notion 的目录就约 65,000 个 token。当目录最多占已加载本地模型上下文窗口的十分之一时，每个工具都会完整列出。外部提供商始终获得完整列表。

超出后，Unsloth 像 Claude Code 和 Codex 那样搜索工具。模型获得 `mcp_tool_search`，其描述用一行摘要列出每个工具，而非 Schema。搜索使用知识库所用的 SQLite FTS5 BM25 索引和排名融合对目录排序（工具名称和描述分别搜索），并加载最佳匹配，精确名称始终加载；然后模型用完整 Schema 调用它们。模型按名称调用的工具也以同样方式加载。

预先，列表还包含 `tool_choice` 强制指定的工具、映射为接收附加图像的工具，以及在窗口三分之一范围内，聊天前几轮运行过的工具（以便模型服务器缓存的提示前缀保持有效）以及最多五个根据用户消息排名的工具。一轮加载的工具保持在窗口一半以内，最旧的先离开；过大的工具会被拒绝，并给出命名它的消息。

为帮助本地模型在后续提到新话题时复用提示缓存，以 `UNSLOTH_STUDIO_MCP_SEARCH_ONLY=1` 启动 Studio。对于超大目录，Studio 仅公布 `mcp_tool_search`、强制工具和映射为附加图像的工具。模型可能需要额外搜索调用才能找到工具，较小的模型可能错过所需工具。仅值 `1` 会开启它，且仅为环境变量，Settings 中无开关。

```sh
UNSLOTH_STUDIO_MCP_SEARCH_ONLY=1 unsloth studio
```

```powershell
$env:UNSLOTH_STUDIO_MCP_SEARCH_ONLY = "1"; unsloth studio
```

## Unsloth Decisions MCP

当 Decision API 开启时（**Settings → API**），聊天的 MCP 菜单会列出 **Unsloth Decisions**。启用后，支持工具的聊天模型可调用 `decide`，它向本地 Laya 模型提出与 `POST /v1/systemone` 回答的相同类型问题（`noul`、`choice` 和 `score`），模型在 Settings 中选择。

其他 MCP 客户端可通过 `http://127.0.0.1:8888/mcp/decisions/` 访问同一工具（使用实际的 Unsloth 端口）。它接受 `/v1/systemone` 接受的凭据，因此请将 Unsloth API 密钥作为 `Authorization: Bearer sk-unsloth-...` 发送。

<a id="studios-own-mcp-server"></a>

## Unsloth Studio 自己的 MCP 服务器

Unsloth Studio 在 `/mcp/` 有自己的 MCP 服务器。Claude Code 和 Codex 等编码代理可用它加载模型、聊天、生成图像、音频和视频、转写、训练和导出。每个工具都以你的 API 密钥身份经过 Unsloth Studio 自己的路由，因此它只能看到该密钥可见的内容，不会更多。

### 开启

服务器默认关闭。关闭时，`/mcp/` 返回 404。携带有效完全访问 API 密钥的请求会收到 404，说明服务器已关闭及如何开启；其他所有请求收到普通 404。Unsloth Studio 所有者在 Settings > Agents 中用 **Allow agent connections** 开启。以 `UNSLOTH_STUDIO_ENABLE_MCP=1` 启动 Unsloth Studio 也会开启并锁定开关，此时显示 "Set by UNSLOTH_STUDIO_ENABLE_MCP."

端点为默认端口上的 `http://127.0.0.1:8888/mcp/`。始终使用末尾斜杠。地址和端口不同时请使用自己的，例如 LAN 地址或 Cloudflare 隧道 URL。

### 认证

每个请求都需要 Unsloth Studio API 密钥：`Authorization: Bearer sk-unsloth-…`。在 **Settings → API** 中创建。Unsloth Studio 以 401 拒绝其他一切：

- 无密钥、空密钥或占位密钥如 `not-needed`，即使无密钥 API 访问已开启；
- 已登录的会话令牌；
- 已撤销或过期的密钥；
- Unsloth Studio 为其自身 recipe 和 Deep Research 工作流铸造的密钥。

托管账户的密钥也可用。其工具仅代表该账户行事。

Unsloth Studio 不提供 OAuth。OAuth 发现路径返回 404，因此探测它们的客户端会回退到密钥。

来自其他站点的浏览器页面收到 403 `Origin not allowed for Unsloth Studio MCP`。这也阻止基于浏览器的 MCP 检查器。命令行代理不发送 Origin，不受影响。

### 破坏性变更

静态 `UNSLOTH_STUDIO_MCP_TOKEN` 已弃用。发送它的请求收到 401，详情如下：

```
The MCP static token is no longer supported; use an Unsloth Studio API key (sk-unsloth-…)
```

如果该变量仍设置，Unsloth Studio 在启动时记录一条警告。Unsloth Studio 不再因令牌缺失而拒绝启动。

工具已变更：

| 旧工具 | 新工具 |
|---|---|
| `list_local_models` | `list_models` |
| `get_training_status` | `studio_status` |
| `stop_training` | `cancel`，`kind="training"` |
| `validate_recipe` | `run_recipe`，`mode="validate"` |
| `get_recipe_job_status`、`get_recipe_job_dataset` | `get_job`，`kind="recipe"` |
| `load_checkpoint` 和 `export_gguf` | `export_model` |

`studio_status` 和 `start_training` 保留名称，但现在以你的密钥运行。

### 设置代理

#### 一条命令

`unsloth mcp add` 为你写入代理的 MCP 条目。支持 `claude-code`、`codex`、`cursor` 和 `generic`：

```bash
unsloth mcp add claude-code
unsloth mcp add codex --url http://192.168.1.20:8888
unsloth mcp add cursor --dry-run
```

- 条目引用 `UNSLOTH_API_KEY` 环境变量，而非密钥本身，命令从不打印密钥。用 `--env-var` 选择其他变量。
- 它在此计算机上查找运行中的 Unsloth Studio，或接受 `--url`。
- `--dry-run` 打印将写入的条目，不写入任何内容。再次运行不会改变任何内容。
- 它创建的配置文件仅你可读（模式 0600）。
- `codex` 还会设置 `tool_timeout_sec = 300`。
- `generic` 打印 JSON 条目，可粘贴到任何其他代理的配置中。

然后检查连接：

```bash
unsloth doctor --mcp
```

它检查 Unsloth Studio 是否响应、密钥是否有效、MCP 服务器是否开启。当代理的工具超时低于 240 秒时也会警告，因为 `load_model` 等长工具可能等待那么久。

#### 手动

每个都从 `UNSLOTH_API_KEY` 环境变量读取密钥，因此在启动代理前设置它。将 `http://127.0.0.1:8888` 替换为你自己的地址。

**Claude Code**（macOS 或 Linux）：

```bash
claude mcp add --transport http --scope user unsloth-studio http://127.0.0.1:8888/mcp/ --header 'Authorization: Bearer ${UNSLOTH_API_KEY}'
```

**Claude Code**（Windows PowerShell）：

```powershell
claude mcp add --transport http --scope user unsloth-studio http://127.0.0.1:8888/mcp/ --header 'Authorization: Bearer ${UNSLOTH_API_KEY}'
```

**OpenAI Codex**：

```bash
codex mcp add unsloth-studio --url http://127.0.0.1:8888/mcp/ --bearer-token-env-var UNSLOTH_API_KEY
```

然后在 `~/.codex/config.toml` 的 `[mcp_servers.unsloth-studio]` 下设置 `tool_timeout_sec = 300`。

**长调用。** 长聊天回复、一首歌或首次模型下载可能耗时数分钟，因此将客户端的工具超时提高到 240 秒以上。对于 Codex 即上面的 `tool_timeout_sec = 300`。对于 Claude Code，以 `MCP_TOOL_TIMEOUT=300000 claude` 启动（值以毫秒计）。

**OpenCode**，在 `~/.config/opencode/opencode.json` 中：

```json
{
  "mcp": {
    "unsloth-studio": {
      "type": "remote",
      "url": "http://127.0.0.1:8888/mcp/",
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:UNSLOTH_API_KEY}"
      }
    }
  }
}
```

**Hermes Agent**，在 `~/.hermes/config.yaml` 中，然后在 Hermes 中运行 `/reload-mcp`：

```yaml
mcp_servers:
  unsloth_studio:
    url: "http://127.0.0.1:8888/mcp/"
    headers:
      Authorization: "Bearer ${UNSLOTH_API_KEY}"
```

**OpenClaw**，在 `~/.openclaw/openclaw.json` 中：

```json
{
  "mcp": {
    "servers": {
      "unsloth-studio": {
        "url": "http://127.0.0.1:8888/mcp/",
        "transport": "streamable-http",
        "headers": {
          "Authorization": "Bearer ${UNSLOTH_API_KEY}"
        }
      }
    }
  }
}
```

**Mistral Vibe**，在 `~/.vibe/config.toml` 中：

```toml
[[mcp_servers]]
name = "unsloth_studio"
transport = "streamable-http"
url = "http://127.0.0.1:8888/mcp/"

[mcp_servers.auth]
type = "static"
api_key_env = "UNSLOTH_API_KEY"
api_key_header = "Authorization"
api_key_format = "Bearer {token}"
```

**DeepSeek Harness**，追加到 `~/.dsh/cordis.patch.yml`：

```yaml
- insert:
    - id: mcp-unsloth-studio
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: unsloth-studio
        transport: streamable-http
        url: "http://127.0.0.1:8888/mcp/"
        headers:
          Authorization: !!js '`Bearer ${process.env.UNSLOTH_API_KEY}`'
```

### 工具

| 工具 | 作用 |
|---|---|
| `studio_status` | 已加载、加载中和运行中的内容：聊天、图像、视频、语音转文字和嵌入模型，训练、导出和 GPU。 |
| `list_models` | Unsloth Studio 可服务的模型，按类型或 Audio 页面 `workflow`。带 `model` 时返回其训练默认值。带 `source="catalog"` 时返回可下载的图像、视频和音频模型，含大小及当前是否能放入 GPU。 |
| `load_model` | 加载聊天、图像、视频或语音转文字模型，需要时先下载。省略 `kind` 时从目录或模型任务读取。报告进度，最多等待 `wait_s`（默认 240 秒）并列出卸载的内容。 |
| `unload_model` | 卸载模型，或用 `kind="all"` 卸载所有聊天、语音、图像、视频和语音转文字模型。嵌入模型保留。 |
| `plan_load` | 预览加载而不实际加载：GGUF 变体和大小、需下载的字节数、将卸载的模型。`kind` 的推断同 `load_model`。 |
| `download_model` | 提前下载模型而不加载。随后用 `get_job`；`load_model` 会等待它。`kind` 的推断同 `load_model`。 |
| `chat` | 询问