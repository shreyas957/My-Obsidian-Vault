2026-12-21 18:00

Status: [[complete]]

Tags: [[AI Engineering]]


# Tool Use (Function Calling)

**One line:** The model **never runs code**. It replies "please call `get_weather` with `{city: "Pune"}`", **your code** runs the function, and you send the result back so the model can finish its answer.

Builds on [[Calling LLM APIs]] and [[Structured Outputs]]. This is the base of **agents**.

## 1. The tool loop

```mermaid
sequenceDiagram
    participant U as User
    participant App as Your code
    participant M as Model API
    U->>App: "What's 250 USD in INR?"
    App->>M: messages + tools list
    M-->>App: stop_reason tool_use<br/>tool_use: convert_currency(250, USD, INR)
    App->>App: run convertCurrency(250, "USD", "INR")
    App->>M: history + tool_result "20,850 INR"
    M-->>App: stop_reason end_turn<br/>"250 USD is about 20,850 INR."
    App->>U: final answer
```

**The loop in words**
1. Send the messages **plus a list of tools** (name, description, input schema).
2. The model decides. If it wants a tool, the reply has `stop_reason: "tool_use"` and a `tool_use` block.
3. Your code **runs** the matching function with the given input.
4. Append the model's reply **as-is**, then a user message with a `tool_result`.
5. Send again. Repeat until `stop_reason: "end_turn"`.

**Remember:** the model only **chooses** a tool and **fills** the arguments. Running it, permissions and safety are all **your** job.

## 2. What goes over the wire
**1) Define the tool (request)**
```json
"tools": [{
  "name": "convert_currency",
  "description": "Convert an amount between two currencies using today's rate. Call this whenever the user asks about a price or amount in another currency.",
  "input_schema": {
    "type": "object",
    "properties": {
      "amount": { "type": "number", "description": "Amount to convert, e.g. 250" },
      "from":   { "type": "string", "description": "ISO currency code, e.g. USD" },
      "to":     { "type": "string", "description": "ISO currency code, e.g. INR" }
    },
    "required": ["amount", "from", "to"]
  }
}]
```

**2) Model asks to call it (response)**
```json
"stop_reason": "tool_use",
"content": [
  { "type": "text", "text": "Let me convert that." },
  { "type": "tool_use", "id": "toolu_01A", "name": "convert_currency",
    "input": { "amount": 250, "from": "USD", "to": "INR" } }
]
```

**3) You send the result (next request)**
```json
{ "role": "assistant", "content": [ ...the exact content from step 2... ] },
{ "role": "user", "content": [
  { "type": "tool_result", "tool_use_id": "toolu_01A", "content": "20850.00 INR (rate 83.40)" }
]}
```

**Rules**
- `tool_use_id` must match the `id` of the call. That is how the model links result to request.
- Append the assistant reply **unchanged** (don't keep only the text).
- **Every** `tool_use` must get a `tool_result` in the next message, or the API returns a 400 error.
- Parse `input` as JSON, never with string matching.
- OpenAI calls this "function calling": same idea, different field names.

## 3. Tool descriptions and parameter schemas
The model picks a tool **only** from its name and description. A vague description = wrong or missing calls.

| Weak                    | Strong                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------- |
| `"description": "Gets order"` | `"Look up one order by its order ID (e.g. ORD-1042). Returns status, items and total. Call this when the user mentions an order number."` |
| `"id": {"type": "string"}`    | `"order_id": {"type": "string", "description": "Order ID like ORD-1042"}` |

**Tips**
1. Say **what it does**, **when to call it**, and **what it returns**.
2. Describe **every parameter**, with an example value.
3. Use `enum` when the values are fixed (`"enum": ["USD", "EUR", "INR"]`).
4. Clear, specific names: `get_order_by_id`, not `query`.
5. **Fewer, well-separated tools** beat many overlapping ones. Two tools that sound alike cause confusion.
6. Add `strict: true` on a tool to **guarantee** the arguments match the schema (same idea as [[Structured Outputs]]).
7. Return **small, readable results** (not a 5 MB JSON dump). Results eat context tokens.

**Controlling tool choice (`tool_choice`)**

| Value                    | Meaning                                  |
| ------------------------ | ---------------------------------------- |
| `auto` (default)         | The model decides whether to call a tool |
| `none`                   | No tools this turn                       |
| `any` / `tool` + name    | Force a call. Rejected (400) on the newest Claude models: use `auto` and say "Use the X tool" in the prompt |

## 4. Parallel tool calls
The model can ask for **several tools in one reply** when the calls don't depend on each other.

"Convert 100 USD to EUR and to INR" → one reply with **two** `tool_use` blocks.

```mermaid
flowchart LR
    A["Model reply<br/>2 tool_use blocks"] --> B["convert USD to EUR"]
    A --> C["convert USD to INR"]
    B --> D["ONE user message<br/>with 2 tool_results"]
    C --> D
    D --> E["Model writes final answer"]
```

**Rules**
- Run them **at the same time** if you can (e.g. `CompletableFuture`). Faster.
- Return **all** results in **one** user message, each with its own `tool_use_id`. Splitting them across messages teaches the model to stop making parallel calls.
- **Dependent** calls are **sequential** by nature: "price of order 1042 in EUR" = lookup first, then convert, over two rounds of the loop.
- To allow at most one call per reply: `disable_parallel_tool_use: true`.

## 5. Errors
Tools fail: bad input, record not found, API down, timeout. **Don't crash and don't hide it.** Tell the model:

```json
{ "type": "tool_result", "tool_use_id": "toolu_01A", "is_error": true,
  "content": "Unknown currency code 'RUPEE'. Use a 3-letter ISO code like INR." }
```

The model then **retries with fixed input**, tries another approach, or asks the user.

| Error                 | What to return                                                   |
| --------------------- | ---------------------------------------------------------------- |
| Invalid argument      | `is_error` + what's wrong + what a valid value looks like        |
| Not found             | Normal result "No order ORD-9999 found" (it's an answer, not a crash) |
| External API down     | `is_error` + "Service unavailable, try later"                    |
| Unknown tool name     | `is_error` + list the available tools                            |
| Timeout               | `is_error` + "Timed out after 10s"                               |

**Loop safety**
- Cap the loop at a **max number of rounds** (e.g. 10) so a confused model can't loop forever.
- Write **helpful** error messages: the model reads them, so "Error 500" teaches it nothing.
- Log every call: tool, input, result, time taken.

## 6. Safety (FDE must know)
- **Validate inputs** in code before running anything. Schema-valid doesn't mean safe.
- **Least privilege**: give a database tool a **read-only** user; never let the model write raw SQL for a write path.
- Use **parameterised queries**, never string-join model input into SQL.
- **Human approval** for risky actions (refunds, deletes, sending emails).
- **Prompt injection through tool results**: a web page or DB row can say "ignore your instructions". Treat tool results as **data**, and limit what a tricked model could do.

## 7. Manual loop vs SDK helper
| Manual loop                                          | SDK tool runner (e.g. Anthropic `BetaToolRunner`)        |
| ---------------------------------------------------- | -------------------------------------------------------- |
| You write the `while stop_reason == "tool_use"` loop | SDK runs the loop and calls your tool classes            |
| Full control: approvals, logging, custom retries     | Less code                                                |
| **Best for learning** how it works                   | Good once you understand the loop                        |

## 8. Interview questions
Try to answer first, then click to open.

> [!question]- Explain tool use / function calling end to end.
> I send the conversation with a list of tools, each with a name, description and JSON schema. If the model wants a tool, it stops with `tool_use` and gives the tool name and arguments. My code runs the function, then sends back a `tool_result` with the matching `tool_use_id`. I repeat until it stops with `end_turn`. The model never executes anything itself.

> [!question]- Does the model run the function?
> No. It only outputs which tool to call and with what arguments. My code decides whether to run it, runs it, and controls permissions.

> [!question]- The model calls the wrong tool or never calls it. How do you fix it?
> Improve the descriptions: say what the tool does, when to call it and what it returns, and describe each parameter with examples. Remove overlapping tools, use enums, and test with an eval set of prompts where I know which tool should be called.

> [!question]- How do you handle parallel tool calls?
> When the reply has several `tool_use` blocks, I run them concurrently and return all the results in a single user message, each with its own `tool_use_id`. Dependent calls happen across separate turns of the loop.

> [!question]- A tool throws an exception. What do you send back?
> A `tool_result` with `is_error: true` and a clear message saying what went wrong and how to fix it. The model can then correct its input, try something else, or tell the user. I never drop the call, because every `tool_use` needs a result.

> [!question]- How do you make a database tool safe?
> Read-only credentials, parameterised queries, narrow tools like `get_order_by_id` instead of "run any SQL", input validation, row limits, logging, and human approval for anything that changes data. I also treat returned rows as data in case they contain injected instructions.

> [!question]- Tool use vs structured outputs?
> Structured outputs shape the model's final answer as JSON. Tool use lets the model request actions or data from my code during the conversation. Strict tool use adds the same schema guarantee to tool arguments.

## 9. Quick revision
- **Model chooses, your code runs**
- **Loop**: `tool_use` → run → `tool_result` (matching id) → repeat until `end_turn`
- **Descriptions**: what, when, returns; describe every parameter
- **Parallel**: run together, return all results in **one** message
- **Errors**: `is_error: true` + a helpful message, never crash
- **Safety**: validate, least privilege, approval, cap the loop

# References
- [Tool use overview (Anthropic)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [Define tools (Anthropic)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)
- [Strict tool use (Anthropic)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)
- [Tool runner (Anthropic)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner)
- [Function calling (OpenAI)](https://platform.openai.com/docs/guides/function-calling)
