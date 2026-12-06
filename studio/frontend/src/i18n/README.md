# i18n 贡献指南

- `locales/en.ts` 是完整的基准消息文件。
- 非英语语言文件可以是部分的。缺失的键必须在运行时回退到英语。
- 新语言使用 BCP 47 语言标签，例如 `zh-CN`、`pt-BR`、`ja-JP` 和 `ko-KR`。
- 新增语言需要：`locales/<code>.ts` 文件（导出名以去掉连字符的代码命名）、`messages.ts` 中的 `LOCALES` 条目和加载器、`check-parity.ts` 中的覆盖条目、`features/profile/utils/stats-format.ts` 中的复数模板，对于从右到左的文字，还需要 `features/chat/artifacts/html-frame.tsx` 中的 `RTL_LOCALES`。区域变体（繁体中文、拉美西班牙语）在 `locale-store.ts` 中路由。
- 不要修改回退逻辑来掩盖缺失的翻译。
- 不要添加自动 DOM 翻译、MutationObserver 文本替换或基于运行时猜测的翻译。
- 精确保留插值变量，例如 `{count}`、`{model}` 和 `{provider}`。
- 产品和技术名称保持不变，除非已有既定的本地化名称，例如 `Unsloth`、`LoRA`、`GGUF` 和 `Hugging Face`。
- 翻译改动保持小而可审查。运行时变更、UI 迁移和语言文本优先使用单独的提交。
- 添加面向用户的 Unsloth UI 文本时，先添加英语消息键，仅在翻译明确时添加非英语覆盖。
- 提交前运行 `npm run i18n:check`，确保非英语覆盖中没有结构不匹配或占位符差异。
- CI 运行 `npm run i18n:check:strict`，缺失键也会导致失败。运行时回退仍是安全网，但仅存在于 `en.ts` 中的键会在已翻译的 UI 中渲染为英语，因此每次变更都要将每个新键添加到所有覆盖中。