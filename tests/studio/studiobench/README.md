# studiobench

Unsloth Studio 的性能基准测试、性能分析器和 A/B 模拟器，运行**真实路径**。

## 自行运行

```
pip install playwright psutil
playwright install webkit          # Windows 上用 chromium；见下文"用哪个引擎"

python -m tests.studio.studiobench --doctor
```

`--doctor` 永远是第一条命令。它在什么都没装的机器上也能跑，因为所有重量级导入都是惰性的；它会指出缺什么，以及每缺一样会付出什么代价。它**不**检查能否登录到你指定的 Unsloth，所以别把 `--doctor: PASS` 当成"能开跑"——先读下一节。

### 你需要一个 Unsloth，还需要它的密码

除 `--doctor` 外，下面每条命令都会驱动一个真实的 Unsloth，而 Unsloth 需要认证。有两种方式提供认证。

**挂接到你已经在运行的 Unsloth。** 这是省事的路子，但需要凭据，凭据**不是可选的**，默认值为空：

```
python -m tests.studio.studiobench --tier fast \
    --attach http://127.0.0.1:5401 \
    --password "$(cat ~/.unsloth/studio/auth/.bootstrap_password)"
```

`--username` 默认 `unsloth`，`--password` 默认空。密码不对时，浏览器已经启动之后，运行会以 `HTTP 401 from .../api/auth/login` 中止。如果你用非默认的 `UNSLOTH_STUDIO_HOME` 启动 Unsloth，密码文件在 `$UNSLOTH_STUDIO_HOME/auth/.bootstrap_password`。

注意 studiobench 首次登录时会**轮换**密码为它自己的 bench 值，所以对同一个 Unsloth 第二次运行不需要再传 `--password`。

**或者让 studiobench 自己安装并启动 Unsloth**，用 `--branch REF`。不需要密码，因为实例归它所有；但首次运行会克隆本仓库并执行 `install.sh`，这是数 GB 的下载，预算最多 45 分钟。下表中的墙钟数字只是测量本身，不含这次安装。

然后选一条路径。有两条重要的：

| 路径 | 层级 | 阶梯 | 影片 | 墙钟 | 用途 |
|---|---|---|---|---|---|
| **fast** | `--tier fast` | 仅 100K | 57.3 s | 约 5 分钟，A/B 波次约 9 分钟 | 迭代。你在试一个修复，想要方向。 |
| **slow** | `--tier standard` | 1K、10K、100K | 243 s | 约 20 分钟 | 确认。你相信一个数字，想让它站得住。 |

`--tier quick`（1K 和 10K）是接线检查，`--tier full` 增加 500K 和 1M 阶梯用于探顶。两者都不是你日常工作的循环。

```
# 对已在运行的 Unsloth 迭代（见上面的密码说明）
python -m tests.studio.studiobench --tier fast \
    --attach http://127.0.0.1:5401 \
    --password "$(cat ~/.unsloth/studio/auth/.bootstrap_password)" \
    --out outputs/iterate

# 确认，让 studiobench 从某个 ref 安装并启动自己的 Unsloth
python -m tests.studio.studiobench --tier standard --branch main --reps 4 --out outputs/confirm

# 把载荷读回为评分报告；同时在旁边写出 <out>/summary.md
python -m tests.studio.studiobench --report outputs/confirm/payload.jsonl --tier standard
```

显式传 `--out`。不传的话，运行会在你当前工作目录里造一个 `studiobench-<tier>-<timestamp>/` 目录——对站在克隆目录里的人，这意味着仓库根目录下多出一个未跟踪目录。

**一个 `--out` 只装一次运行。** 新运行指向已有 `payload.jsonl` 的目录时，会把旧的挪到 `payload-<timestamp>.jsonl` 再开始自己的，并说明这一点。不删任何东西，也不混任何东西：一个 cell id 由阶梯、臂和重复次数组成，所以两次运行共用一个文件，就是同一阶梯下两部影片下的两个构建，无法区分。`--resume` 是唯一会追加的复用方式，且它拒绝在不同层级、节奏、浏览器引擎、仪器级别、语料或 ref 下记录的载荷，而不是跳过那些测了别的东西的 cell。

**fast 层级是筛选，不是结果。** 一个阶梯、更宽的检测下限、只看方向。它存在的意义是让试修复的人不用等 20 分钟才知道自己错了。在 `--tier standard` 同意之前，什么都别进 Pull Request。

### 为什么是 100K，为什么 fast 层级只有这一档

10K 阶梯在六个 Pull Request 上跑过，无法把其中任何一个与空对照区分开：在那个规模下，UI 工作淹没在场景自身的脚本化时序之下，`copy_markdown` 在全部十四个臂上都读到 204 ms。100K 是承载真实负载的最小阶梯，卡顿指数 29 对 0.6，最差帧 1,855 ms 对 214。它是唯一值得放进迭代循环的阶梯。

### 证明一个改动确实起了作用

单个构建的单个数字不是证据。引用结果前先读 [CONTRIBUTING-perf.md](CONTRIBUTING-perf.md)。简版：在 A/B 旁边跑一个空对照，从它推导每个指标的检测下限，并通过全部三道判定门。在对 40 个前端 Pull Request 的审计中，30 个的效果与空对照无法区分，其中几个在下限应用之前看起来像是明确的胜利。

## 为什么有这个

一整天的测量没能说出长生成为什么慢，原因出在夹具而非分析：**旧测试框架没有运行慢的那部分代码。** 它测的是一个无后端的冒烟页面，由本地 `ChatModelAdapter` 驱动，所以两个完整机制从未执行。

1. **累积式 `<think>` 重解析。** 真实推理以 `delta.reasoning_content` 到达，被包进 `<think>...</think>`，追加到单个累积缓冲区，然后 `parseAssistantContent(cumulativeText)` **在每个 delta 上重解析整个不断增长的缓冲区**。每块 O(n)，每条回复 O(n^2)。这行代码一行都没跑。
2. **自动滚动观察器。** `use-intent-aware-autoscroll.tsx` 在整个视口上安装 `MutationObserver`，配置 `subtree: true, characterData: true`。其回调同步读取 `scrollHeight`，在滚动容器上写入一个继承的 CSS 自定义属性（使所有后代的样式失效），并调用 `scrollTo`——每个流式字符都做一次，成本与整个线程成正比。`LayoutDuration` 读起来像一条平底，正是这段从未运行时会看到的样子。

所以 Layer 1 运行的是发布版应用，走它自己的后端，跑真实 SSE 字节。

## 真实路径如何编排

```
studiobench pacer  --SSE-->  Unsloth 后端中继  --SSE-->  SPA 自己的 TextDecoder、
(ThreadingHTTPServer)         (外部 provider,            SSE 解析器、delta 累积、
                               provider_type "custom")   parseAssistantContent、Streamdown、
                                                         自动滚动观察器
```

主传输上**没有 `page.route`**，也没有本地适配器。`--transport direct` 模式纯粹作为节奏保真度的消融保留。

### pacer

`pacer.py` 是一个标准库 `ThreadingHTTPServer`，说 OpenAI 兼容的 `text/event-stream`。

- **多线程**，非单线程：单线程服务器此前曾因 `goto` 超时丢掉一个矩阵的 11 个 cell，因为流进行中浏览器会打开 SPA 自己的请求，一个阻塞的处理器会拖住全部。
- **应用解析的确切块形状。** `delta.reasoning_content` 旁边带 `content: ""`，这正是后端自己的 `_gguf_chat_delta_line` 发出的。终止块带 `finish_reason: "stop"` **并且**后面跟 `data: [DONE]`：`streamChatCompletions` 在 EOF 时若两者都没见到会抛 `StreamInterruptedError`，所以两者都省略的测试框架测的是错误路径。之后跟一个 usage 块，因为应用总是发送 `stream_options: {include_usage: true}`。
- **分块传输编码。** 已验证：一个既无 `Content-Length` 也无 `Transfer-Encoding` 的 HTTP/1.1 响应是长度未知的 keep-alive 体，读取方在已收到每个字节后仍会永久阻塞。
- **赤字调度节奏。** 每个 tick 计算 `floor((now - t0) / gap)`，把欠账一次性突发发出，而不是每块睡一个间隔。这样流时长只取决于墙钟，任何机器上某层级的时间预算都诚实；卡住的渲染器恢复时会收到一次突发，这正是真实后端的行为。默认节奏取自捕获回复自身：**每 73 ms 24 个字符**。

`python -m tests.studio.studiobench.pacer` 不用浏览器即可在线路上检查这一切。

### 语料

`fixture/corpus/frozen/` **随包发布**。文本由种子生成一次并冻结，每个单元带 sha256；漂移的生成器会被拒绝，而不是悄悄测量。每个围栏都唯一，因为 Shiki 以源字符串为键缓存高亮输出，重复的围栏是免费的——测试框架就是这样测一个 30 万字符的线程却找不到任何高亮成本的。递增循环是 reasoning@10K、code@8K、reasoning@20K、code@16K，依此类推。

**语料 v2 加入了数学**，约占字符的 6%，在发布单元中共 60 个显示块和 370 个行内 span。两族定界符都在：`$...$` 和 `$$...$$`，remark-math 直接消费；以及 `\(...\)` 和 `\[...\]`，只有 `preprocessLaTeX` 先重写才能到达渲染器。v1 在 519,859 个字符里没有一个美元符号，这就是为什么一个孤立时真实存在的 `preprocessLaTeX` 成本在浏览器里测出来是精确的 NULL。数学占用散文槽位而非额外添加，所以围栏占比不变，0.4754 到 0.4779，上面的 span 密度校准仍描述这部影片。前奏既无数学也无围栏，因为它是影片中唯一不构建任何东西的一段。

v1 数字和 v2 数字是两部不同影片的测量。语料哈希覆盖每个生成字节和每个生成器参数，`sweep/floor_table.py` 拒绝合并基于不同语料构建的载荷，也拒绝用一部影片的下限给另一部评分，而不是把语料变化读成性能变化。

阶梯是 **1K / 10K / 100K / 500K / 1M tokens**，每 token 字符比按阶梯**实测**（tiktoken，否则 Unsloth 自己的计数器，否则带标签的估计），而非假定为 4.0。

批量线程质量通过 `PUT /api/chat/threads/{id}/messages` **种子化**；只有最后一条回复流式传输，因为一百万个 token 按现场节奏要三个半小时。种子化和流式不是同一条路径，所以等价性**在 10K 阶梯检查**，失败时更高阶梯标记 `fidelity: seeded_only`。

阶梯变化的是**种子化线程**，流式回复按设计在所有阶梯上固定为 `STREAM_TAIL_CHARS = 6_000`，以便尾部跨阶梯可比。设计实验前值得知道的一个后果：成本随**回复长度**而非线程规模缩放的机制，被这个阶梯固定住，会读成一条平底。测这类机制需要你自己构建一个轴。

### 场景

一部**固定时长的影片**，不是任务列表。每个动作在墙钟上有固定的 `(t_start_ms, budget_ms)`。太慢到不了槽位的机器记录 `slot_missed: true`，影片继续。顺序脚本会让慢机器走一条不同长度的会话的不同路径，什么都不可比。

十五个动作，每个带 `expect` 断言证明它发生了：

| 动作 | 证明方式 |
|---|---|
| 按键 | 组合器的受控值增加了所键入的字符 |
| 生成中/后滚动 | 视口至少移动了指令量的 90% |
| 推理展开/折叠 | 每个面板的 `data-state` 先全开，再全关 |
| 停止生成 | 运行结束，字符数停止增长 |
| 设置打开/滚动/关闭 | 对话框出现，其主体移动，然后关闭 |
| 切换模型 | 点击了一个选项且菜单关闭 |
| 组合器短/中/超长 | 组合器保持了给它的每个长度 |
| 复制 markdown | 之后剪贴板非空 |
| 选择文本 | 选择覆盖至少一半**可见**字符 |
| 全选 + 复制 | 选择非空 |
| 上传图片 | 组合器的附件数上升 |
| 重开线程 | 线程回来时消息数相同 |
| 消息菜单 | 它打开**且**关闭**且**条目数非零 |
| 删除 | `[data-role]` 计数下降 |

**没发生的动作是 `ran: false`，绝不是快速时序。** Radix 菜单触发器在 `pointerdown` 上打开，所以 `element.click()` 让它保持关闭，该列读出一个整齐的小数字。从底部跳转滚动会被意图感知自动滚动判为程序化并弹回，于是视口落回起点，时序精确且毫无意义。

这是本测试框架产生错误答案最常见的方式，已在三个不同子系统里发生过三次。每次形态都一样：永远无法触发的代码，被报告为"无效果"。读时序前先查 `ran`。

### 仪器

| 名称 | 级别 | 读取内容 |
|---|---|---|
| `frames` | 0 | 一个自调度的 rAF 循环、定时器滞后、长任务、CDP 呈现帧 |
| `input` | 0 | 真实按键事件页面侧的按键到绘制 |
| `rss` | 0 | 整个浏览器树的 RSS，在线程上 |
| `glass` | 1 | `scrollHeight` 读、`scrollTop` 写、稳定器属性、变更记录 |

头条数字只来自级别 0。更高级别以开销换命名，`overhead_growth_with_length` 是一道门：与处理相关的开销会取消该级别用于该比较的资格。

rAF 循环**只计数不泵送**，且 `requestAnimationFrame` 不被包装为帧计数器：包装器会为循环计一次页面帧，再为应用在其中调度的每个 rAF 各计一次，结果在 60 Hz 页面上报告 **888 fps**。

定时器钳制在每次测量窗口前**于强制空闲窗口内**校准，而非从一个已有 31,637 个元素站立的页面的最初几个 tick 校准。若校准钳制超过 10 ms，`busy_pct` 为 `null` **并附原因**，绝不是 `0.2%`。

## 门

- **拒绝开发服务器。** React 开发构建会把所调查的轴放大约 3.2 倍，所以在那里的测量会确认任何假设。两项检查：`/@vite/client` 不得提供 JavaScript 模块，且 `bundleType: 0` 必须与 `rendererPackageName: "react-dom"` 出现在同一 chunk。
  - `/@vite/client` 探针检查**返回了什么**，不只是状态码：Unsloth 对任何未知路径都提供其 SPA，所以生产构建会以 `index.html` 回答 200。
  - 标记正则接受**反引号**：生产包经压缩，有一道把短字符串字面量重写为模板字面量的处理。
  - **从不 grep `jsxDEV`。** Streamdown 引入的 `hast-util-to-jsx-runtime` 自带一个命名 `jsxDEV` 的选项守卫，所以 grep 会让一个完全良好的生产构建失败。
- **没有裸零。** 每个合法可为 0 的数值键都带一个兄弟键 `<key>_attempted`。不可测的量是 `null` 并附 `<key>_reason`。
- **三个时钟。** rAF、1 ms 定时器和 CDP 呈现帧。分歧超过 20% 则标记该窗口 `clocks_agree: false`，报告层将其排除出评分。
- **不做跨会话比较。** 每个斜率、比率和 A/B 对都在一个会话内读取，报告层拒绝其他任何情况。该指标集上实测的会话间漂移约 8%，大于大多数真实效果。

## 消融：证明原因而非与之相关

一个斜率陡峭的热帧是线索，不是发现。`arms/knobs.js` 携带运行时注入的旋钮，通过 `add_init_script` 应用到**发布构建**，所以消融无需重新编译：隐藏内容、撤销 `content-visibility` 覆盖、分离自动滚动观察器、中和滚动稳定器属性、冻结 React 而保留 DOM。

每个臂必须声明并报告两件事，否则其读数无价值：

- **INVARIANCE（不变性）**：渲染输出未被旋钮改变的证据。声称精确却随后漂移的臂是**无效**的，不能带保留地引用。
- **POTENCY（效力）**：旋钮确实触发的证据，通过一个必须移动的计数器。精确但效力计数器未移动的臂读作 **NOT RUN**，绝不是"无效果"。

哪个旋钮消除了斜率，就指明了修复。若没有旋钮做到，假设就是错的，而这个负面结果比针对错误机制的修复更有价值。

## 输出

`<out>/payload.jsonl`，每行一个 JSON 对象，产生时即刷新并 fsync，所以第 4 阶梯的渲染器崩溃仍能交付第 1 到 3 阶梯加上崩溃记录。无法完成的 cell 发出 `completed: false` 的 `cell` 行，附失败模式和死亡时的 RSS。（`<out>`