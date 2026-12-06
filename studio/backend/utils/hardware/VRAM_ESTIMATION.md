# 训练显存估算

```
总显存 = 权重 + LoRA 适配器 + 优化器 + 梯度 + 激活值 + CUDA 开销
```

| 符号 | 含义 |
|--------|---------|
| `H` | `hidden_size` |
| `L` | `num_hidden_layers` |
| `V` | `vocab_size` |
| `K` | `(H / num_attention_heads) * num_key_value_heads` |
| `M` | `intermediate_size`（或 `moe_intermediate_size`） |
| `E` | `num_experts`（稠密模型为 1） |
| `r` | LoRA rank |
| `B` | `per_device_train_batch_size` |
| `S` | `max_seq_length` |

---

## 1. 模型权重

```
QKVO = (H + K + K + H) * H
MLP  = H * M * 3 * E  +  (E * H if E > 1 else 0)

Quantizable     = (QKVO + MLP) * L
Non-quantizable = 2*H*L + V*H + (V*H if not tie_embeddings else 0)
```

| 模式 | 字节数 |
|------|-------|
| QLoRA 4-bit | `Quantizable * 2 / 3.2 + Non-quantizable * 2` |
| LoRA / 全量 fp16 | `(Quantizable + Non-quantizable) * 2` |

3.2 系数（`16/5`）用于计入 BNB NF4 分块缩放。若仓库的量化配置启用了 `bnb_4bit_use_double_quant`，则量化部分的权重使用更紧但仍保守的 3.6 系数。
当 4-bit 配置的 `llm_int8_skip_modules` 条目指向语言模型层或子模块时，这些可量化权重按 fp16 而非 NF4 计费。通用嵌入和多模态跳过名称已由不可量化项覆盖，或已从文本训练权重中排除。

## 2. LoRA 适配器

| 模块 | A | B |
|--------|---|---|
| q_proj | `H×r` | `r×H` |
| k_proj | `H×r` | `r×K` |
| v_proj | `H×r` | `r×K` |
| o_proj | `H×r` | `r×H` |
| gate_proj | `H×r` | `r×M` |
| up_proj | `H×r` | `r×M` |
| down_proj | `M×r` | `r×H` |

MoE 的 MLP 模块乘以 `E`。

```
LoRA_bytes = sum(A + B per selected module) * L * 2
```

`all-linear` 视为上表中所有已知文本线性模块。
估算器刻意不从配置形状推断多模态或视觉塔 LoRA 模块；这些模块在 VLM 各系列间差异过大，无法用通用配置公式覆盖。

部分解码器配置暴露层形状字段，如 `layer_types`、`head_dim`、`global_head_dim`、`num_global_key_value_heads`、`attention_k_eq_v`、`num_kv_shared_layers`、`use_double_wide_mlp`、`vocab_size_per_layer_input` 和 `hidden_size_per_layer_input`。这些字段存在时，估算器按逐层形状推导文本权重和 LoRA 计数，而非假设每层都有相同的七个投影模块。

## 3. 优化器状态（已校准）

| 优化器 | 字节/参数 | 说明 |
|-----------|------------|-------|
| `adamw_8bit` | 4 | BNB 在 step 时上转为 fp32 |
| `adamw_torch` | 6 | 融合，无主副本 |
| `paged_adamw_32bit` | 8 | 完整 fp32 状态 |
| `adamw_torch_8bit`、`lion_8bit` | 4 | 未校准；沿用 `adamw_8bit` 数值 |
| `adamw_4bit_unsloth` | 2.1 | 每元素 1.0625 B 的 4-bit 状态，按 `adamw_8bit` 方式缩放（2.03 B 对应 4） |
| `ademamix_8bit` | 5 | 未校准；在 `adamw_8bit` 基础上增加第三个 8-bit 状态 |
| `sgd` | 4 | |

可训练参数 = 全部参数（全量微调）或仅 LoRA 参数。

## 4. 梯度

```
Gradient_bytes = trainable_params * 2    (fp16, accumulated in-place)
```

## 5. 激活值

逐层（来自 `unsloth_zoo/vllm_utils.py`）：
```
Per_layer = (S*B*(H+K+K) + S*B*2 + S*B*(M+M)) * 2 * 1.25
```

当解析出的注意力实现不属于 `flash_attention_2`、`sdpa` 或 `flex_attention` 时（PyTorch SDPA 会分派到 flash 或内存高效内核，FlexAttention 也是内存高效内核，均为 O(n) 内存），激活内存还需计入二次方注意力分数/工作区估算：

```
Non_flash_attention = B * num_attention_heads * S^2 * 2 * 12.0 * effective_layers
Activations = max(Per_layer_with_gc, Non_flash_attention)
```

Unsloth 通过其 `resolve_attention_implementation` 辅助函数解析注意力实现并直接使用结果。估算器不重复模型系列的注意力策略。

| GC 模式 | 全量微调 | LoRA/QLoRA |
|---------|---------|------------|
| none | `L` 层 | `L` 层 |
| true (HF) | 2.0 | 1.0 |
| unsloth | 1.5 | 1.0 |

## 6. 下限

激活值直接使用计算出的公式：

```
activation_bytes = computed_activation_bytes
```

全量微调将梯度下限保持在**模型权重内存的 15%**，以计入 autograd 开销、NCCL 缓冲区、混合精度缩放和 PyTorch 内存碎片：

```
gradient_bytes = max(computed_gradient_bytes, weights * 0.15)
```

对于 LoRA/QLoRA，基础模型被冻结，因此由权重推导的梯度下限受可训练状态和实时激活规模限制：

```
raw_gradient_bytes = trainable_params * 2
gradient_floor = min(weights * 0.15, max(computed_activation_bytes, optimizer_bytes))
gradient_bytes = max(raw_gradient_bytes, gradient_floor)
```

这避免了在实测运行时占用由 LoRA 优化器状态和实时激活主导时，冻结的量化模型大小主导梯度/状态开销。

## 7. CUDA 开销

**1.4 GB** 固定 — CUDA 驱动 + PyTorch 运行时，在 RTX 5070 Ti 上校准。

## 8. 多 GPU 开销

跨多 GPU 分片时，每块额外 GPU（第一块之外）仅将其空闲显存的 **85%** 贡献给可用池。15% 折扣用于计入 NCCL all-reduce 缓冲区、PCIe/NVLink 传输开销、同步屏障以及非均匀分片大小导致的内存碎片。已在 2-8 GPU 的 NVLink 和 PCIe 拓扑上经实测校准。

```
usable_gb = free[gpu_0] + sum(free[gpu_i] * 0.85 for i in 1..N)
```

---

## 参数流转

```
Frontend -> routes/{training,inference}.py
         -> prepare_gpu_selection(gpu_ids, model_name, ...)
            |
            +-- gpu_ids 显式指定（如 [5,6,7]）
            |     -> resolve_requested_gpu_ids: 针对父进程可见集合进行校验
            |     -> 返回所有请求的 GPU（模型分片到全部 GPU）
            |
            +-- gpu_ids 为 None 或 []
                  -> auto_select_gpu_ids: 估算显存，选取所需的最少 GPU
                  -> estimate_required_model_memory_gb -> estimate_training_vram
                  -> 贪心选择：按空闲显存对 GPU 排序，逐个添加直到模型可容纳

         -> get_device_map(resolved_gpu_ids)
            -> 多于 1 块 GPU 时为 "balanced"，否则为 "sequential"

         -> worker 子进程: apply_gpu_ids(resolved_gpu_ids)
            -> 在 torch/CUDA 初始化前设置 CUDA_VISIBLE_DEVICES
```

线程参数：`batch_size`、`max_seq_length`、`lora_r`、`target_modules`、`gradient_checkpointing`、`optim`。

来源：`studio/backend/utils/hardware/vram_estimation.py`