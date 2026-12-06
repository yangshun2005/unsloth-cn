# AMD 上的 Unsloth (ROCm)

无需配置即可在 AMD GPU 上微调和运行 LLM。此镜像包含基于 ROCm 构建的完整训练栈：PyTorch（ROCm 7.2）、Unsloth、unsloth-zoo、带 ROCm 4-bit 修复的 bitsandbytes 构建、triton-rocm、TRL、PEFT 和 diffusers。

这是 [`unsloth/unsloth`](https://hub.docker.com/r/unsloth/unsloth) 的 AMD 对应版本，后者仅支持 CUDA。源码：[`docker/Dockerfile.rocm`](https://github.com/unslothai/unsloth/blob/main/docker/Dockerfile.rocm)。指南：[unsloth.ai/docs](https://unsloth.ai/docs/get-started/install/docker)。

## 快速开始

需要 Docker，Linux 上还需要可用的 amdgpu 驱动。Windows 通过 WSL2 运行，见下文。没有 Docker 的话，从这里开始：

```bash
curl -fsSL https://get.docker.com -o get-docker.sh && sh get-docker.sh
```

AMD GPU 通过内核驱动的设备节点访问，而非容器工具包，因此运行命令与 NVIDIA 不同。Linux 上：

```bash
GPU_FLAGS="--device /dev/kfd"
[ -e /dev/dri ] && GPU_FLAGS="$GPU_FLAGS --device /dev/dri"
for g in video render; do
  gid=$(getent group "$g" | cut -d: -f3)
  [ -n "$gid" ] && GPU_FLAGS="$GPU_FLAGS --group-add $gid"
done

docker run --rm -it \
  $GPU_FLAGS \
  --ipc=host \
  -v unsloth-workspace-rocm:/workspace \
  -v "$HOME/.cache/huggingface":/workspace/.cache/huggingface \
  unsloth/unsloth-rocm
```

这几行按 `docker/run.sh` 的方式构建参数，每一部分都有其作用。`--group-add` 需要数字组 ID，因为组名是在容器内解析的，而宿主机上的 `video` 和 `render` 组在容器内不存在，传组名可能添加错误的组，导致 `/dev/kfd` 不可读。精简的宿主机可能根本没有 `render` 组，此时 `--group-add "$(getent group render | cut -d: -f3)"` 会展开为空参数。Docker 拒绝在设备不存在时启动，因此仅在 `/dev/dri` 存在时才指定它，让入口点解释驱动不完整，而不是在守护进程中失败。

Windows 上没有 `/dev/kfd`。WSL2 通过 DXG 桥接访问显卡，因此参数是 `/dev/dxg` 节点、运行时的 opt-in，以及宿主机的 `librocdxg` 及其从 WSL 自身 lib 目录加载的 `libdxcore`（镜像无法附带 `librocdxg`：其构建需要 Windows SDK 头文件）。这需要宿主机上的 ROCm for WSL（`scripts/install_rocm_wsl_strixhalo.sh` 可安装），在 WSL 发行版内运行的 docker 引擎（Docker Desktop 自带的引擎不暴露任何节点），以及按架构构建的镜像：通用镜像的 torch 捆绑了 `librocprofiler-sdk`，它在桥接上会中止，入口点在此之前就会拒绝。在按架构的标签发布之前，用 `ROCM_GFX=<你的 gfx> bash docker/build.sh --rocm` 构建一个，它会在本地打上 `unsloth-rocm:latest` 标签。该构建面向 Strix APU 和 RDNA4（`gfx1150`、`gfx1151`、`gfx1152`、`gfx1200`、`gfx1201`）；RDNA3 显卡（`gfx1100` 到 `gfx1103`）尚无桥接路径，因为 Dockerfile 未将它们映射到 AMD 的 `gfx110X-all` wheel。然后：

```bash
GPU_FLAGS="--device /dev/dxg -e HSA_ENABLE_DXG_DETECTION=1 \
  -v /opt/rocm/lib/librocdxg.so.1:/usr/lib/x86_64-linux-gnu/librocdxg.so:ro \
  -v /usr/lib/wsl/lib:/usr/lib/wsl/lib:ro -e LD_LIBRARY_PATH=/usr/lib/wsl/lib"

docker run --rm -it \
  $GPU_FLAGS \
  --ipc=host \
  -v unsloth-workspace-rocm:/workspace \
  -v "$HOME/.cache/huggingface":/workspace/.cache/huggingface \
  unsloth-rocm:latest
```

这里没有 `--group-add`：WSL 向所有人暴露 `/dev/dxg`，且没有 `render` 组。

如果你在意下载内容，Hugging Face 挂载不是可选的：容器内的 `HF_HOME` 是 `/workspace/.cache/huggingface`，位于容器的可写层，不挂载的话每次 `docker rm` 后都要重新下载所有模型。

或者让启动器为你处理设备节点、组 ID 和挂载，Linux 和 WSL 皆可。它默认使用已发布的镜像，因此在 WSL 上请指定上面构建的镜像：

```bash
curl -fsSL https://raw.githubusercontent.com/unslothai/unsloth/main/docker/run.sh -o run.sh
bash run.sh --rocm                                   # Linux
UNSLOTH_IMAGE=unsloth-rocm:latest bash run.sh --rocm # WSL
```

先确认 GPU 可见，`GPU_FLAGS` 按上述设置（WSL 上用 `unsloth-rocm:latest` 替代 `unsloth/unsloth-rocm`）：

```bash
docker run --rm $GPU_FLAGS \
  -v "$HOME/.cache/huggingface":/workspace/.cache/huggingface \
  unsloth/unsloth-rocm python /workspace/smoke_test_rocm.py
```

这会在 1B 模型上运行真实的 5 步 LoRA，GPU 不可用时大声失败。缓存挂载是为了让第二次尝试复用模型而非重新下载：容器是 `--rm`，不挂载的话每次运行都从零开始。

## 标签

| 标签 | 说明 |
|---|---|
| `latest` | 来自 `main` 的当前构建，linux/amd64 |
| `sha-<commit>` | 同一镜像，固定到其构建所用的提交 |
| `nightly` | 每周定时构建 |
| `gfx1150`、`gfx1151`、`gfx1152`、`gfx1200`、`gfx1201` | 使用 AMD 按架构 wheel 的构建（发布后） |
| `studio` | `latest` 加上 Unsloth Studio 的 Web UI（端口 8000）、带 Unsloth notebook 的 JupyterLab（端口 8888），来自 [`docker/Dockerfile.studio-rocm`](https://github.com/unslothai/unsloth/blob/main/docker/Dockerfile.studio-rocm)。上述每个标签都有基于同一基础构建的 `-studio` 孪生版本 |

需要可复现性时请固定 digest。`latest` 会变动。

## 支持的硬件

RDNA2 及更新，以及 CDNA，但 `gfx1033` 除外。镜像基于通用 ROCm 7.2 PyTorch 索引构建，覆盖大多数显卡。

三种情况需注意：

- **Strix Halo / Strix Point APU（`gfx1150`、`gfx1151`、`gfx1152`）和 RDNA4（`gfx1200`、`gfx1201`）** 可在通用 wheel 上运行，入口点启动时会说明，但 AMD 的按架构 wheel 带有通用索引缺少的修复，不仅是调优：`gfx1151` 上的 `_grouped_mm` 段错误就是其中之一。通用镜像对你所运行的内容很可能可用，下文所有测量均在其上完成，但如果在这些架构上训练崩溃，用 `ROCM_GFX=gfx1151`（或你的架构）重建是修复而非提速。
- **Van Gogh（`gfx1033`，Steam Deck）** 被直接拒绝。它是 RDNA2，但在 ROCm 下训练会发散到 NaN，而前向传播看起来正常，因此入口点退出而非在其上训练，`HSA_OVERRIDE_GFX_VERSION` 也无济于事，因为它隐藏的是芯片而非算术。
- **Vega 20（`gfx906`）** 在 ROCm 6.3 之后失去了内核。用 `ROCM_GFX=gfx906` 和 `ROCM_VERSION=6.3.4` 构建；该变体不含 bitsandbytes，因为没有预构建 wheel 携带 gfx906 内核。

容器会打印其发现的内容，并拒绝启动而非静默回退到 CPU。设置 `UNSLOTH_SKIP_GPU_CHECK=1` 可跳过诊断。

## 测量结果

在 Radeon 8060S（`gfx1151`，Strix Halo）上，针对已发布的 `latest` digest：

| 工作负载 | 结果 |
|---|---|
| 4-bit QLoRA，5 步，Llama 3.2 1B | loss 2.8146 到 1.2242 |
| 文本到图像，sd-turbo，4 步，512px | 118 秒，峰值 VRAM 4.21 GB |
| 文本到视频，text-to-video-ms-1.7b，8 帧，256px | 279 秒，峰值 VRAM 4.77 GB |

扩散输出与 NVIDIA B200 上相同种子在像素分布上小数点后三位一致，因此这是数值一致而非仅仅"能跑"。速度是另一回事：共享系统内存的集成 APU 在这两代上比数据中心卡慢约 25 到 50 倍。

独立 RDNA2、RDNA4 和 CDNA 显卡未包含在该测试中。

## 镜像包含与不包含的内容

包含：PyTorch with ROCm、Unsloth、unsloth-zoo、transformers、TRL、PEFT、accelerate、bitsandbytes、triton-rocm、diffusers、timm。

`latest` 不包含（与 `unsloth/unsloth` 不同）：Unsloth Studio 及其 Web UI、JupyterLab、预构建的 llama.cpp 和 whisper.cpp、vLLM 和 xformers。`latest` 是训练镜像。

`studio` 标签添加 Unsloth Studio、带 Unsloth notebook 的 JupyterLab（`AMD-*` 系列优先）以及用于 GGUF 聊天的 Vulkan llama.cpp，仍不含 whisper.cpp、vLLM 或 xformers。训练、notebook、UI 和 GGUF 聊天都使用 GPU。GGUF 聊天通过 Vulkan（Mesa 的 RADV 驱动）在 `/dev/dri` 上访问显卡，覆盖 RDNA 显卡而无需将镜像固定到某一架构；在 CDNA（RADV 不驱动）或 WSL2 桥接上，它改为在 CPU 上运行。Vulkan 不读取 `HIP_VISIBLE_DEVICES`：在多块 AMD GPU 的宿主机上，在 Studio 中选择聊天 GPU，或只传该卡的 `/dev/dri/renderD*` 节点。Studio 的数据（账户、聊天、项目文件夹、在其中创建的技能、输出）位于 `/opt/unsloth-studio`，在此挂载卷以保留，并在 `/workspace` 挂载一个用于 notebook、你的编辑及其保存内容（在迁移到卷之前由镜像创建的项目和技能仍留在容器内的 `/root/Documents` 和 `/root/.agents/skills`，因此在 `docker rm` 前复制出来；技能放入 `/opt/unsloth-studio/skills`），`GPU_FLAGS` 按快速开始设置：

```bash
docker run --rm $GPU_FLAGS --ipc=host -p 127.0.0.1:8000:8000 -p 127.0.0.1:8888:8888 \
  -v unsloth-studio-rocm:/opt/unsloth-studio \
  -v unsloth-workspace-rocm:/workspace \
  -v "$HOME/.cache/huggingface":/workspace/.cache/huggingface \
  unsloth/unsloth-rocm:studio
```

## 环境变量

| 变量 | 作用 |
|---|---|
| `UNSLOTH_SKIP_GPU_CHECK=1` | 跳过启动诊断 |
| `HSA_OVERRIDE_GFX_VERSION` | 将不支持的卡呈现为支持的卡。对带有该卡原生内核的镜像忽略 |
| `HF_TOKEN` | 为受限模型转发 |
| `UNSLOTH_STUDIO_PASSWORD` | `studio` 标签：初始管理员密码，仅首次启动；已存储后忽略。未设置时，Unsloth Studio 生成一个并在日志中说明写入的文件 |

模型下载落在 `/workspace/.cache/huggingface`，除非挂载，否则位于容器的可写层。挂载以保留它们，并复用宿主机已下载的内容。

构建自身的记录在镜像中：`cat /etc/unsloth-rocm-build` 报告 ROCm 版本、wheel 索引及其构建所用架构，`/opt/unsloth-venv/requirements.lock.txt` 是解析后的包集合。

## 链接

- 源码和 Issue：[github.com/unslothai/unsloth](https://github.com/unslothai/unsloth)
- Docker 文件：[`docker/`](https://github.com/unslothai/unsloth/tree/main/docker)
- 文档：[unsloth.ai/docs](https://unsloth.ai/docs)
- 许可证：镜像标记为 `Apache-2.0 AND AGPL-3.0-only`。[Apache-2.0](https://github.com/unslothai/unsloth/blob/main/LICENSE) 覆盖仓库和训练栈。[AGPL-3.0](https://github.com/unslothai/unsloth/blob/main/studio/LICENSE.AGPL-3.0) 部分是为本镜像附带的一个 AGPL 文件 `/workspace/smoke_test_rocm.py`，它带有 `AGPL-3.0-only` 头；Unsloth Studio 本身仅在 `studio` 标签中。