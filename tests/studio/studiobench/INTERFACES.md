# studiobench 接口

Layer 1（真实路径会话）、Layer 2（追踪与分析）和 Layer 3（消融实验组与报告）之间的契约。本文件中的所有名称均由 Layer 1 拥有。它刻意保持精简：六个概念，全部是普通 dataclass 和 dict，调用时无需跨层导入任何东西。

所有内容从 `tests.studio.studiobench.runtime.types` 导入。`runtime/` 中其他内容均非公开。

```python
from tests.studio.studiobench.runtime.types import (
    Cell, Window, Instrument, ActionContext, ActionResult, Slot, BenchContext, Recorder,
)
from tests.studio.studiobench.instruments import register_instrument
from tests.studio.studiobench.scene import register_action
```

适用于所有跨这些边界的 dict 的规则：

- 仅限 JSON 安全的标量：`str`、`int`、`float`、`bool`、`None`，以及由这些组成的列表/dict。
- **不允许裸零。** 一个合法值可能为零的数值键，必须携带同级键 `<key>_attempted: bool`。无法测量的量值为 `None`，并携带同级键 `<key>_reason: str`。`0` 表示"已测量，且为零"；绝不表示"未运行"。
- 时长单位为毫秒，浮点数，后缀 `_ms`。字节数后缀 `_bytes`，兆字节后缀 `_mb`。计数为整数，无后缀。
- 键为 `snake_case`。instrument 自身不设命名空间；harness 将其 dict 嵌套在自己的名称下。

---

## 1. Cell

**Cell** 是一次被测量的配置：一个梯级、一个实验组、一次重复。它是行键控的单位，也是恢复时跳过的单位。

```python
@dataclass(frozen = True)
class Cell:
    cell_id: str            # stable and filename-safe, e.g. "r10K.A0.rep0"
    rung: str               # "1K" | "10K" | "100K" | "500K" | "1M"
    rung_tokens: int        # nominal token target of the rung
    arm: str                # arm id; "A0" is the shipping build with no knob
    rep: int                # 0-based repetition index
    tier: str               # "quick" | "standard" | "full"
    transport: str          # "provider" (real SSE via the backend) | "direct" (ablation only)
    instrument_level: int   # 0..3; an instrument declaring a higher level stays dormant
    seed: int               # fixture seed; fixed per rung, not per cell
    corpus_hash: str        # sha256 of the frozen corpus shard this cell was built from
    session_id: str         # one browser session; ratios may only be taken WITHIN one of these
    meta: dict              # free-form, never read by Layer 1
```

`cell_id` 由 Layer 1 生成，是所有地方的连接键。Layer 3 通过 `dataclasses.replace(base_cell, arm = ..., cell_id = ...)` 为其实验组构造 cell。

两个 cell 只有在 `session_id` 匹配时才能比较。报告层负责强制执行这一点；Layer 1 保证该字段真实。

---

## 2. 测量窗口

**Window** 是驱动单调时钟上的一个括号区间，instrument 在此期间累积数据。窗口不嵌套、不重叠；在另一个窗口打开时打开新窗口会抛出异常。

```python
@dataclass
class Window:
    name: str               # "action:scroll_after", "stream:gap3", "idle:calibrate"
    kind: str               # "action" | "stream" | "gap" | "idle" | "setup" | "settle" | "teardown"
    cell: Cell
    t_open_ms: float        # driver monotonic ms since session t0
    t_close_ms: float | None
    notes: dict             # writer scratch, merged into the row under "notes"
    instruments: dict       # {instrument_name: dict}, filled on close
```

**`gap` 不是 `stream`，这个区别已经误导过本项目。** 调度器在每个 slot 之前打开一个 `gap` 窗口，以保持动作之间的帧覆盖连续。在标准影片中有十八个这样的窗口，只有前四个包含流式传输：其余是生成后动作之间的静默段。在一个 100K cell 上测量，`stream:gap12` 运行了 32.9 秒，忙碌率 1.6%，此时回复已完成三十秒，而 `stream:drain`——唯一真正关于流的窗口——只有 7 毫秒长。这些窗口在纠正之前一直携带 `kind = "stream"`，任何据此过滤以查找流式阶段的人选中的主要是流后空闲。

名称仍然读作 `stream:gapN`，因为它们是所有已写入载荷中的连接键。信任 `kind`，不要信任名称；要找到流式阶段本身，应从 SSE 流量中检测，而非从两者中的任何一个。

**`setup` 不是 `action`，原因同类。** 唯一的 `setup` 窗口是 `setup:composer_click`，即启动影片的点击。它的大部分开销来自 Playwright 自身注入的可操作性脚本——选择器解析、可见性、稳定性和 `elementsFromPoint` 命中测试——该脚本在页面的主线程上运行，因此阻塞帧的方式与应用工作无法区分。在 500K 时该窗口约 11 秒，而 `max_frame_ms` 锚点的最坏情况为 2,000 毫秒。它被插桩并报告，`scoring/from_payload.py` 通过 `UNSCORED_WINDOW_KINDS` 将其排除在帧池之外。

在会话上作为上下文管理器打开：

```python
with session.window("action:jump", kind = "action") as w:
    ...
    w.note("travelled_px", 8400)
row = w.row()      # a report row, ready for Recorder.emit
```

打开时的顺序，按 `name` 排序的 instrument：`instrument.open(window)`。
关闭时的顺序，**逆序**：`instrument.close(window) -> dict | None`。非 None 返回值存储在 `window.instruments[instrument.name]`。抛出异常的 instrument 会被捕获，在剩余 cell 中禁用，并记录为 `window.instruments[name] = {"error": "...", "disabled": True}`，因此一个损坏的 instrument 永远不会丢失窗口。

`window.duration_ms` 是墙钟时间，始终存在。它不是指标；它是 instrument 用于除法的分母。

---

## 3. Instrument

Instrument 是满足此协议的任何对象。除 `name` 和 `level` 外，所有方法都是可选的；harness 使用 `getattr(inst, "open", None)`。

```python
class Instrument(Protocol):
    name: str               # unique, snake_case, becomes the key in window.instruments
    level: int              # minimum instrument_level at which this runs; 0 = always

    def attach(self, ctx: BenchContext) -> None: ...
    def start_cell(self, cell: Cell) -> None: ...
    def open(self, window: Window) -> None: ...
    def close(self, window: Window) -> dict | None: ...
    def end_cell(self, cell: Cell) -> dict | None: ...    # stored on the cell row
    def detach(self) -> None: ...
```

注册通过零参数**工厂**上的装饰器完成，因此在 level 实际选中它之前不会构造任何东西（也不会导入重型模块）：

```python
# tests/studio/studiobench/instruments/tracing.py       (Layer 2)
from tests.studio.studiobench.instruments import register_instrument

@register_instrument(name = "tracing", level = 2)
def _make():
    from .tracing_impl import TracingInstrument
    return TracingInstrument()
```

`instruments/__init__.py` 暴露 `register_instrument(name, level)`、`available()` 和 `build(level) -> list[Instrument]`。Layer 2/3 instrument 模块的导入由 `instruments/__init__.py:load_all()` 完成，它按名称导入每个同级模块，并将 `ImportError` 吞入记录的 `instrument_unavailable` gate 行。添加文件即可注册。

**开销声明。** 任何 `level >= 1` 的 instrument 必须从 `end_cell` 返回键 `overhead_ms`（其自身开销的最佳估计）和 `overhead_attempted: bool`。Layer 1 不使用它；报告层的 `overhead_growth_with_length` gate 使用。

Layer 1 自带 `frames`（level 0）、`input`（level 0）、`glass`（level 0）和 `rss`（level 0）。

---

## 4. Action

Action 是用户执行的一个命名操作，在恰好一个窗口内运行，有硬预算。

```python
@dataclass
class ActionResult:
    ran: bool               # did the thing actually happen
    expect_ok: bool | None  # did the assertion prove it; None only if ran is False
    expect: dict            # the EVIDENCE, e.g. {"commanded_px": 4000, "travelled_px": 3980}
    timings: dict           # {"open_ms": 12.4, ...}; empty dict if ran is False
    reason: str | None      # required when ran is False or expect_ok is False
    slot_missed: bool = False
```

未发生的 action 为 `ran = False`。它**绝不**被报告为快速计时，且此时 `timings` 必须为空。发生了但断言失败的 action 为 `ran = True, expect_ok = False` 并附带原因，其计时被记录，但报告层应拒绝引用它们。

注册：

```python
from tests.studio.studiobench.scene import register_action

@register_action(name = "scroll_after", default_budget_ms = 4000)
def scroll_after(ctx: ActionContext) -> ActionResult: ...
```

```python
@dataclass
class ActionContext:
    page: Any               # Playwright sync Page
    cdp: Any | None         # CDPSession, or None off Chromium
    cell: Cell
    window: Window
    args: dict              # from the Slot
    budget_ms: int          # remaining budget at entry; the action must not exceed it
    dom: "StudioDom"        # selector adapter, see below
    log: Callable[[str], None]
```

`StudioDom` 是 Layer 1 对真实应用选择器的适配器。它暴露 `viewport()`、`composer()`、`send_button()`、`stop_button()`、`messages()`、`last_assistant()`、`action_button(label)`、`reasoning_triggers()` 和 `js_api()`（页内对象的名称，`window.__sb.dom`，即抢救出的 action JS 所调用的对象）。Layer 3 应通过它而非硬编码选择器，这样选择器变更只需一处编辑。

---

## 5. Scene slot

Scene 是一部**影片**，不是任务列表。每个 action 在会话墙钟上有固定的起始偏移和固定预算。

```python
@dataclass(frozen = True)
class Slot:
    action: str             # a registered action name
    t_start_ms: int         # offset from the start of the measured window of the cell
    budget_ms: int
    args: dict = field(default_factory = dict)
    required: bool = True   # a missed required slot marks the cell degraded, not failed
```

如果调度器到达某个 slot 时墙钟已超过 `t_start_ms + budget_ms`，该 slot **不运行**：它发出 `ActionResult(ran = False, slot_missed = True, reason = "slot missed")`，影片继续。因此慢机器与快机器走相同长度的会话中的相同路径，这是两台机器可比较的唯一方式。

Layer 3 可以通过 `Scene(slots = [...])` 为每个实验组提供自己的 slot 列表，但同一批次中各实验组的总场景时长必须相同，否则阶梯不可加。

---

## 6. 报告行

每行一个 JSON 对象，产生时即追加到 `report/payload.jsonl`，因此第 4 梯级的渲染器崩溃仍能交付第 1 至 3 梯级。

```python
recorder.emit({
    "schema": "studiobench/1",
    "row_type": "action",       # run_meta | gate | cell | window | action | sample | failure
    "ts_ms": 1234.5,            # driver monotonic ms since session t0
    "session_id": "...",
    "cell_id": "r10K.A0.rep0",  # absent only on run_meta and pre-cell gate rows
    ...                          # row_type specific payload
})
```

`Recorder` 为：

```python
class Recorder:
    def emit(self, row: dict) -> None: ...          # validates, stamps, appends, flushes
    def gate(self, name: str, passed: bool, detail: dict) -> None: ...
    def failure(self, cell_id: str | None, kind: str, detail: dict) -> None: ...
    def rows(self, row_type: str | None = None) -> Iterator[dict]: ...   # re-reads the file
```

`emit` 在缺失时打上 `schema`、`ts_ms` 和 `session_id`，拒绝没有 `row_type` 的行，并对每行执行 `flush()` 加 `os.fsync`。只能从驱动线程安全调用。

行类型及其必需载荷：

| `row_type` | 必需键 |
|---|---|
| `run_meta` | `tier`、`tool_version`、`corpus_hash`、`studio_ref`、`bundle`、`platform`、`started_at` |
| `gate` | `name`、`passed`、`detail` |
| `cell` | `cell`、`completed`（bool）、`fidelity`、`chars_per_token`、`instruments` |
| `window` | `name`、`kind`、`t_open_ms`、`duration_ms`、`instruments`、`notes` |
| `action` | `action`、`window`、`ran`、`expect_ok`、`expect`、`timings`、`reason`、`slot_missed` |
| `sample` | `t_ms`，加上 1 Hz 采样器产生的任何内容 |
| `failure` | `kind`、`detail`；`cell_id` 可为 null |

未能完成的 cell 仍发出 `cell` 行，带 `completed: false`、其失败模式、最后一条 `sample` 行和 `rss_at_death_mb`。这是一等结果，不是空白。

---

## 7. BenchContext

传给 `Instrument.attach`，实验组也可用。

```python
@dataclass
class BenchContext:
    browser: Any            # Playwright Browser
    context: Any            # BrowserContext
    page: Any               # the page under measurement
    cdp: Any | None
    base_url: str           # the Unsloth the session is driving
    session_id: str
    tier: str
    instrument_level: int
    paths: "Paths"          # .out, .payload_jsonl, .traces, .symbols, .corpus
    recorder: Recorder
    log: Callable[[str], None]
    browser_procs: list     # psutil.Process roots of the browser tree, possibly empty
```

`ctx.page` 可能在 cell 之间被**替换**（渲染器崩溃后通过打开新页面恢复）。缓存 `page` 的 instrument 必须在 `start_cell` 中重新读取，而非在 `attach` 中。

---

## 8. 就绪 gate，以及 WINDOWED 实验组必须发布的内容

在任何窗口打开之前，会话层等待线程就绪。此前这意味着"每条种子消息都已挂载"，而虚拟化消息列表的实验组永远无法满足：它按设计只挂载一个窗口，因此计数永远不会到达，cell 在影片开始前就死亡。现在 gate 是四个条件而非一个计数，并以两种模式之一运行。完整论证见 `runtime/readiness.py`。

`full` 是默认值，每个正常实验组都运行它。它严格强于已发布的版本：每条种子消息已挂载，加上线程已稳定（相隔 600 毫秒的两个采样在挂载计数、元素计数和视口 scrollHeight 上一致）且线程末尾存在（`runtime/seeder.turn_marker` 写入最后一条用户轮次的标记在挂载集合中，位于其末尾）。

`windowed` 通过 `--windowed-arm treatment` 按实验组请求。它去掉挂载计数条件，增加四个：

| 条件 | 要求 |
| --- | --- |
| `total_declared` / `total_matches_seeded` | 每个挂载的 `[data-role]` 携带 `aria-setsize`，全部一致，等于 seeder 写入的消息数。仅当整个线程无论如何都已挂载时豁免，即全挂载条件本身 |
| `posinset_on_every_row` | 每条挂载的消息携带 `aria-posinset` |
| `anchored_at_end` | 应用报告自身在底部（`.aui-thread-scroll-to-bottom` 携带 `invisible`），仅在不满足时回退到 scrollTop 算术 |
| `pin_settled` | `--aui-scroll-stabilizer` 不在视口中，或自稳定页面的上次探测以来未变（自动滚动保留其最后值作为残余填充，直到用户向上滚动） |

**这是实验组必须满足的契约，不是今天存在的信号。** Unsloth 在聊天线程中任何地方都不发布虚拟化，也不发布序数属性。WAI-ARIA 已要求项目并非全部在 DOM 中的列表发布 `aria-setsize` 和 `aria-posinset`，因此省略它们的实验组无论对帧率做了什么，都无法与屏幕阅读器配合使用，拒绝评分它是正确答案而非不便。

每个 cell 一次，在空闲窗口之前，`windowed` 实验组额外运行 `probe_thread_completeness