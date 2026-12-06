# Unsloth Docker 镜像

无需配置即可微调并运行 LLM、视觉、音频和扩散模型。每个镜像都包含训练栈（PyTorch 2.11 配 CUDA 12.8、[Unsloth](https://github.com/unslothai/unsloth)、unsloth-zoo、bitsandbytes、TRL、PEFT，`linux/amd64` 上还有 xformers）、带 [Unsloth notebooks](https://github.com/unslothai/notebooks) 的 JupyterLab，以及预构建的 llama.cpp。`latest` 镜像额外包含 whisper.cpp（供 Unsloth Studio 语音转文字）和 audio.cpp（`linux/amd64` 上为 CUDA 构建，供其文字转语音、音乐和转录模型使用）。

源码：[`docker/`](https://github.com/unslothai/unsloth/tree/main/docker)。指南：[unsloth.ai/docs](https://unsloth.ai/docs/get-started/install/docker)。

## 快速开始

```bash
# 如需公开的 Cloudflare HTTPS 链接：用  -e UNSLOTH_STUDIO_SECURE=1  代替 -p 8000:8000，用  -p 127.0.0.1:8888:8888  代替 -p 8888:8888
docker run -d --name unsloth --gpus all --ipc=host \
  --ulimit memlock=-1 --ulimit stack=67108864 \
  -p 8000:8000 -p 8888:8888 \
  -v "$PWD":/workspace/host \
  -v unsloth-workspace:/workspace \
  -v "$HOME/.cache/huggingface":/workspace/.cache/huggingface \
  -v unsloth-studio:/opt/unsloth-studio \
  unsloth/unsloth && docker logs -f unsloth
```

该命令启动容器并跟踪其启动日志，约一分钟后结束，输出你的链接和生成的 JupyterLab 密码。首次对新的 `unsloth-studio` 卷运行时，还会生成 Unsloth Studio 密码；首次登录后请修改，否则 Unsloth Studio 一小时后停止。复用已有卷会保留卷上已存的 Unsloth Studio 密码，日志会说明这一点，而不是打印密码。Ctrl-C 只停止跟踪日志，不停止容器。

这些端口发布在所有网络接口上，在笔记本上没问题，在云主机上不行。三种关闭方式，按工作量从少到多：

- `-e UNSLOTH_STUDIO_SECURE=1`，去掉 `-p 8000:8000`，把 8888 改为 `-p 127.0.0.1:8888:8888`：Unsloth Studio 仅通过 Cloudflare HTTPS 链接提供服务，链接打印在日志中，容器内绑定回环地址，因此不存在原始端口。它失败即关闭，没有隧道就没有链接，而不是明文提供服务。JupyterLab 也要一并迁移，否则它仍以明文 HTTP 发布在所有接口上，相当于在你 GPU 机器上开了一个密码明文的 shell。在新卷上，公开页面故意不提供生成的首次启动密码；请从日志中读取（正是为此打印的），或用 `UNSLOTH_STUDIO_PASSWORD` 自行设置。`UNSLOTH_STUDIO_CLOUDFLARE=1` 会同时保留本地端口。
- 发布到 `127.0.0.1` 并建隧道：`-p 127.0.0.1:8000:8000 -p 127.0.0.1:8888:8888`，然后 `ssh -L 8000:localhost:8000 -L 8888:localhost:8888 user@your-host`。
- 保留端口，用 `-e UNSLOTH_STUDIO_PASSWORD=...` 和 `-e JUPYTER_PASSWORD=...` 设置真实密码。

Unsloth Studio 启动时会报告端口是否可从公网访问，两种情况都会告知你。

### 在此之前，新机器上

需要 NVIDIA 驱动 570.26 或更新版本。Linux 上还需要 Docker 和 NVIDIA Container Toolkit：

```bash
curl -fsSL https://get.docker.com -o get-docker.sh && sh get-docker.sh
curl -fsSL https://raw.githubusercontent.com/unslothai/unsloth/main/docker/install_nvidia_toolkit.sh -o install_nvidia_toolkit.sh && sudo -E bash install_nvidia_toolkit.sh
```

第二条命令覆盖 Ubuntu、Debian、RHEL、Fedora、Rocky、Amazon Linux 和 SUSE，并检查容器能否看到 GPU。Windows 上只需 Docker Desktop（WSL 2 后端）和最新的 NVIDIA Windows 驱动；在 WSL 2 shell 中运行上面的快速开始即可。

或者让 `run.sh` 替你设置快速开始的参数，包括 `unsloth-studio` 卷。若守护进程没有 `nvidia` 运行时，它会提示安装工具包：

```bash
curl -fsSL https://raw.githubusercontent.com/unslothai/unsloth/main/docker/run.sh -o run.sh
UNSLOTH_PORTS="-p 8000:8000 -p 8888:8888" bash run.sh
```

### 重置密码

```bash
docker exec unsloth unsloth studio reset-password --username unsloth
```

它会生成新密码并打印，撤销会话和 API 密钥，并原地轮换，无需重启。存在多个账户后 `--username` 为必填，之前则无害。共享的 `/p` 预览链接不会被撤销；若旧密码泄露，请在设置中轮换它们。

### 停止和删除

```bash
docker stop unsloth      # 关闭，保留
docker start unsloth     # 重新启动，状态不变
docker rm -f unsloth     # 停止并删除容器
docker ps -a             # 再次找到它，无论是否运行
```

`docker rm -f` 删除容器，不删除你的工作：模型留在 Hugging Face 缓存中，文件留在你挂载的目录中，notebook 及其修改和保存内容留在 `unsloth-workspace` 卷上，Unsloth Studio 的账户、聊天、项目文件夹及其创建的技能留在 `unsloth-studio` 卷上，因此下一个使用相同 `-v unsloth-studio:/opt/unsloth-studio` 的容器会从此处继续，包括密码。只有写在容器内部的内容会丢失，包括项目文件夹迁移到卷之前旧镜像创建的项目文件夹，以及它创建的技能：这些仍留在 `/root/Documents` 和 `/root/.agents/skills` 下，请在删除容器前复制出来（技能放到 `/opt/unsloth-studio/skills`）。`docker volume rm unsloth-studio` 也会丢弃 Unsloth Studio 数据，且无法撤销。

这些命令操作的是容器，不是镜像，所以 `docker stop unsloth/unsloth` 会报 "No such container"。请使用 `docker ps -a` 的 `NAMES` 或 `CONTAINER ID` 列；未指定 `--name` 时，Docker 会随机分配一个。

### 仅 Notebook（`core`）

`core` 镜像没有服务管理器。在命令行启动 JupyterLab：

```bash
docker run -d --gpus all --ipc=host -p 8888:8888 \
  -v "$PWD":/workspace/host \
  -v unsloth-workspace:/workspace \
  unsloth/unsloth:core \
  jupyter lab --ip 0.0.0.0 --port 8888 --allow-root
```

登录令牌打印在 `docker logs` 中。不带命令时镜像运行 `python`，所以裸的 `docker run unsloth/unsloth:core` 会立即退出。

### 脚本

```bash
docker run --rm --gpus all --ipc=host -v "$PWD":/workspace/host -w /workspace/host \
  unsloth/unsloth:core python /workspace/host/train.py
```

### 仅 CPU 主机

`latest` 可自行在无 GPU 时启动。Unsloth Studio 用 GGUF 模型聊天、JupyterLab 和 GGUF 工具可用；训练不可用。`core` 无 GPU 时拒绝启动，除非你显式允许：

```bash
docker run -d --name unsloth -p 8000:8000 -p 8888:8888 -v unsloth-studio:/opt/unsloth-studio -v unsloth-workspace:/workspace unsloth/unsloth
docker run --rm -e UNSLOTH_ALLOW_CPU=1 unsloth/unsloth:core python -c "import unsloth"
```

## 标签

| 标签 | 内容 | 用途 |
|---|---|---|
| `latest`、`studio` | Unsloth Studio Web UI + JupyterLab + notebook + 仅密钥 SSH | 大多数用户。在浏览器中训练和聊天。 |
| `core` | 训练栈 + JupyterLab + notebook，无 Unsloth Studio | Notebook、脚本、CI、更小的拉取。 |
| `nightly-<YYYY.MM.DD>`、`core-nightly-<YYYY.MM.DD>` | 同样两个镜像，每次每日重建对应一个不可变固定版本，保留 60 天 | 可复现的运行。 |

`latest` 和 `core` 每日重建，而非每次合并到 `main` 时重建。两者都是多架构：`linux/amd64` 和 `linux/arm64`（GH200、DGX Spark）。

## 支持的 GPU

Turing（T4、RTX 20）到 Blackwell（B200、GB200、RTX 50、RTX PRO 6000）运行预编译 SASS：`linux/amd64` 上为 `sm_75 sm_80 sm_86 sm_90 sm_100 sm_120`，`linux/arm64` 上为 `sm_80 sm_90 sm_90a sm_100 sm_100a sm_120 sm_120a`。SASS 在同一大版本内向前兼容，所以 Ada 运行 `sm_86` 二进制，B300 和 GB300 运行 `sm_100` 二进制，GB10（DGX Spark）运行 `sm_120` 二进制。镜像内源码构建针对 `7.5;8.0;8.6;8.9;9.0;10.0;12.0+PTX` 编译。

驱动：所有 GPU 上 CUDA 12.8 需 570.26 或更新版本，B300、GB300 和 GB10 需 580 或更新版本。`linux/arm64` 上捆绑的 llama.cpp 是 CUDA 13 构建，因为上游在该平台不提供 CUDA 12 版本，所以训练从 570 起可用，但 GGUF 导出和 Unsloth Studio 聊天需要 580。

Turing 没有 bfloat16；Unsloth 在那里回退到 float16。这些镜像仅支持 CUDA；AMD 请用 [`unsloth/unsloth-rocm`](https://hub.docker.com/r/unsloth/unsloth-rocm)，即训练栈的 ROCm 构建。

## 端口

| 端口 | 服务 | 镜像 |
|---|---|---|
| 8000 | Unsloth Studio（`UNSLOTH_STUDIO_PORT`） | `latest` |
| 8888 | JupyterLab | 两者 |
| 22 | SSH，仅密钥，除非设置 `SSH_KEY` 或 `PUBLIC_KEY` 否则关闭 | `latest` |

## 环境变量

| 变量 | 作用 |
|---|---|
| `UNSLOTH_STUDIO_PASSWORD` | 用户 `unsloth` 的初始 Unsloth Studio 密码；已存储密码后忽略。未设置：生成并打印在日志中，且 Unsloth Studio 一小时后停止，除非修改（`UNSLOTH_STUDIO_BOOTSTRAP_TIMEOUT=0` 可禁用）。 |
| `JUPYTER_PASSWORD` | JupyterLab 密码，由 `latest` 启动器读取。未设置：生成并打印在日志中。`core` 上需自行启动 JupyterLab。 |
| `JUPYTER_PORT` | 容器内 JupyterLab 端口。默认 `8888`。与 Unsloth Studio 端口（`UNSLOTH_STUDIO_PORT`）冲突时拒绝。 |
| `UNSLOTH_STUDIO_PORT` | 容器内 Unsloth Studio 端口，用于 8000 被占用时的 `--network host`。默认 `8000`。 |
| `SSH_KEY` 或 `PUBLIC_KEY` | root 登录的 OpenSSH 公钥；在 22 端口启用 sshd。密码登录永不启用。 |
| `UNSLOTH_ALLOW_CPU=1` | 允许无 GPU 启动（`latest` 已支持）。可见 GPU 时会被丢弃，否则会关闭 Unsloth 的训练补丁。 |
| `UNSLOTH_STUDIO_SECURE=1` | 仅通过 Cloudflare HTTPS 链接提供 Unsloth Studio，容器内绑定回环地址，不发布原始端口。隧道未建立时失败即关闭。 |
| `UNSLOTH_STUDIO_CLOUDFLARE=1` | 同样的 HTTPS 链接，同时仍提供本地端口。不能与 `UNSLOTH_STUDIO_SECURE=1` 同用。 |
| `UNSLOTH_STUDIO_SSL_CERTFILE` | 用此 PEM 证书（完整链）以 HTTPS 提供 Studio，路径在容器内（需挂载）。需配合 `UNSLOTH_STUDIO_SSL_KEYFILE`；不能与 `UNSLOTH_STUDIO_SECURE=1` 或 `UNSLOTH_STUDIO_CLOUDFLARE=1` 同用。 |
| `UNSLOTH_STUDIO_SSL_KEYFILE` | `UNSLOTH_STUDIO_SSL_CERTFILE` 的 PEM 私钥。 |
| `UNSLOTH_JUPYTER_CLOUDFLARE=1` | 通过 Cloudflare 快速隧道发布 JupyterLab 并打印 URL。 |
| `UNSLOTH_SKIP_NOTEBOOK_REFRESH=1` | 启动时不从 GitHub 刷新 notebook；仍使用镜像内置副本。 |
| `UNSLOTH_SKIP_NOTEBOOK_SYNC=1` | 完全不设置 notebook：不在 `/workspace/unsloth-notebooks` 或 `/workspace/Unsloth Notebooks` 创建任何内容。 |
| `HF_TOKEN`、`WANDB_API_KEY` | 转发给 Hugging Face 和 Weights and Biases。 |
| `UNSLOTH_RAG_SOURCE_FOLDERS` | 容器内文件夹的 JSON 数组，如 `'["/workspace/host/docs"]'`，Unsloth Studio 所有者可在浏览器中将其链接为项目或知识库来源。未设置：无。 |
| `UNSLOTH_STUDIO_SHUTDOWN_STOP_TIMEOUT_S` | 容器停止时训练运行保存检查点的时间。默认 `120`，受 `UNSLOTH_STUDIO_TRAINING_STOP_TIMEOUT_S`（默认 `600`）限制。 |

在仅 CPU 主机上，非登录的 `docker exec` 基于镜像构建，而非容器的首个进程，所以 `docker exec <c> python -c "import unsloth"` 仍会要求 GPU。请用 `bash -lc '...'` 或传 `-e UNSLOTH_ALLOW_CPU=1`。

## 卷

工作目录是 `/workspace`。挂载你想保留的内容：

| 容器路径 | 存放内容 |
|---|---|
| `/workspace` | notebook、你对它们的修改及其保存内容（`lora_model/`、`outputs/`）。请用命名卷：否则 `docker rm` 会丢失。镜像放入的文件（如 `smoke_test.py`）保留首个镜像的副本。 |
| `/workspace/host` | 你的文件。在此挂载项目目录。 |
| `/workspace/.cache/huggingface` | 模型下载。挂载主机 HF 缓存以复用。 |
| `/opt/unsloth-studio` | Unsloth Studio 的账户、聊天、项目文件夹、其中创建的技能、输出、导出和运行记录（`latest`）。请用命名卷：否则 `docker rm` 会丢失。 |
| `/workspace/.cache/triton` | 编译后的内核。可选，可加速重启。 |
| `/workspace/unsloth-notebooks` | 同步的 notebook。你的修改在刷新间保留。 |
| `/workspace/Unsloth Notebooks` | 同样 notebook 按主题分组，每次启动重建。 |

容器默认以 root 运行。`core` 上支持 `--user <uid>:<gid>`，可让你挂载上的文件归你所有。`latest` 以 root 运行服务，不支持在 `--user` 下启动。

<a id="studio-data-and-studio-code"></a>

### Unsloth Studio 数据和代码

Unsloth Studio 的代码随镜像位于 `/opt/unsloth-studio-app`，每次启动链接到 `/opt/unsloth-studio`，所以卷只保存你的数据，每个镜像运行自己的代码。

- 拆分前创建的卷保存着旧镜像的代码。较新镜像首次启动时会将其移到 `/opt/unsloth-studio/.unsloth-studio-legacy/` 并链接新代码；不会删除任何内容。新镜像正常后可删除它（`docker exec <c> rm -rf /opt/unsloth-studio/.unsloth-studio-legacy`），以及 `/opt/unsloth-studio/cache/uv` 处 9 GB 的 uv 缓存；或用 `-e UNSLOTH_STUDIO_KEEP_LEGACY=0` 启动以跳过保留。回退到拆分前的镜像需要把这些条目移回，或执行 `docker run --rm -v unsloth-studio:/opt/unsloth-studio --entrypoint unsloth-studio-home <当前镜像> --restore`。
- 请用命名卷，不要绑定挂载 Windows 或 macOS 主机目录：Unsloth Studio