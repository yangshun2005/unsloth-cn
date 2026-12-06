# 受管 Node 更新

Studio 在 `node_prebuilt_pins.json` 中固定使用某个受支持 Node LTS 大版本的一个确切发布版本。安装程序会用已提交的六个 SHA-256 摘要校验下载的归档包。默认不查询 Node 的发布索引。

每月审查一次固定版本。及时采用安全发布；当确认的兼容性或可靠性修复需要时，提前更新。常规补丁和小版本可以合并到每月更新中。在完成兼容性测试后、当前大版本到达生命周期终点前，迁移到新的 LTS 大版本。把某个 LTS 版本冻结到下一个大版本，会错过该版本线内的安全修复。

这是维护者的发布策略，不是用户机器上的定时器。新的固定版本通过 Studio 安装或更新到达受管安装。未变更且已校验的安装不会下载任何内容。即使受管 Node 已在 PATH 中，安装程序也会检查新的固定版本；如果包更新只改变了固定版本，则再运行一次。如果替换失败，会保留可用的旧安装并给出警告；仅 Studio 更新成功并不能证明 Node 已被替换。

兼容的外部 Node/npm 仍由用户管理，并以只读方式使用。`UNSLOTH_SKIP_NODE_INSTALL=1` 会禁用自动 Node 安装和更新。Docker 的 `unsloth-studio-update` 辅助脚本也会在更新后的 Studio 通过检查后，将镜像的受管 Node（`$STUDIO_HOME/node`）迁移到新包的固定版本；固定版本未变则不下载任何内容，下载失败则保留当前 Node，且不会导致更新失败。

## 更新固定版本

Dependabot 无法更新此文件：它不是包清单，而且摘要必须对照 Node 的签名校验和进行检查。因此 `.github/workflows/node-pins-update.yml` 每天运行 `scripts/update_node_pins.py`。当固定的 LTS 版本线有更新的发布（包括安全发布）时，它会用 Node 发布密钥校验 `SHASUMS256.txt`，下载全部六个归档包并计算哈希，然后在 `ci/node-pins` 上打开或刷新一个 PR。它绝不会迁移到新的 LTS 大版本；那仍由下面的手动审查处理。在本地运行 `python scripts/update_node_pins.py --check`（存在更新发布时退出码为 1）或 `--write`。

手动更新或新增大版本时：

1. 查看 [Node 发布计划](https://github.com/nodejs/Release#release-schedule) 和所选发布的说明，包括安全修复。
2. 从 `https://nodejs.org/dist/v<version>/` 获取其 `SHASUMS256.txt` 和签名。用 [Node 发布密钥](https://github.com/nodejs/release-keys) 校验签名。
3. 同时更新 `default_version` 和全部十个归档包摘要：Linux 和 macOS 的 x64/ARM64 `.tar.xz` 与 `.tar.gz` 文件（`.tar.gz` 供没有 `lzma` 的 Python 使用）以及 Windows 的 x64/ARM64 `.zip` 文件。提交固定版本前，下载归档包并校验其摘要。
4. 运行 Node 安装程序/运行时测试、两个平台的 Node 选择测试以及安装程序重跑测试。检查从上一个固定版本升级、第二次运行不下载，以及前端/OXC 与新运行时的兼容性。

## Windows 信誉警告

保持 Node 打补丁可解决已知的 Node 漏洞。它并不保证 Windows 接受每个可执行文件。[Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/) 会检查信誉和签名。在将其归因于 Node 之前，先诊断实际被标记的文件和警告。不要作为 Node 更新的一部分禁用 Windows 保护或移除下载安全元数据。