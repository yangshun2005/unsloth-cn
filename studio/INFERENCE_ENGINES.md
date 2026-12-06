# 可选推理引擎

Unsloth 可安装并运行 vLLM 或 SGLang，用于本地文本和图像对话。安装为可选操作。选择模型，打开其运行设置，选择 **推理引擎**。选择 **安装引擎** 以安装并加载所选模型。选择 **默认** 则返回 Unsloth 的常规后端。记住的模型设置包含引擎选择。

**设置 > 系统 > 推理引擎** 提供安装、取消、修复、移除以及恢复先前安装。更改已安装引擎前请先卸载模型。面板关闭后安装继续；若安装完成前面板关闭，返回时使用 **加载模型**。移除引擎会保留已下载的模型和共享包缓存。安装进度显示在共享下载面板中，刷新页面后恢复。它显示实时包管理器输出和可展开的详情。模型设置显示简要安装状态和取消操作，不重复进度条或实时日志。进度条保持不确定状态，因为安装程序不报告可靠的字节总数；Unsloth 不会编造百分比、传输速度或预计剩余时间。

## 初始支持

此实验性配置要求 Linux x86_64、glibc 2.34 或更新版本、计算能力 8.0 或更新的 NVIDIA GPU，以及驱动 580 或更新版本；vLLM 也可在 AMD GPU 上运行（见 [AMD GPU](#amd-gpus)）。它使用模型的标准对话模板和各引擎的原生模型加载器。在模型设置中选择一个或多个 GPU。使用多个 GPU 时，选择 **多 GPU 模式**：

- **张量并行** 在模型层内拆分计算。这是现有设置的默认值。Unsloth 在卸载当前模型前检查头和层维度。
- **流水线并行** 将不同层放置在每个 GPU 上。它可减少无 NVLink 系统上的通信开销。层分配遵循引擎的默认分区；Unsloth 不会自动平衡不等的显卡。
- **副本（数据并行）** 将请求分发到各 GPU 工作进程。稠密模型需要在每个 GPU 上有一份完整模型副本和缓存。原生 vLLM 数据并行可将 MoE 专家分片到各工作进程，因此对每种架构而言这些并非独立完整副本。

所有选中的设备必须满足硬件要求。引擎会验证所选模式的模型和量化支持。这些模式使用单台机器；不提供张量/流水线/数据组合配置。文本和视觉架构由所选引擎验证。个别模型仍可能超出可用内存或需要不支持的核函数。

OpenAI 对话请求支持客户端自有的工具调用、流式参数和工具结果历史。Unsloth 还可通过共享的审批和执行流程执行其现有的内置工具和 MCP 工具。原生输出解析器根据模型的 Jinja 模板语法选择；Unsloth 不替换模板。工具语法无法识别的模型仍可用于普通对话。固定版本的 SGLang 即使设置 `parallel_tool_calls: false` 也可能返回多个调用。旧版补全和 Anthropic 端点保留其现有的 GGUF 要求；启用工具的提示无法进行精确 token 计数。

结构化输出（`response_format`）和续写被截断的回复由引擎提供；在思路中途被截断的回复无法续写。LoRA 适配器、音频/视频输入和推理控制不在此配置范围内。自定义模型代码使用现有的 trust-remote-code 同意设置。多节点服务（一个模型跨两台或更多机器，例如两台 DGX Spark）不属于此版本；上述所有模式均在单台机器上运行。引擎服务器遵守 Unsloth 的显存预算，上限为所选 GPU 中约束最紧的实测空闲内存比例，每 GPU 至少保留 512 MiB 供驱动分配。GPU 内存不被视为单一池：每个设备必须容纳自己的分片和运行时分配。训练在分配 GPU 内存前会驱逐它们。启动包括模型下载和核函数编译，可能需要数分钟。UI 报告各阶段，不编造进度百分比。

加载 API 接受 `engine_parallelism`：`tensor`（默认）、`pipeline` 或 `data`。所选模式跨越 `gpu_ids`；其他并行维度保持为一。例如，`{"engine": "vllm", "gpu_ids": [0, 1], "engine_parallelism": "pipeline"}` 使用两个流水线阶段，张量并行大小为 1。仅选择一个 GPU 时，所有并行大小均为 1，保存的模式保留供以后多 GPU 加载使用。

现有的 `tensor_parallel` 请求开关仍为 GGUF 设置。可选引擎的加载和状态响应报告 `engine_parallelism`、所选 GPU ID 以及张量并行是否实际启用。记住的模型设置和 API 自动加载保留模式和 GPU 顺序。更改任一者都需要重新加载。

## 精度与图像

现有模型设置包含可选引擎的 **精度** 选择器：

- **模型默认** 让引擎检测检查点的 dtype 或存储的量化，包括兼容的 AWQ、GPTQ、FP8 和 BitsAndBytes 检查点。
- **BF16** 和 **FP16** 为未量化检查点选择 16 位 dtype。
- **4-bit** 在 vLLM 张量/数据模式下使用 BitsAndBytes 转换未量化检查点，或在 vLLM 流水线模式和 SGLang 中使用 TorchAO。
- **INT8** 使用引擎原生的 TorchAO 仅权重量化转换。
- **FP8** 使用 vLLM 的 TorchAO 仅权重转换。SGLang 在 Ada 及更新 GPU 上使用原生 FP8 转换，在 Ampere 上使用 TorchAO 仅权重转换。

可用核函数取决于模型和 GPU。预量化检查点使用 **模型默认**，不会被重新量化。预量化的 BitsAndBytes 模型在这些固定版本的引擎中无法使用张量并行。SGLang 也无法将这些预量化权重拆分到流水线阶段；请改用副本，或使用未量化检查点并在加载时进行 4-bit 转换。其他组合使用原生加载器并保留其模型特定约束。Ampere GPU 上的 FP8 转换和 SGLang 预量化 BitsAndBytes INT8 使用 eager 执行，因为其编译路径与这些固定依赖不兼容。转换在加载期间可能需要比最终模型占用更多的内存。依赖配置变更会在从选择器加载前显示 **更新引擎**。

加载 API 接受 `engine_precision`：`auto`、`bf16`、`fp16`、`int4`、`int8` 或 `fp8`。记住的设置和状态响应保留该值。显式发送 `load_in_4bit: true` 而未指定 `engine_precision` 的现有 API 客户端会选择 4-bit 转换。更改精度需要重新加载。

视觉模型接受纯文本对话和 OpenAI `image_url` 内容部分，包括多张图像和先前轮次的图像。Unsloth 将原始图像字节转发给引擎，自身获取远程 URL，限制与其他后端相同。所选模型决定其图像和上下文限制。

## 环境与缓存设计

引擎在 Unsloth 主目录 `engines` 目录下的环境中以独立进程运行。Unsloth 从不将引擎包导入其自身的 Python 进程。编译器缓存（包括 Triton）按每个引擎配置、模型、精度、上下文和 GPU 选择隔离，以避免复用不兼容的核函数。提交的需求配置锁定 Python 3.13 的版本和 wheel 哈希（ROCm 锁定：Python 3.12）。每个引擎对其可共享的每个 PyTorch 构建有一个锁定版本，最新优先：

| 引擎 | 版本 | PyTorch | 锁定文件 |
|---|---|---|---|
| vLLM | 0.30.0 | 2.13.0 (CUDA 13.0) | `vllm-linux-cu130-torch213.txt` |
| vLLM | 0.26.0 | 2.11.0 (CUDA 13.0) | `vllm-linux-cu130.txt` |
| SGLang | 0.5.20 | 2.13.0 (CUDA 13.0) | `sglang-linux-cu130-torch213.txt` |
| SGLang | 0.5.17 | 2.11.0 (CUDA 13.0) | `sglang-linux-cu130.txt` |
| AMD 上的 vLLM | 0.30.0 | 2.12.0 (ROCm 7.2) | `vllm-linux-rocm723.txt` |

Unsloth 安装基于其自身 PyTorch 构建的版本，因此新安装（torch 2.13）和现有默认安装（torch 2.11）都可共享。任何其他 PyTorch（2.10、2.12、CUDA 12 构建）会在完整的隔离环境中获得最新版本，因为没有 vLLM 或 SGLang 版本基于它构建。Windows 主机在 WSL 内安装最新版本。

引擎无法共享 Unsloth 的 site-packages：它们固定了 Unsloth 不使用的 Transformers 和其他包版本，且彼此冲突。它们可共享其解释器、PyTorch 和 CUDA 库。当 Unsloth 运行 Python 3.13 且其 torch（连同 torch 加载的 Triton 和 NVIDIA 包）恰好是某引擎锁定的版本时，引擎环境使用 Unsloth 的解释器，仅包含 Unsloth 缺少或版本不同的锁定包。`.pth` 文件在引擎自身 site-packages 之后添加 Unsloth 的 site-packages，因此引擎的固定版本优先，多进程工作进程看到相同的包。torch 接受为范围的 CUDA 库（nvjitlink）只需满足每个锁定包的要求。否则，例如使用其他 torch 版本或 CUDA 构建时，引擎会从最新锁定获得完整的隔离环境。

共享环境记录其检查所依据的 Unsloth 包。若 Unsloth 更新更改了其中任何一个，或 Python 版本变化，引擎会报告可用更新，拒绝加载直到修复，且无法回滚到基于旧包构建的环境。修复会复用缓存的下载。

安装使用共享 uv 缓存，配置了 `UV_CACHE_DIR` 时遵循它。否则复用安装程序记录的缓存路径，以 Unsloth 自身缓存作为回退。写时复制克隆允许相同缓存文件在支持的文件系统上共享存储；uv 在其他地方回退到复制。环境不会将可变文件硬链接到 Unsloth 的 Python 环境。现有安装可能使用不同的 Torch 或 CUDA 构建，或可能不保留缓存的 wheel，因此不承诺固定的磁盘节省。模型下载使用 Unsloth 配置的 Hugging Face 缓存。

独占文件锁保护跨 Unsloth 进程的安装和移除。运行中的引擎持有共享租约。暂存环境必须通过依赖、CUDA 导入和服务器入口点检查，然后原子活动标记才会更改。依赖检查在引擎的解释器中运行，因此覆盖共享环境的两层：每个锁定包必须解析到其锁定版本，且其要求得到满足。失败或取消的安装保留先前的标记。成功修复保留一个先前环境用于恢复。显式恢复较旧配置允许模型加载，同时仍提供固定更新。该选择在重启和修复失败后保留；成功更新会替换它。中断的任务在重启 Unsloth 后报告。

服务器绑定到回环地址，使用随机端口和认证密钥。Unsloth 拥有其进程树、启动取消、健康检查、流式取消和 GPU 交接。这些引擎参与本地模型生命周期。它们不是外部提供者注册表中的条目。

引擎适配器拥有命令行和启动阶段；编排器仍是驻留模型状态的来源。HTTP 响应清理与外部 OpenAI 传输共享。有界异步桥接为编排器提供同步流式传输，而不让慢速消费者缓冲无限输出。子进程通过 Unsloth 的进程生命周期线程生成，以便在请求其启动的短生命周期线程结束后继续存活。

控件使用共享的 Select、Switch 和 Settings 组件。新文案位于翻译目录中，未翻译的语言区域有显式英文回退。

SGLang 在此配置中使用 Triton 注意力和 PyTorch 采样，因此其默认 FlashInfer JIT 路径不需要匹配的系统 CUDA 工具包。Ninja 等运行时可执行文件首先从引擎环境解析，然后从共享引擎的 Unsloth 环境解析。对于张量并行，SGLang 探测 GPU 对等访问，在对等访问不可用时回退到其标准集合通信。其等空闲内存保护对这些受管组禁用：Unsloth 检查每个 GPU，SGLang 根据各 rank 的最小可用内存设置其缓存大小。这允许内存容量不同的显卡，而不将其显存视为单一池。

## AMD GPU

vLLM 在 AMD GPU 上从 vLLM 自身的 ROCm 构建运行：vLLM 0.30.0 及其为 ROCm 7.2 发布的 PyTorch 2.12（`vllm-linux-rocm723.txt`）。SGLang 仅限 NVIDIA。当 Unsloth 自身的 PyTorch 是 ROCm 构建时，或在 Linux 上内核列出 AMD GPU 且未加载 NVIDIA 驱动时，Unsloth 选择 ROCm 构建。

在 Linux 上，主机需要：

- x86_64 和 glibc 2.39 或更新版本：wheel 为 `manylinux_2_39`，如 Ubuntu 24.04 上。
- `/opt/rocm` 中的 ROCm 7.2 或更新的 7.x 版本及其数学库。vLLM 的 PyTorch 链接主机的 ROCm（MIOpen、rocBLAS、hipBLASLt、RCCL 等）而非捆绑它。
- Open MPI 4 和 libnuma，该 PyTorch 也链接它们（Ubuntu 24.04 上为 `libopenmpi3t64 libnuma1`）。
- C 编译器：Triton 在引擎首次编译核函数时构建其 HIP 驱动模块。
- 访问 `/dev/kfd`（`render` 和 `video` 组）。
- GPU 的 gfx 目标为 vLLM 的 ROCm 核函数所构建的：gfx90a、gfx942、gfx950、gfx1100、gfx1101、gfx1150、gfx1151、gfx1200 或 gfx1201。Unsloth 读取 GPU 向 PyTorch 呈现的目标，因此 Unsloth 环境中的 `HSA_OVERRIDE_GFX_VERSION` 也适用于引擎。

引擎始终在 uv 管理的 CPython 3.12 上获得隔离环境：vLLM 仅为 CPython 3.12 发布其 ROCm 构建，且 Triton 针对解释器的 `Python.h` 编译，发行版 Python 缺少其 `-dev` 包时没有该文件。其设备掩码将 `HIP_VISIBLE_DEVICES` 和 `CUDA_VISIBLE_DEVICES` 设为相同 id（vLLM 拒绝不匹配），通过继承的 `ROCR_VISIBLE_DEVICES` 转换。内存预算来自引擎自身的 PyTorch 而非 nvidia-smi。模型默认、BF16、FP16、INT8 和 FP8 可用。4-bit 转换和预量化 BitsAndBytes 检查点在驻留模型卸载前被拒绝，因为 vLLM 的 ROCm 构建没有 BitsAndBytes。

在 Windows 上，引擎在 Unsloth 的 WSL 发行版中运行，与 NVIDIA 上相同，使用一个 AMD GPU。安装它还会从 AMD 的 apt 仓库将 ROCm 7.2.1 安装到该发行版，以及来自 `ROCm/librocdxg` v1.2.2 的 AMD 预构建 WSL 包：`rocdxg-roct`（HSA 运行时通过 `/dev/dxg` 到 Windows 驱动的桥接）和 `rocdxg-amd-smi-lib`（vLLM 通过它检测 GPU）。apt 密钥和两个包均以 sha256 固定。AMD Windows 驱动必须将 GPU 暴露给 WSL。引擎以 `HSA_ENABLE_DXG_DETECTION=1`、`LD_LIBRARY_PATH=/opt/rocm-wsl/lib` 和 `ROCPROFILER_REGISTER_ENABLED=0` 运行：vLLM 的 PyTorch 链接的 rocprofiler-sdk 在没有 WSL 缺少的 KFD sysfs 拓扑时会中止 HIP 启动。HIP 在 WSL 下报告的池是专用内存加上主机 RAM 的一部分，超出主机可支持的分配会停滞而非失败，因此 Unsloth 对独立显卡按其专用内存预算，对 APU 按其专用内存加上 Windows 报告可用 RAM 的 80% 预算。当 Windows 两者都不报告时，预算回退到 WSL VM 的可用内存，若也无法读取则拒绝加载。此在一台 Strix Halo 机器上测量。

## 自定义 FastFlowLM 运行时

Studio 通常自动配置 FastFlowLM。要在 Windows 或 Linux x86-64 上使用本地运行时，在启动 Studio 的环境中设置以下任一变量，然后在应用中启用 NPU。

- `UNSLOTH_LEMONADE_ARCHIVE` 接受当前平台 Lemonade 可嵌入归档的绝对路径（Windows 上 `.zip`，Linux 上 `.tar.gz`）。Studio 使用该构建的 FastFlowLM 下载设置。
- `UNSLOTH_FLM_NPU_BIN` 接受解压后的 `flm.exe` 或 `flm` 的绝对路径。将其伴随文件放在旁边。使用支持外部 FastFlowLM 二进制的 Lemonade 构建，必要时用第一个选项提供其归档。

对于显式配置的运行时，Studio 通过 Lemonade 检查 NPU 可用性和后端就绪状态，并让其下载模型。取消设置两个变量并重启 Studio 以返回自动配置。

## 维护配置

从仓库根目录使用 uv 运行。首先用默认 Unsloth 安装的 `uv pip freeze` 为每个输出文件播种：uv 优先选择输出文件中已有的版本，这使每个引擎自身的层保持较小。

```sh
cd studio/backend/requirements/engines
for lock in vllm-linux-cu130-torch213 vllm-linux-cu130 sglang-linux-cu130-torch213 sglang-linux-cu130; do
  uv pip compile $lock.in --python-version 3.13
```