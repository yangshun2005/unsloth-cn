# studiobench 符号桥接

由 `analysis/bridge_build.py` 生成、供 `analysis/symbols.py` 使用的持久化 `react-dom@<version>-<bundle-sha>.json` 产物。

## 这些文件为何存在

React 在 Vite 看到它们之前，就已经把 `cjs/react-dom-client.production.js` 和 `cjs/react-dom-profiling.profiling.js` **压缩好了**。因此 source map 和 `keepNames` 只能恢复我们自己的组件名，在 react-dom 内部什么也恢复不了。原始标识符确实就是 `Zk`。没有任何构建标志能改变这一点；这不是配置错误。

桥接的构建方式：在 `Profiler.startPreciseCoverage` 下，用同一套 fixture 在两三个小档位上分别对**开发**构建和发布形态的 **profiling** 构建运行，然后按精确的调用次数向量匹配函数。调用次数在构建模式间是语义不变量，所以开发构建中向量为 `(157, 1277, 879)` 的函数，与生产构建中同向量的函数是同一个函数。

**开发构建严格只作字典使用，绝不用于测量。** `assert_no_measurements` 拒绝这些文件中出现的任何浮点数，且 Schema 根本没有时长字段，所以开发构建的毫秒值无处安放，哪怕意外也不可能。

## 文件内容

| 字段 | 含义 |
|---|---|
| `status` | `ok`，或 `failed` 并附 `failure_reason` |
| `react_version`、`bundle_sha` | 桥接仅对构建时对应的确切字节有效；重新构建会重命名一切 |
| `rungs` | 两个构建共同运行的档位阶梯，按顺序 |
| `mapping` | `<bundle 基名>:<startOffset>:<endOffset>` 到真实函数名 |
| `evidence` | 产生每次匹配的计数向量，供审计 |
| `ambiguous_prod` / `ambiguous_dev` | 在各自构建中被多个函数共享的向量。**绝不猜测**，只报告 |
| `anchors_checked`、`anchor_failures` | 我们自己的组件，在两侧独立命名，必须映射到自身 |

## 此设计针对的失败模式

只要有任一锚点失败，**整个桥接都会被丢弃**，而不只是坏锚点，运行会降级为未命名帧并标记 `symbol_bridge: failed`。一个会错标可校验函数的桥接，也会错标无法校验的函数；而未命名帧的问题远比一个自信的错误名字小得多。

## 实测覆盖率

在真实的 React 19.2.4 应用和真实的 Vite 8 profiling 构建上，一个桥接从 26 个唯一向量候选中解析出 19 个函数，另有 25 个生产向量和 29 个开发向量被声明为歧义并搁置。解析出的名字包括 `createWorkInProgress`、`bailoutOnAlreadyFinishedWork`、`completeUnitOfWork`、`updateSlot` 和 `useFiber`，正是 M1 假设所关注的 fiber 记账函数。

大致预期如此：react-dom 中只有少数能解析，且严重偏向运行频繁的函数，而这些也正是值得命名的函数。只运行一两次的函数与所有函数共享向量，会被正确拒绝。