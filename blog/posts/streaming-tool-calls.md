流式输出里处理普通文本很简单：收到 delta 就往界面上追加。但 Function Calling 的参数不是一次性给全的，`tool_calls[].function.arguments` 是一段段 JSON 字符串碎片，直接 `json.loads` 几乎必然在某个中间帧报错。

## 一、问题长什么样

一次流式响应中，工具调用可能按索引分成多帧：

```json
{ "tool_calls": [{ "index": 0, "id": "call_1", "function": { "name": "search", "arguments": "" } }] }
```

后续帧只携带增量参数：

```json
{ "tool_calls": [{ "index": 0, "function": { "arguments": "{\"query\":" } }] }
```

```json
{ "tool_calls": [{ "index": 0, "function": { "arguments": "\"东莞 天气\"}" } }] }
```

注意：

- 同一个 `index` 可能出现多次，也可能同一帧里有多个 `index`（并行工具调用）。
- `id`、`name` 通常只在首帧出现，后续帧不要假设它们还在。
- 碎片边界可能落在字符串中间、转义符中间，甚至一个多字节字符的传输边界上（取决于 SDK 是否已经解码，需看具体实现）。

## 二、按 index 归并，而不是按帧覆盖

正确做法是为每个工具调用维护一个累积器：

```python
from dataclasses import dataclass, field

@dataclass
class ToolCallAccumulator:
    index: int
    call_id: str = ""
    name: str = ""
    arguments: str = ""

class ToolCallState:
    def __init__(self):
        self._calls: dict[int, ToolCallAccumulator] = {}

    def ingest(self, delta) -> None:
        for piece in getattr(delta, "tool_calls", None) or []:
            idx = piece.index
            acc = self._calls.setdefault(idx, ToolCallAccumulator(index=idx))
            if piece.id:
                acc.call_id = piece.id
            fn = piece.function
            if fn:
                if fn.name:
                    acc.name += fn.name
                if fn.arguments:
                    acc.arguments += fn.arguments

    def ready_calls(self) -> list[dict]:
        result = []
        for acc in self._calls.values():
            if not acc.name:
                continue
            result.append({
                "id": acc.call_id,
                "name": acc.name,
                "arguments": acc.arguments,  # 原始字符串，执行前再解析
            })
        return result
```

关键点：**参数始终按字符串拼接，不要每帧解析。** 只有在收到 `finish_reason: "tool_calls"`（或流结束）后，才做一次 `json.loads`。

## 三、用显式状态机管理一轮 Agent

工具调用会让“模型输出 → 执行工具 → 把结果回传 → 模型继续”形成循环，建议把状态显式化：

```text
IDLE
  │ 用户消息
  ▼
STREAMING_ASSISTANT ──文本增量──► 渲染气泡
  │
  │ finish_reason = tool_calls
  ▼
PARSING_CALLS ──JSON 合法──► EXECUTING_TOOLS
  │                            │
  │ JSON 非法                  │ 工具结果
  ▼                            ▼
ERROR / 修复或重试        APPENDING_TOOL_MESSAGE
                               │
                               ▼
                          再次请求模型（回到 STREAMING）
```

工程上有几个容易忽略的细节：

1. **工具执行要设超时和取消**：用户中途停止生成时，正在跑的搜索、HTTP 请求应能随任务一起取消。
2. **参数解析失败不要把半截 JSON 抛给用户**：记录原始 `arguments`，可以选择把错误作为 tool result 回传给模型，让它自我修正一次。
3. **并行调用要等齐**：多个 `index` 的工具调用全部结束后，再统一追加 `role: "tool"` 消息；部分实现要求每个 `tool_call_id` 都有对应结果，缺一个都会在下次请求时报错。
4. **幂等**：流式重试可能导致同一工具被执行两次。对写操作（发消息、下单）要用 `call_id` 或业务幂等键去重。

## 四、前端展示：可以“边出参数边显示”，但别当 JSON 用

如果想让用户看到工具正在生成参数，可以把累积字符串当作纯文本展示，或者做容错的局部解析；但**执行依据只能是流结束后完整解析的对象**。界面上建议区分三个状态：

- 正在生成调用（spinner + 工具名）；
- 正在执行（可展示已解析的关键参数）；
- 已完成 / 失败（可展开查看入参与返回）。

## 五、小结

- 流式工具调用的 `arguments` 是增量字符串，按 `index` 归并拼接，结束后再解析。
- 用显式状态机管理“生成—解析—执行—回传—继续”的循环，并处理超时、取消、重试与幂等。
- 并行工具调用要等齐并逐个回传 `tool_call_id` 的结果。
- 半截参数只用于展示，不能用于执行。
