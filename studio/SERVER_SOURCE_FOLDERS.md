# 服务器源文件夹

对于远程 Studio 或 Docker 安装，服务器运维人员可以向所有者浏览器会话开放一组指定的文档文件夹。启动 Studio 前，将 `UNSLOTH_RAG_SOURCE_FOLDERS` 设为绝对路径的 JSON 数组：

```sh
export UNSLOTH_RAG_SOURCE_FOLDERS='["/srv/documents/manuals", "/srv/documents/research"]'
```

Docker 环境下，挂载这些文件夹并使用它们在**容器内**的路径：

```yaml
environment:
  UNSLOTH_RAG_SOURCE_FOLDERS: '["/documents/manuals"]'
volumes:
  - ./manuals:/documents/manuals:ro
```

在浏览器中打开项目的 Sources 面板或某个知识库，选择 **Add folder**，再选一个已配置的文件夹。其文档沿用现有的链接文件夹索引与同步行为，无需浏览器上传。桌面应用仍使用其原生文件夹选择器。

该设置默认禁用。只有已认证的所有者 UI 会话才能列出或链接这些文件夹；API 密钥、无密钥调用方和托管账户均不可。请求只选择不透明的文件夹 ID，绝不使用任意服务器路径。常规源文件夹限制仍然适用，包括拒绝系统、凭据、主目录、文件系统根目录、符号链接和托管上传文件夹。缺失或无效的文件夹会从选择器中省略，并在链接时再次检查。

从设置中移除某个路径后，重启后无法再建立新链接。这不会撤销已有链接；要在 Studio 中取消链接该文件夹才能停止其同步。