# data-designer-github-repo-seed

一个用于 **Unsloth Studio** 的 Data Designer 种子读取插件，从一个或多个 GitHub 仓库抓取真实数据（Issue、Pull Request、提交），作为种子数据集交给配方流水线。

作为 Unsloth 默认种子源随附，任何拥有 GitHub token 的用户都能直接从活跃仓库构建训练数据集。

## 功能

给定一组 `owner/name` 仓库、一个 GitHub token 和每种资源的 `limit`，插件通过 GitHub GraphQL API 获取 Issue、Pull Request 和/或提交，包含标签、状态、作者以及每项的前 N 条评论，并生成单个 JSONL，列结构统一，使配方其余部分（LLM 文本 / LLM 结构化 / 处理器）能像对待其他种子表一样处理它。

| 列            | 说明                                           |
|---------------|------------------------------------------------|
| `item_type`   | `issue` / `pull` / `commit`                    |
| `repo`        | `owner/name`                                   |
| `number`      | Issue/PR 编号，或提交 SHA                      |
| `title`       | 标题（或提交信息首行）                         |
| `body`        | Issue/PR 正文（或完整提交信息）                |
| `state`       | `OPEN` / `CLOSED` / `MERGED`（提交为空）       |
| `author`      | 作者的 GitHub 登录名                           |
| `created_at`  | ISO8601                                        |
| `closed_at`   | ISO8601（提交为空）                            |
| `url`         | 永久链接                                       |
| `labels`      | 标签名列表                                     |
| `comments`    | 前 N 条评论拼接                                |

## 在配方中使用

```json
{
  "seed_config": {
    "source": {
      "seed_type": "github_repo",
      "repos": ["unslothai/unsloth", "unslothai/unsloth-zoo"],
      "token": "",
      "item_types": ["issues", "pulls"],
      "limit": 100,
      "include_comments": true,
      "max_comments_per_item": 30
    },
    "sampling_strategy": "shuffle",
    "selection_strategy": null
  }
}
```

`token` 留空时回退到服务器的 `GH_TOKEN` / `GITHUB_TOKEN` 环境变量，适用于配方已发布、不应携带密钥的场景。

## 认证

公开仓库只需具有 `public_repo` 范围的 GitHub 个人访问令牌；私有仓库需要 `repo` 范围。GraphQL 请求会感知速率限制：客户端检查 `x-ratelimit-*` 响应头，当配额低于安全阈值时休眠至重置。

## 安装

作为默认 Unsloth 插件随附。开发时：

```bash
pip install -e .
```

通过 `data_designer.plugins` 入口点自动注册。