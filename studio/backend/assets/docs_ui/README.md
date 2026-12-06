# Swagger UI 和 ReDoc，由本站点提供

FastAPI 内置的 `/docs` 和 `/redoc` 页面从 `cdn.jsdelivr.net` 加载资源包，并用内联脚本启动 Swagger。这些页面与前端同源，而 `localStorage` 按源隔离而非按路径隔离，因此任何在此执行的代码都能读取 `frontend/src/features/auth/session.ts` 存储的访问令牌和刷新令牌，并以该用户身份调用 API。`main.py` 在 FastAPI 自身的路径上重新注册了这两个页面，改用本目录中的文件，因此 `script-src` 保持为 `'self'`，文档无需网络即可使用。

| 文件 | 包 | 版本 | 许可证 |
| --- | --- | --- | --- |
| `swagger-ui-bundle.js`、`swagger-ui.css`、`favicon-32x32.png` | `swagger-ui-dist` | 5.30.2 | Apache-2.0（`LICENSE.swagger-ui`） |
| `redoc.standalone.js` | `redoc` | 2.5.1 | MIT（`LICENSE.redoc`） |

这些文件是已发布的版本，未经修改，因此不带 Unsloth 许可证头。`tests/test_docs_ui_assets.py` 依据 `docs_ui_manifest.json` 用 sha256 校验每个文件。

## 升级版本

1. 从 `https://cdn.jsdelivr.net/npm/<package>@<version>/...` 下载新版本的文件。
2. 更新 `docs_ui_manifest.json` 中的版本、源 URL 和每个 sha256。
3. 运行 `pytest tests/test_docs_ui_assets.py tests/test_middleware.py`，并在浏览器中打开 `/docs` 和 `/redoc`。Swagger 的内联初始化由 `main.py` 中的标记匹配；若上游更改了该页面的模板，路由会报错，而不是提供空白页面。