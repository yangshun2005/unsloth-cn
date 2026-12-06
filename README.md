

> **[中文化] unsloth**
>
> 此项目是 [unslothai/unsloth](https://github.com/unslothai/unsloth) 的中文翻译版本。
> - 原项目 Stars: 81472
> - 主语言: Python
> - 许可证: Apache-2.0
> - 翻译日期: 2026-12-06
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

Unsloth 是一个用于运行和训练模型的工具，README 称其为「首个可运行和训练模型的桌面应用」。它主要解决大模型微调与推理时的资源开销问题：官方称微调可达到 2 倍速度、显存占用减少 70%，且不损失精度。它同时提供桌面应用、Web UI（Unsloth Studio）和代码版（Unsloth Core）三种使用方式，支持 LLM、扩散模型、TTS、embedding 等多种模型类型。

### 快速上手（最短路径）

1. 下载桌面应用（推荐）：按系统选择对应安装包——Windows（x64/ARM64）下载 `Unsloth-Desktop-Windows.exe`，macOS 下载 `Unsloth-Desktop-MacOS.dmg`，Linux 下载 `.deb` 或 `.AppImage`。也可从 [unsloth.ai/download](https://unsloth.ai/download) 或 GitHub Releases 获取。
2. 或用脚本安装（macOS / Linux / WSL）：
   ```bash
   curl -fsSL https://unsloth.ai/install.sh | sh
   ```
3. 或用脚本安装（Windows PowerShell）：
   ```powershell
   irm https://unsloth.ai/install.ps1 | iex
   ```
4. 其他安装方式：Docker 镜像 `unsloth/unsloth`；Homebrew `brew install --cask unsloth`；Winget `winget install --id UnslothAI.Unsloth -e`。
5. 启动后如需把本地模型接入编码代理，可用 `unsloth start claude`、`unsloth start codex`、`unsloth start vscode` 等命令（完整列表见 README）。

### 环境要求

- **操作系统**：Windows、Linux、WSL、macOS。
- **硬件**：支持多 GPU、NVIDIA、AMD、Intel GPU、CPU，以及 Vulkan 后端。
- **Python 版本**：`>=3.9,<3.15`（来自 pyproject.toml）。
- **依赖**：Python 包依赖包括 typer、rich、pydantic、pyyaml、huggingface-hub>=0.34.0 等；GPU 相关依赖原文未完整列出。
- **国内网络提示**：安装脚本与模型下载均走境外地址（unsloth.ai、GitHub、Hugging Face），国内环境可能需要配置镜像源或加速下载。

### 常见坑与注意事项

- **安装脚本被拦截**：README 明确提到，受管理的电脑上若终端防护阻止 `irm ... | iex`，应改用 winget 安装。
- **脚本安装的参数传递方式特殊**：install.sh 说明，管道安装时选项须以环境变量形式写在管道之后（如 `UNSLOTH_NO_TORCH`、`UNSLOTH_STUDIO_HOME` 等），直接跟 `--no-torch` 会被 sh 当作自身参数；本地运行才用等价命令行 flag。
- **许可证不一致**：项目主体为 Apache-2.0，但 install.sh 文件头标注为 AGPL-3.0-only（指向 studio/LICENSE.AGPL-3.0），商用前需留意。
- **模型下载体积**：README 示例涉及 GGUF 等格式模型（如 `unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS`），实际下载体积原文未说明，需预留磁盘与显存空间。

---



---

<h1 align="center" style="margin:0;">
  <a href="https://unsloth.ai/docs#gh-light-mode-only"><img alt="Unsloth logo" src="https://raw.githubusercontent.com/unslothai/unsloth/main/images/unsloth%20logo%20black%20text.png" height="76" style="max-width:100%;"></a>
  <a href="https://unsloth.ai/docs#gh-dark-mode-only"><img alt="Unsloth logo" src="https://raw.githubusercontent.com/unslothai/unsloth/main/images/unsloth%20logo%20white%20text.png" height="76" style="max-width:100%;"></a>
</h1>
<h3 align="center" style="margin: 0; margin-top: 0;">
Unsloth 是首个可运行和训练模型的桌面应用。
</h3>

<p align="center">
  <a href="#-features">功能</a> •
  <a href="#-get-started">快速开始</a> •
  <a href="#-free-notebooks">Notebook</a> •
  <a href="https://unsloth.ai/docs">文档</a>
</p>

<p align="center">
  <a href="https://unsloth.ai/docs/desktop">
    <img height="400" alt="unsloth desktop" src="https://raw.githubusercontent.com/unslothai/unsloth/main/images/unsloth-desktop-qwen4.png" />
  </a>
</p>

## ⚡ 快速开始
下载适用于你操作系统的原生 Unsloth Desktop 应用：
<table>
  <tr>
    <td><b>平台</b></td>
    <td><b>链接</b></td>
  </tr>
  <tr>
    <td><b>Windows（x64 和 ARM64）</b></td>
    <td><a href='https://github.com/unslothai/unsloth/releases/latest/download/Unsloth-Desktop-Windows.exe'>下载</a></td>
  </tr>
  <tr>
    <td><b>macOS</b></td>
    <td><a href='https://github.com/unslothai/unsloth/releases/latest/download/Unsloth-Desktop-MacOS.dmg'>下载</a></td>
  </tr>
  <tr>
    <td><b>Linux / Ubuntu（deb）</b></td>
    <td><a href='https://github.com/unslothai/unsloth/releases/latest/download/Unsloth-Desktop-Ubuntu.deb'>下载</a></td>
  </tr>
  <tr>
    <td><b>Linux / Ubuntu（ARM64）（deb）</b></td>
    <td><a href='https://github.com/unslothai/unsloth/releases/latest/download/Unsloth-Desktop-Ubuntu-ARM64.deb'>下载</a></td>
  </tr>
  <tr>
    <td><b>Linux（AppImage）</b></td>
    <td><a href='https://github.com/unslothai/unsloth/releases/latest/download/Unsloth-Desktop-Linux.AppImage'>下载</a></td>
  </tr>
</table>

从 [Unsloth](https://unsloth.ai/download) 或 [GitHub Releases](https://github.com/unslothai/unsloth/releases) 下载。

或者，如果你更愿意手动安装：

#### macOS、Linux、WSL：
```bash
curl -fsSL https://unsloth.ai/install.sh | sh
```

#### Windows：
```powershell
irm https://unsloth.ai/install.ps1 | iex
```
#### Docker：

[Unsloth Docker 镜像](https://hub.docker.com/r/unsloth/unsloth) `unsloth/unsloth` 已在 Docker 上提供。[阅读指南。](https://unsloth.ai/docs/get-started/install/docker)

#### Homebrew：
```bash
brew install --cask unsloth
```

#### Winget（Windows）：
```powershell
winget install --id UnslothAI.Unsloth -e
```
如果托管电脑上的端点保护阻止了 `irm ... | iex`，请使用 winget。

#### 社区：

- [Discord](https://discord.gg/unsloth)
- [𝕏 (Twitter)](https://x.com/UnslothAI)
- [Reddit](https://reddit.com/r/unsloth)

## ⭐ 功能
Unsloth 支持 **Windows、Linux、WSL** 和 **macOS**。我们支持**多 GPU 配置、NVIDIA、AMD、Intel GPU、CPU** 以及 **Vulkan** 后端。

### 使用 AI 运行与构建
* 运行和训练 LLM、MLX、GGUF、NVFP4、FP8、扩散模型、决策模型、嵌入模型、音频模型：[Qwen4](https://unsloth.ai/docs/models/qwen4)、[Qwen3.8](https://unsloth.ai/docs/models/qwen3.8)、[GLM-5.3-Flash](https://unsloth.ai/docs/models/glm-5.3-flash)、[Kimi K3](https://unsloth.ai/docs/models/kimi-k3)、[Qwen-Image-2.1](https://unsloth.ai/docs/models/qwen-image-2.1)、MiniMax-H3、[DeepSeek-V4](https://unsloth.ai/docs/models/deepseek-v4)、[Gemma 4](https://unsloth.ai/docs/models/gemma-4)。
* **Agent 与工具：** 将本地模型与 [Claude Code](https://unsloth.ai/docs/basics/claude-code)、[Codex](https://unsloth.ai/docs/basics/codex) 和 [MCP](https://unsloth.ai/docs/basics/mcp) 配合使用，包括工具调用和代码执行。
* **浏览器与电脑操作：** 让本地 LLM [操作你的桌面](https://unsloth.ai/docs/basics/computer-use)、[编辑文件和网站](https://unsloth.ai/docs/basics/browser-use)、填写表单、读取 PDF
* **沙箱：** 为模型运行的命令[限制文件访问](https://unsloth.ai/docs/new/studio/sandboxing-in-unsloth)。
* **搜索与 RAG：** 使用私密且无限制的网页搜索、深度研究、自动压缩（滚动上下文窗口）和 RAG。
* **图像和视频：** 运行和训练[图像](https://unsloth.ai/docs/basics/diffusion-image)和视频扩散模型或多模态模型
* **远程与局域网：** 从[局域网](https://unsloth.ai/docs/basics/lan)内任意设备访问本地模型，或通过安全的 [Cloudflare](https://unsloth.ai/docs/basics/how-to-serve-local-llms-anywhere-secure-remote-access-with-cloudflare-and-unsloth) HTTPS 远程访问。
* **API：** 通过 [OpenAI 兼容 API](https://unsloth.ai/docs/basics/api) 提供模型服务。连接你的 ChatGPT/Codex 订阅、Claude 和[云服务提供商](https://unsloth.ai/docs/integrations/connections)

### 训练与部署
* **微调：** 训练 LLM、扩散模型、决策模型、TTS 和嵌入模型，速度提升 2 倍，显存占用减少 70%，且[无精度损失](https://unsloth.ai/blog#training)
* **完整支持：** 支持[强化学习](https://unsloth.ai/docs/get-started/reinforcement-learning-rl-guide)、LoRA、QLoRA、全量微调、预训练、RL、GRPO、DPO 和 FP8。
* **导出与部署：**[导出](https://unsloth.ai/docs/new/studio/export)或部署模型，支持 [GGUF](https://unsloth.ai/docs/basics/inference-and-deployment/saving-to-gguf)、NVFP4、FP8 等格式。
* **数据集：** 使用 [Data Recipes](https://unsloth.ai/docs/new/studio/data-recipe) 从 PDF、CSV、DOCX 等文件构建数据集。
  
## 🚀 Unsloth Start

[Unsloth Start](https://unsloth.ai/docs/integrations/unsloth-start) 通过一条命令将 [Claude Code](https://unsloth.ai/docs/basics/claude-code)、[Codex](https://unsloth.ai/docs/basics/codex) 等 Agent 连接到本地模型。

```bash
unsloth start claude --model unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS
```

| Agent | 命令 |
| --- | --- |
| Claude Code | `unsloth start claude` |
| OpenAI Codex | `unsloth start codex` |
| Visual Studio Code | `unsloth start vscode` |
| DeepSeek Harness | `unsloth start dsh` |
| OpenCode | `unsloth start opencode` |
| Hermes Agent | `unsloth start hermes` |
| Pi | `unsloth start pi` |
| OpenClaw | `unsloth start openclaw` |

## 📥 安装
Unsloth 有三种使用方式：**[Unsloth Desktop](https://unsloth.ai/download)**（桌面应用）；**[Unsloth Studio](https://unsloth.ai/docs/new/studio/)**（Web UI）；或 **Unsloth Core**（基于代码的版本）。

### Unsloth Desktop（推荐）

<table>
  <tr>
    <td><b>平台</b></td>
    <td><b>链接</b></td>
  </tr>
  <tr>
    <td><b>Windows（x64 和 ARM64）</b></td>
    <td><a href='https://github.com/unslothai/unsloth/releases/latest/download/Unsloth-Desktop-Windows.exe'>下载</a></td>
  </tr>
  <tr>
    <td><b>macOS</b></td>
    <td><a href='https://github.com/unslothai/unsloth/releases/latest/download/Unsloth-Desktop-MacOS.dmg'>下载</a></td>
  </tr>
  <tr>
    <td><b>Linux / Ubuntu（deb）</b></td>
    <td><a href='https://github.com/unslothai/unsloth/releases/latest/download/Unsloth-Desktop-Ubuntu.deb'>下载</a></td>
  </tr>
  <tr>
    <td><b>Linux / Ubuntu（ARM64）（deb）</b></td>
    <td><a href='https://github.com/unslothai/unsloth/releases/latest/download/Unsloth-Desktop-Ubuntu-ARM64.deb'>下载</a></td>
  </tr>
  <tr>
    <td><b>Linux（AppImage）</b></td>
    <td><a href='https://github.com/unslothai/unsloth/releases/latest/download/Unsloth-Desktop-Linux.AppImage'>下载</a></td>
  </tr>
</table>

Desktop 的本地 HTTP 端口：在其启动环境中设置 `UNSLOTH_DESKTOP_PORT=9000`，然后完全重启应用。未设置或为空时使用 `8888`。可选范围 `1024–65515`。如果端口被占用，Desktop 会尝试接下来的 20 个端口。它会拒绝包含浏览器受限端口的范围。这涵盖更新后的后端重启。`unsloth studio -p` 和局域网使用独立端口。

### Unsloth Studio（Web UI）

#### macOS、Linux、WSL：
```bash
curl -fsSL https://unsloth.ai/install.sh | sh
```

#### Windows：
```powershell
irm https://unsloth.ai/install.ps1 | iex
```

#### Homebrew：
```bash
brew install --cask unsloth
```

#### Docker
使用我们的 [Docker 镜像](https://hub.docker.com/r/unsloth/unsloth) ```unsloth/unsloth```。在 Linux 和 Mac 上，先执行以下命令完成 GPU 访问的一次性配置
```bash
curl -fsSL https://raw.githubusercontent.com/unslothai/unsloth/main/docker/install_nvidia_toolkit.sh -o install_nvidia_toolkit.sh && sudo -E bash install_nvidia_toolkit.sh
```
Windows 说明及更多信息，请阅读我们的 [Unsloth Docker 指南](https://unsloth.ai/docs/get-started/install/docker)。

**Linux / WSL（Bash）：**
```bash
# 如需公开的 Cloudflare HTTPS 链接：用 -e UNSLOTH_STUDIO_SECURE=1 代替 -p 8000:8000，用 -p 127.0.0.1:8888:8888 代替 -p 8888:8888
docker run -d --name unsloth --gpus all --ipc=host \
  -p 8000:8000 -p 8888:8888 \
  -v "$PWD":/workspace/host \
  -v unsloth-workspace:/workspace \
  -v "$HOME/.cache/huggingface":/workspace/.cache/huggingface \
  -v unsloth-studio:/opt/unsloth-studio \
  unsloth/unsloth && docker logs -f unsloth
```
更多信息请参阅 [Docker 文档](https://unsloth.ai/docs/get-started/install/docker)。仅使用 Notebook 时，请使用 `unsloth/unsloth:core` 标签；所有标签和选项见 [Docker Hub](https://hub.docker.com/r/unsloth/unsloth)。<br>**AMD** 有单独的镜像：[`unsloth/unsloth-rocm`](https://hub.docker.com/r/unsloth/unsloth-rocm)。

---

#### 启动
```bash
unsloth studio
```

#### HTTP 安全部署
```bash
unsloth studio --secure
```

#### 远程 HTTPS 与局域网访问
服务端工具默认开启——所以**请小心**！妥善保管密码，或在暴露 Unsloth 时使用 `--disable-tools`。

**全局 HTTPS 访问**：
创建一个免费的 Cloudflare 链接来提供 Unsloth 服务——你可以在全球范围内访问该链接（甚至在你的手机上！）
```bash
unsloth studio --secure
```
`-H 0.0.0.0` 和其他端口同样可用：
```bash
unsloth studio -H 0.0.0.0 -p 8888
```
**局域网访问（家庭网络）**：`Settings > API keys > LAN access`

如需**反向代理或自定义域名**，请在与 Desktop 相同的机器上运行代理（例如 Cloudflare Named Tunnel、nginx 或 Caddy）。设置允许的主机名列表（逗号分隔），然后退出并重新打开 Desktop。
```bash
export UNSLOTH_STUDIO_PROXY_HOSTS=studio.example.com            # Linux：从此 shell 启动 Unsloth Desktop
launchctl setenv UNSLOTH_STUDIO_PROXY_HOSTS studio.example.com  # macOS
setx UNSLOTH_STUDIO_PROXY_HOSTS studio.example.com              # Windows
```
在 `Host` 或 `X-Forwarded-Host` 中转发允许的主机名。在 cloudflared 中，不要设置 HTTP Host Header 覆盖。使用 `Settings > Remote access > Remote password` 下的密码登录。

如需使用自有证书的 HTTPS，请在 `unsloth studio` 之前设置两个变量（Docker 或 systemd）。`--ssl-certfile` 或 `--ssl-keyfile` 任一都会覆盖这两个变量。
```bash
UNSLOTH_STUDIO_SSL_CERTFILE=/path/to/full-chain.pem \
UNSLOTH_STUDIO_SSL_KEYFILE=/path/to/private-key.pem \
unsloth studio
```

#### 密码管理与无头启动
暴露 Unsloth（`--secure`、`--cloudflare` 或非回环的 `-H`）时，终端会提示一次输入新的管理员密码。在此处按 Ctrl+C 会中止启动，而不是暴露自动生成的密码；请改为非交互式设置密码，或使用 `-H 127.0.0.1` 保持不联网。

无头启动：
```bash
UNSLOTH_STUDIO_PASSWORD='your-strong-password' unsloth studio --secure   # 通过环境变量
```
重置密码：
```bash
unsloth studio reset-password
```

#### 开发者、Nightly、卸载
查看开发者、nightly 和卸载等说明，请参阅[高级安装](#-advanced-installation)。

### Unsloth Core（基于代码）
#### Linux、WSL：
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv unsloth_env --python 3.13
source unsloth_env/bin/activate
uv pip install unsloth --torch-backend=auto
```
#### Windows：
```powershell
winget install -e --id Python.Python.3.13
winget install --id=astral-sh.uv  -e
uv venv unsloth_env --python 3.13
.\unsloth_env\Scripts\activate
uv pip install torchao
uv pip install unsloth --torch-backend=auto
```
在 Windows 上请先安装 torchao：`--torch-backend` 只在 PyTorch 索引中查找它，而该索引没有较新的 Windows torchao，因此一步安装会静默解析到旧版 Unsloth。

#### AMD、Intel、DGX Spark、Blackwell：
请参阅我们的 [Blackwell 指南](https://unsloth.ai/docs/blog/fine-tuning-llms-with-blackwell-rtx-50-series-and-unsloth)和 [DGX Spark 指南](https://unsloth.ai/docs/blog/fine-tuning-llms-with-nvidia-dgx-spark-and-unsloth)。<br>
要在 **AMD** 和 **Intel** GPU 上安装 Unsloth，请遵循我们的 [AMD 指南](https://un