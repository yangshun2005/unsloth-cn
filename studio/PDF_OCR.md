# 扫描版 PDF 上传

Unsloth Studio 可在聊天、项目来源和数据配方中从扫描版 PDF 提取文本。
已有的可选中文本会保留。OCR 仅对纯图片页面运行，包括带有可选中页眉或页脚的扫描件。
存在可选中文本时，小尺寸 Logo 无需 OCR。可选中正文很少的大图片会被视为可能的扫描件，因此插图页面也可能需要 OCR。聊天有单独的图表标题设置。

聊天会优先使用已加载的本地视觉 GGUF 模型（若可用），然后对未转录的扫描页尝试本地 Tesseract OCR。数据配方使用本地 Tesseract OCR，无需加载聊天模型。
配方 PDF 提取在独立的工作进程中运行，因此 OCR 不会阻塞其他请求。

## 本地 OCR 配置

PyMuPDF 内置 OCR 集成。在运行 Unsloth Studio 后端的机器上安装 Tesseract 语言数据，并在启动 Unsloth Studio 前将 TESSDATA_PREFIX 设为包含 .traineddata 文件的文件夹。不会自动下载任何数据。

例如，安装操作系统的 Tesseract 包和英语语言数据，然后将 TESSDATA_PREFIX 指向其 tessdata 目录。也可从 [Tesseract 官方仓库](https://github.com/tesseract-ocr/tessdata_fast)获取语言文件。
平台相关细节见 [PyMuPDF 的 OCR 配置](https://pymupdf.readthedocs.io/en/latest/installation.html#enabling-integrated-ocr-support)。

将 RAG_OCR_LANGUAGE 设为已安装的语言代码，默认为 eng。
例如，eng+deu 需要同时安装 eng.traineddata 和 deu.traineddata。

## 限制与上传失败

RAG_OCR_SCANNED=0 默认禁用扫描页 OCR。聊天的 **OCR scanned pages** 设置会覆盖此项，作用于聊天/项目上传。数据配方遵循后端默认值。

RAG_OCR_MAX_PAGES 默认每个 PDF 最多 20 个扫描页。预计扫描件更长时，请在启动 Unsloth Studio 前调高该值。本地 OCR 使用 RAG_OCR_DPI（默认 150）。

若扫描页仍无法识别，上传会失败并报告对应页码，而不会静默接受不完整的文档。请配置 OCR 语言数据、启用 OCR、必要时提高页数上限，或上传可搜索的 PDF，然后重新附加文件。空文档同样会失败，而不会以零个可搜索分块的状态显示为已索引。

OCR 并非万无一失，尤其是手写内容、低分辨率扫描件和复杂表格。请对照原始文档检查提取结果。