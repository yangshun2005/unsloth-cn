# RDNA2 APU 上的 ROCm（Steam Deck / gfx1033）

针对 AMD RDNA2 集成 GPU 的实测结论，记录在此，以免有人想当然地认为 ROCm 必然是快路径，从而把 `install_llama_prebuilt.py` 中的路由决策（`has_amd_gpu_without_rocm`、Linux Vulkan 分支）又"修"回 ROCm。

硬件：Valve Steam Deck LCD，AMD Van Gogh，`gfx1033`，8 CU RDNA2，16 GB LPDDR5 共享内存，默认 UMA 划拨 1 GB。SteamOS 3（不可变系统，无系统级 ROCm）。

## 总结

| | 结论 |
|---|---|
| 通过 **Vulkan** 进行 GGUF 推理 | **可用，最快**——即默认发布配置 |
| 通过 ROCm 进行 GGUF 推理 | 可用，但比 CPU 还慢 |
| 通过 ROCm 进行 **PyTorch 训练** | **数值错误——不要启用** |
| 通过 CPU 进行 PyTorch 训练 | 正确 |

## 1. 推理：Vulkan 大幅胜出

`llama-bench`，Qwen2.5-0.5B-Instruct Q4_0，`-p 128 -n 64 -ngl 99 -r 2`，单次会话：

| 后端 | prompt t/s | 生成 t/s |
|---|---|---|
| **Vulkan (RADV)** | **1444.80 ± 8.03** | **112.81 ± 18.32** |
| CPU（`-ngl 0`） | 753.08 ± 43.65 | 49.76 ± 2.15 |
| ROCm `gfx103X` 预编译版，经 `HSA_OVERRIDE_GFX_VERSION=10.3.0` | 802.06 ± 431.34 | 17.51 ± 1.89 |

ROCm 比 Vulkan 慢约 6 倍，比纯 CPU 慢约 3 倍，且 prompt 吞吐量极不稳定。

**针对真实架构从源码构建 llama.cpp 也无济于事。** 用同一源码提交，以 `-DGGML_HIP=ON -DAMDGPU_TARGETS=gfx1033` 针对 AMD 原生 gfx1033 `rocm-sdk` wheel 构建（设备报告 `gfx1033 (0x1033)`，无 `HSA_OVERRIDE`），三者均在同一会话中测量：

| 后端 | prompt t/s | 生成 t/s |
|---|---|---|
| 原生 `gfx1033`（自行构建） | 864.60 ± 163.37 | 12.46 ± 0.34 |
| Vulkan (RADV) | 1268.85 ± 1.12 | 62.16 ± 9.99 |
| CPU | 686.43 ± 9.76 | 32.16 ± 0.42 |

根因：**gfx1033 的 142 个 rocBLAS Tensile 文件中有 108 个名为 `fallback`**（76%）。AMD 发布了该架构，却从未为其调优 GEMM 内核，因此"原生但未调优"输给"外来但已调优"（`gfx1030`），而两者都输给 Vulkan。重新编译无法凭空造出调优库；那需要 Tensile 的调优流水线，而它所需内存远超本设备。

内存*不是*瓶颈，因此调高 BIOS UMA 划拨不会改变结论：llama.cpp 的 ROCm 后端经 UMA 检测报告 8192 MiB（空闲 4478），Vulkan 报告 9216 MiB（空闲 7361），均远超 1 GB 划拨。

## 2. 训练：ROCm 产生错误结果

相同种子、初始化和数据；在 64→64→1 MLP 上用 MSE 损失跑 60 步 SGD：

| 技术栈 | CPU 最终损失 | GPU 最终损失 |
|---|---|---|
| rocm7.2 / torch 2.11（`HSA_OVERRIDE` gfx1030） | 0.1148 | 17.4674 |
| rocm7.1 / torch 2.10（`HSA_OVERRIDE` gfx1030） | 0.1148 | **-0.7765 → nan** |
| 原生 gfx1033，TheRock torch 2.13 + ROCm 7.15 | 0.1148 | **nan** |

MSE 损失不可能为负，且 `torch.autograd.gradcheck` 在 float64 下三者全部失败（原生构建报"backward is not reentrant"——相同输入和 `grad_output` 在多次运行间产生不同梯度）。运行时还会抛出 `HSA_STATUS_ERROR_EXCEPTION`（代码 `0x1016`），并在负载下挂起 GPU 队列。

前向计算正常——整模块前向与 CPU 匹配到 `4.2e-07`，损失匹配到七位有效数字——所以问题明确出在反向传播。三个独立的 ROCm 版本以相同方式失败，包括 AMD 自己的原生 gfx1033 构建，因此这是硬件/驱动问题，而非打包或版本问题。

通过 PyTorch 的纯前向推理也在 40 次 fp32 运行中有 1 次与 CPU 不一致，因此同样不可靠。此处训练栈的正确默认是 CPU。

## 3. 调试此硬件的两个陷阱

* **未设置 `HSA_OVERRIDE_GFX_VERSION` 时，GPU 操作会段错误**而非降级——`torch.randn(256, 256, device="cuda") @ itself` 直接 core dump。设备仍会枚举，`torch.cuda.is_available()` 仍返回 `True`，所以事先没有任何警告。
* 在 `HSA_OVERRIDE` 技术栈上，**`.item()` 可能返回上一次归约的值**：在 `x.sum().item()` 之后，对同一张量调用 `x.max().item()` 会返回那个和。`.cpu().item()` 和 `float()` 是安全的。这会静默伪造出看似合理的数字，很容易被误认为计算 bug。AMD 原生 gfx1033 构建修复了此问题；上述训练失败在其之后依然存在。

## 4. 为何 Vulkan 路由普遍覆盖 AMD

Linux Vulkan 分支接受任何无可用 ROCm 的 AMD GPU，不限于此型号。ROCm 支持的 AMD 硬件名单很短——APU 尤其最少——且许多发行版自带 Mesa/RADV 而从未安装 ROCm，因此这一群体很大，此前却在有 GPU 的主机上拿到纯 CPU 二进制。

放宽它是安全的，因为 **Vulkan 包是 CPU 包的超集**：它在 `libggml-vulkan.so` 之外附带相同的 `libggml-cpu-*.so` 变体。没有可用 Vulkan 设备时，它枚举到零个设备并回退到 CPU 后端——已通过移除 Vulkan ICD 后运行 `--list-devices` 验证，输出为空且退出码 0。因此，最终没有可用 Vulkan 的主机落点与今天完全一致，而有的主机则能用上 GPU。上述数据正是有 Vulkan 时优先选择它的依据。

该探测仅在没有可用 NVIDIA 且没有 ROCm 时运行，因此 ROCm 可用的主机会保留 ROCm 分支；该标志无法将其改道。这类主机同时会解析到 `cpu` 的 torch 索引——当存在 AMD GPU 而无 ROCm 时，`get_torch_index_url` 回退到 CPU——因此最终得到 CPU 训练栈加 Vulkan 推理，这正是本硬件上端到端验证过的组合。