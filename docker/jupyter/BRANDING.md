# Unsloth Docker Studio 品牌标识

Unsloth Docker Studio 和 JupyterLab 镜像在多个文件中带有 Unsloth 署名。保留这些署名是许可证条件，不只是构建检查。参见 [../NOTICE](../NOTICE) 和 [/studio/LICENSE.AGPL-3.0](../../studio/LICENSE.AGPL-3.0)。

## 必须保留的内容

- `Built by the Unsloth team`（登录页和 labextension）。
- `Copyright 2026-Present the Unsloth team`。
- `Licensed under Apache 2.0 and the GNU AGPLv3`。
- 顶栏和启动画面中的 Unsloth 徽标及 `Unsloth Dark` 主题。
- 帮助 > 关于对话框，包含 Source、Website、License、AGPLv3 和 Apache 链接。

规范字符串位于 `unsloth_branding.py` 及其 TypeScript 镜像 `unsloth_labext/src/branding.ts`。两者的 `PHRASE` 字面量必须逐字节一致，因为守卫会 grep 构建后的 labextension 包来查找它。

## 存放位置

| 文件 | 承载内容 |
| --- | --- |
| `login.html` | JupyterLab 登录页和署名行。 |
| `unsloth_labext/src/branding.ts` | 规范署名字符串（TS 镜像）。 |
| `unsloth_labext/src/about.ts` | 帮助 > 关于对话框及许可证链接。 |
| `unsloth_labext/src/splash.ts` | 加载启动画面说明文字。 |
| `unsloth_labext/src/logo.ts` | 内嵌的 Unsloth 徽标 data URI。 |
| `unsloth_branding.py` | 规范字符串和完整性守卫。 |

## 如何强制执行

`unsloth_branding.py` 在三处验证署名存在且未被篡改（参见 [../Dockerfile.studio](../Dockerfile.studio) 和 [../studio_launch.sh](../studio_launch.sh)）：

1. **构建时：** 若任何署名资产缺失或被篡改，`python -m unsloth_branding --verify` 会使镜像构建失败。
2. **整个镜像：** `studio_launch.sh` 在启动 supervisord 前重新运行同一检查；失败则拒绝启动容器。
3. **JupyterLab：** 该模块同时是一个 `jupyter_server` 扩展，在加载时重新检查；若容器启动后署名被剥离，则拒绝提供 JupyterLab 服务。

守卫是绊线，不是锁。任何 Fork 源码的人都能控制构建并编辑这些文件。它的存在是为了让意外删除大声失败，让故意删除无可辩驳。署名作为适当法律声明受 AGPLv3 保护（参见 [../NOTICE](../NOTICE)），在传播或通过网络提供镜像前移除它属于许可证违规。