# 内联图片模拟

该 fixture 使用桌面内容安全策略挂载生产环境的 Markdown 渲染器。回环服务器提供生成的栅格文件，校验 bearer 认证，并记录请求的沙箱范围。它不启动推理后端。

测试前需考虑路径规范化、编码分隔符、过期的会话或项目范围、流式部分链接、失败请求、延迟响应以及浏览器图片解码。前端流水线测试覆盖 2,100 种路径与标记组合。浏览器 fixture 覆盖 59 个用例。自动化运行器还会下载一张沙箱图片、一个内嵌 PNG 和一个编码文件名，校验文件名、尺寸，并确认保存时不会再次获取沙箱文件。

在 macOS 或 Linux 上，从仓库根目录执行：

```sh
uv venv temp/inline-image-validation/venv
uv pip install --python temp/inline-image-validation/venv/bin/python playwright==1.62.0 pillow==12.3.0
export PLAYWRIGHT_BROWSERS_PATH="$PWD/temp/inline-image-validation/browsers"
temp/inline-image-validation/venv/bin/python -m playwright install chromium firefox webkit
temp/inline-image-validation/venv/bin/python tests/studio/playwright_inline_images.py
```

在 Windows 上，使用 `venv/Scripts/python.exe`，并在 PowerShell 中设置 `PLAYWRIGHT_BROWSERS_PATH`。先在 `studio/frontend` 中执行 `npm ci` 安装前端依赖。

使用 `--browsers chrome msedge` 测试已安装的 Chrome 和 Edge。`--manual` 会打印一个 URL，用于测试已安装的浏览器，包括 Safari。WebKit 自动化是引擎覆盖，不是 Safari 应用测试。每种格式都有独立的浏览器解码控制。如果实验性的 Windows WebKit 构建无法解码 AVIF，测试要求使用图片回退并记录 `unsupportedFormats`；必需的栅格编解码器仍须能解码。

要复现原始故障，传入 `--baseline FULL_COMMIT_SHA --output temp/inline-image-validation/before`。基线必须缺少相对图片修复。该控制用例预期裸文件名失败，而显式沙箱 URL 能加载。报告、下载内容和失败截图都保存在所选输出目录下。