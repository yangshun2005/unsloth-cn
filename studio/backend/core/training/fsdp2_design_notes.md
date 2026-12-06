# Unsloth 扩散 DiT 训练器的多 GPU（FSDP2）设计

状态：仅设计。本文档范围内不含实现。

## 目标与范围

为 `core/training/diffusion_dit_trainer.py` 增加可选的多 GPU 路径，适用于稠密基础精度（bf16 和 fp8）。单 GPU 路径仍为默认且保持不变；仅当以 `world_size > 1` 启动且 `base_precision` 为 `bf16` 或 `fp8` 时，FSDP2 路径才启用。

明确不在范围内：

- torchao int8（`Int8WeightOnlyConfig`）：量化权重是张量子类，`fully_shard` 需要在该子类外再包一层 DTensor。DTensor 套子类的组合是已知的棘手点（两层 `__torch_dispatch__` 之间的分发顺序无保证，且对打包的 int8 载荷做 reduce-scatter 未定义）。int8 仅支持单 GPU；当请求 int8 + 多 GPU 时，训练器应抛出明确错误，而非尝试执行。
- nf4（bitsandbytes）：bnb 4-bit `Params4bit` 同样与 `fully_shard` 不兼容。多 GPU QLoRA 需要每 rank 复制基础权重（仅对 LoRA 参数做 DDP），这是另一套更简单的设计；下文提及。
- 流水线/张量/上下文并行。Unsloth DiT 可放入单节点；FSDP2 数据并行即为全部设计。

## 包装方案（内置，不导入）

在 `core/training/` 内置一个最小 FSDP2 辅助模块，参照参考配方模式（自动流水线：加载 diffusers 流水线，然后仅并行化 transformer）：

1. 仅包装 transformer。在我们的分阶段加载中，VAE 和文本编码器已在循环前释放，因此没有其他需要分片的内容。条件阶段（prompt 编码 + latent 缓存构建）仅在 rank 0 上运行，并通过持久化条件缓存（`diffusion_train_extras.PersistentConditioningCache`）广播/序列化结果，该缓存同时充当跨 rank 交接：rank != 0 等待缓存文件，而非加载编码器。
2. 按块单元：遍历 transformer 的 `nn.ModuleList` 块列表，将每个重复块作为独立单元 `fully_shard`，然后以 `reshard_after_forward=False` 对根执行 `fully_shard`（根参数在反向中立即复用）。所有非最终块在前向之后重新分片；保留最后一块处于聚合状态，使反向预取热启动。
3. 显式预取链（`set_modules_to_forward_prefetch` 深度 1，`set_modules_to_backward_prefetch` 深度 2）作为可选标志；首次落地默认关闭，以保持状态空间小。
4. 混合精度策略：`param_dtype=bf16, reduce_dtype=fp32, output_dtype=bf16, cast_forward_inputs=True`。fp32 梯度归约是关键：LoRA 参数以 fp32 训练（我们的 `cast_training_params` 调用），因此其归约不能经 bf16 舍入。
5. CPU offload（`CPUOffloadPolicy`）保持暴露但默认关闭，与参考配置一致（其扩散示例均未启用）。

## FSDP2 上的 PEFT LoRA：顺序规则

可行的顺序（参考实现所编码的）：

1. 加载稠密 bf16 transformer。
2. 在 `fully_shard` 之前附加 LoRA（`add_adapter`），使 FSDP2 看到最终模块结构，`lora_A/lora_B` 参数成为具有正确梯度归约的 DTensor。
3. 不要在分片前以产生永不聚合单元的方式冻结基础权重；在 `fully_shard` 之后冻结基础参数（提前冻结可能破坏混合冻结与可训练参数的单元内 LoRA 梯度归约接线）。当前代码在 `add_adapter` 前冻结；FSDP2 路径必须重排：附加适配器、分片，然后对非 LoRA 参数 `requires_grad_(False)`。
4. 在分片单元内保持 LoRA dtype 与基础参数 dtype 一致（bf16 存储），使 reduce-scatter 每单元只见到一种 dtype；fp32 主副本位于优化器中（分片时从 `cast_training_params` 切换到优化器侧主权重方案，例如带融合 fp32 主权重的 torch AdamW）。
5. 保存：在 rank 0 上通过 `get_peft_model_state_dict` 对全张量物化（每参数 `DTensor.full_tensor()`）收集 LoRA 状态字典；LoRA 集合为兆字节级，普通 rank-0 收集即可（无需 DCP）。EMA 影子（`diffusion_train_extras.LoRAEMA`）仅跟踪 LoRA 参数，其规模小到可在每个 rank 上保持复制；仅在 rank 0 上从 `full_tensor()` 视图更新。

## FSDP2 上的 fp8

torchao `convert_to_float8_training` 在 `fully_shard` 之前应用时可与 FSDP2 组合（Float8Linear 是模块替换，而非存储权重上的张量子类；权重在内存中保持 bf16）。顺序：加载稠密、附加 LoRA、将冻结线性层转换为 Float8Linear（现有 `_fp8_module_filter` 排除 `lora_` 和非 16 整除形状），然后分片。参考中值得作为配置携带的两个额外开关，均默认关闭：

- `enable_fsdp_float8_all_gather`（仅 tensorwise）：all-gather fp8 转换后的权重而非 bf16，节省互连带宽。
- `precompute_float8_dynamic_scale_for_fsdp`：批处理每步的 scale 计算；仅在 fp8 all-gather 时有意义。

两者仅与 tensorwise 配方（我们所使用的）交互；若将来转向 rowwise，必须强制关闭。

## 按系列说明：Wan/Hunyuan 风格的自定义策略是否适用？

参考为两个视频 DiT 注册了自定义并行化策略：Wan（对其 ffn/time-embedder 的 TP 方案加逐块激活检查点）和 HunyuanVideo（逐块非重入检查点包装、flash-varlen 注意力掩码）。映射到我们的可训练系列：

- flux.1 / flux.2（dev、klein）：同构双/单流块列表；通用逐块包装即可覆盖。无需自定义策略。FLUX.2-dev（32B）是真正需要 FSDP2 才能在低于 80GB 的卡上训练稠密模型的系列。
- qwen-image：同构 MMDiT 块列表；通用包装。其无填充文本流与分片无关。
- z-image：异构单流块（约 11 种不同形状）。仍是一个 ModuleList，因此通用逐块包装适用；唯一交互是与区域编译（更多不同图），我们已通过提高重编译上限处理。
- krea-2：通用包装；其自定义条件模块（text_fusion、time_mod_proj）位于块列表之外，落入根单元，就其规模而言没问题。
- Wan 风格 TP 方案仅在我们把视频系列（Wan/Hunyuan 本身）纳入训练器时才相关；对于当前图像 DiT，序列长度（约 4k token）从未达到促使 Wan 采用逐块检查点 + TP 组合的约 30k token 激活压力。我们现有的非重入梯度检查点标志是等效杠杆，且已可与 FSDP2 组合。

## 启动与进程模型

Unsloth 训练器目前作为派生子进程运行。多 GPU 用 `torchrun --nproc-per-node=N` 包装同一入口点；事件/停止协议仍仅限 rank 0（rank != 0 吞掉事件，轮询同一停止标志文件）。确定性：噪声/时间步采样按 rank 设种子为 `cfg.seed + rank`，同时保持排列采样器使用共享种子并采用按 rank 跨步视图，使全局批次在相同有效批次大小下与单 GPU 运行完全一致地覆盖数据集。

## 故障遏制

- 若任一 rank 上 `fully_shard` 或 fp8 转换抛出异常，中止运行（不在启动中途静默回退到单 GPU：rank 会失步）。
- 在 `training_precision_preflight_error` 中预检：在任何驱逐之前拒绝 world_size > 1 且 base_precision 为（"nf4"、"int8"、"mxfp8"）的情况，int8 消息中给出 DTensor 套子类的理由。