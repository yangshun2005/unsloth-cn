# GPU 点对点通信（`GGML_CUDA_P2P`）及其为何以 NVLink 为门槛

记录此文，是为了避免有人想当然地认为数据中心 GPU 就意味着可用的点对点互联，从而把 `_apply_datacenter_env` 中的门槛"修复"回按产品名放行的白名单。事实并非如此。背景：Issue #10613。

## 摘要

| | 结论 |
|---|---|
| NVLink 互联的多 GPU（拓扑矩阵中的 `NV#`） | **启用 P2P** —— 即 PR #6098 基准测试的配置，张量并行提升 33-51% |
| PCIe 多 GPU（`NODE` / `PHB` / `PXB` / `PIX` / `SYS`） | **不启用 P2P** —— 拷贝可能被静默丢弃 |
| 拓扑无法读取 | **不启用 P2P** —— 未知即视为不可用 |
| 单 GPU | 不适用，无点对点流量 |

`GGML_CUDA_FORCE_CUBLAS_COMPUTE_32F` 不受上述任何影响，仍适用于所有数据中心型号。它是芯片本身的属性，与互联方式无关。

## 它防范的故障

在 IOMMU 处于转换模式的裸机 Linux 上，两块 NVIDIA GPU 之间的 PCIe 点对点拷贝可能被芯片组丢弃，而 CUDA 仍报告 `cudaSuccess`。写入会触发错误（`dmesg` 中的 `DMAR: [DMA Write NO_PASID] ... [fault reason 0x71]`），IOMMU 将其视为不支持的请求并丢弃，而 `cudaMemcpyPeerAsync` 没有"平台吞掉了你的 DMA"这种返回码。

在 llama.cpp 中设置 `GGML_CUDA_P2P` 后，这意味着张量永远到不了。模型会输出 `!!!!!`、`/////`、用英文提问却回复重复的西里尔字母 token，或者流畅的胡言乱语。没有任何日志，也不报错，看起来完全像量化损坏或聊天模板错误。#10613 的报告者为此花了一天时间。

它还与负载相关：某一层放置是否会在总线上产生足够流量，因情况而异，因此同一配置在短提示下可能看起来正常，在长提示下却崩溃。干净的短测试在这里证明不了任何东西。

NVIDIA 将该配置记录为不受支持（[CUDA C++ Programming Guide, IOMMU on Linux](https://docs.nvidia.com/cuda/cuda-programming-guide/index.html#iommu-on-linux)）：裸机 PCIe 点对点拷贝要求禁用 IOMMU。大多数发行版默认启用它，因此"裸机 Linux、无 NVLink"是常见情况，而非边缘情况。

## 为什么按名称白名单行不通

数据中心白名单中有四个系列根本没有 NVLink 连接器：RTX 6000 Ada、RTX PRO 6000、L40 / L40S 和 L4。它们以 2 路、4 路和 8 路工作站及服务器形式出货。产品名称无法告诉你机器是否装有桥接器。

## 为什么也不问驱动

在每次点对点拷贝都会丢弃的主机上，`torch.cuda.can_device_access_peer()` 返回 `True`，`nvidia-smi topo -p2p w` 报告 `OK`。驱动的答案本身就是错的；再问一遍不算验证。vLLM 得出了相同结论，并执行真实的数据完整性检查（`can_actually_p2p`，来自 vllm#2728）。

Unsloth Studio 自行读取拓扑，并要求每个选中的 GPU 对之间都有确认的 NVLink。NVLink 流量不经过 PCIe 根复合体，因此上述 IOMMU 故障类别不适用于它。探测失败即关闭：缺少 `nvidia-smi`、非零退出、超时、矩阵无法解析，或设备掩码无法映射到 PCI 索引，都意味着不启用 P2P。

### 答案从何而来

两个来源，按顺序。第一个给出确定结论的胜出；若两者都无答案，则不启用 P2P。

| 层级 | 来源 | 8x B200 上的开销 |
|---|---|---|
| 1 | NVML，通过 `ctypes` 调用驱动自带的 `libnvidia-ml.so.1` / `nvml.dll` | ~230 ms |
| 2 | `nvidia-smi topo -m` | ~1200 ms |

NVML 随驱动一起提供，因此它与 `nvidia-smi` 同时存在（`nvidia-smi` 本身就是 NVML 客户端），且不增加 Python 依赖。第 1 层调用 `nvmlDeviceGetP2PStatus(a, b, NVML_P2P_CAPS_INDEX_NVLINK)`，这是针对单个 GPU 对的查询。注意它刻意不做的事：一条活动链路若其远端是 NVSwitch，只能证明该 GPU 连接到了交换机，而交换机网络可能被分区，因此"每个 GPU 都有交换机链路"不会被解读为"每对 GPU 都可达"。

任何不完整、不明确的答案都会落到第 2 层：库或符号缺失、任何非零 NVML 返回、设备少于两个、遍历不完整，或肯定结果与任一端点的实时 NVLink 计数矛盾。结果按进程缓存，在启动预热线程中预先填充，使首次模型加载时读到热缓存，且从不阻塞启动。

无论哪一层给出答案，在此测试的硬件上结论一致：在 8x B200 NVSwitch 主机上，NVML 与 `topo -m` 完全一致，56 个有序对全部吻合，双向皆然。纯 PCIe 和部分桥接的主机无法测试，这正是 `UNSLOTH_P2P_TOPO_CROSSCHECK=1` 和 `scripts/p2p_integrity_probe.py` 的用途。

### 部分桥接的机器，以及检查哪些 GPU 对

只检查实际选中的 GPU 对，因此在 4 路或 8 路机器上，若 NVLink 桥接覆盖部分对（比如 0-1 和 2-3），岛间为 PCIe，则在桥接对上运行保留 P2P，而跨岛的选择则不保留。

这里的两个索引空间都来自 nvidia-smi：GPU 选择源自 `nvidia-smi --query-gpu=index`，矩阵源自 `nvidia-smi topo -m`，同一次枚举，因此选择直接索引矩阵。不要把它"翻译"成 CUDA 序号。CUDA 默认按 `FASTEST_FIRST` 顺序枚举，在某种排列下，这种重映射会把跨 PCIe 的选择变成看起来像 NVLink 的选择，并启用本门槛旨在阻止的标志。

未给出显式选择时，可见机器上的每一对都必须是 `NV#`。

日志行会指出否决它的那一对。

## 检查主机

```
nvidia-smi topo -m
```

GPU 对之间为 `NV#` 表示 NVLink，不受影响。`NODE`、`PHB`、`PXB`、`PIX` 或 `SYS` 表示拷贝走 PCIe。

要测试此主机上的点对点拷贝是否真的传输数据：

```
python scripts/p2p_integrity_probe.py
```

它先用哨兵值填充目标，因此不传输任何数据的拷贝可与合法写入零的拷贝区分开，并在多种大小下扫描每个有序对。退出码 0 表示完好，1 表示数据丢失，2 表示无法运行。

## 环境变量

| 变量 | 作用 |
|---|---|
| `UNSLOTH_DISABLE_DC_TUNING=1` | 禁用所有数据中心调优，包括 FP32 累加 |
| `UNSLOTH_DISABLE_DC_P2P=1` | 仅禁用 `GGML_CUDA_P2P`，保留 FP32 累加和 `CUDA_SCALE_LAUNCH_QUEUES`。同时移除继承的 `GGML_CUDA_P2P`，因此即使该变量已在环境其他位置设置也依然生效 |
| `UNSLOTH_FORCE_DC_P2P=1` | 在未验证的互联上启用 P2P（在探测通过后使用）。它无法覆盖 `UNSLOTH_DISABLE_DC_P2P=1`、环境中表示关闭的 `GGML_CUDA_P2P`，或数据中心门槛本身 |
| `UNSLOTH_P2P_TOPO_CROSSCHECK=1` | 运行两个拓扑层级并记录任何分歧，不一致时优先采用 `nvidia-smi topo -m`。仅用于诊断；每个进程都要付出慢速探测的代价。设置期间启动预热会暂停，因为仅 NVML 的预热答案会在加载路径比较两者之前就满足缓存 |

`CUDA_SCALE_LAUNCH_QUEUES` 刻意不以互联为门槛：它设置 CUDA 命令缓冲区大小，不在设备间传输数据，且 #10613 的报告者在受影响主机上单独测量它时结果干净。接收它的主机集合不因本门槛而改变。

### `GGML_CUDA_P2P=0` 不会禁用 P2P

llama.cpp 检查该变量是否存在，而非其值：

```c
// ggml/src/ggml-cuda/ggml-cuda.cu
if (getenv("GGML_CUDA_P2P") != nullptr) { ...
bool use_peer_access = getenv("GGML_CUDA_P2P") != nullptr;
```

因此 `GGML_CUDA_P2P=0` 会**开启**点对点访问。该变量必须完全取消设置。当继承值读作关闭（`0`、`false`、`no`、`off`、空）时，Unsloth Studio 会在所有后端上从 llama-server 环境中删除它，使用户直观的退出写法达到其本意。设为 `1` 则被视为明确请求而予以遵从。