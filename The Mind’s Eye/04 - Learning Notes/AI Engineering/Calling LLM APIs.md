2026-12-19 12:00

Status: [[complete]]

Tags: [[AI Engineering]]


# Calling LLM APIs

**One line:** You send the **whole conversation** as a list of messages in one HTTP request. The model sends back the next reply, plus how many tokens it used and why it stopped.

Builds on [[How LLMs Work]]. Examples use the Claude (Anthropic) Messages API. OpenAI and others follow the same ideas with small differences.

## 1. Messages API: system, user, assistant
| Role          | Who writes it   | Used for                                     |
| ------------- | --------------- | -------------------------------------------- |
| **system**    | You (developer) | Rules, persona, format. "You are a support bot for X." |
| **user**      | End user        | Questions and inputs                         |
| **assistant** | The model       | Its earlier replies, sent back as history    |

**Request**
```json
POST https://api.anthropic.com/v1/messages
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 1024,
  "system": "You are a concise Java tutor.",
  "messages": [
    { "role": "user",      "content": "What is a HashMap?" },
    { "role": "assistant", "content": "A key-value store with O(1) average lookup." },
    { "role": "user",      "content": "And how is it different from TreeMap?" }
  ]
}
```

**Response (important fields)**
```json
{
  "role": "assistant",
  "content": [ { "type": "text", "text": "TreeMap keeps keys sorted..." } ],
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 52, "output_tokens": 140 }
}
```

**Remember**
- The API is **stateless**. For a chat, keep a list in your code and append each user message **and** each assistant reply, then send the whole list every turn.
- So **every turn costs more** than the last one: the input grows with the history.
- `content` is a **list of blocks** (text, images, tool calls), not one string.
- User and assistant turns alternate, and the list starts with a user turn.
- Claude takes `system` as a **separate field**. OpenAI puts it inside `messages` with `role: "system"`. Same idea.
- Some newer models (current Claude models included) reject `temperature` and `top_p`. Check the model's docs before setting them.

## 2. Streaming
Without streaming you wait for the full reply. With streaming the server sends small pieces as each token is generated, using **SSE (Server-Sent Events)**: one long HTTP response where the server pushes events.

```mermaid
sequenceDiagram
    participant App
    participant API
    App->>API: POST /v1/messages with stream true
    API-->>App: message_start (input token count)
    API-->>App: content_block_delta "Tree"
    API-->>App: content_block_delta "Map keeps"
    API-->>App: content_block_delta "keys sorted..."
    API-->>App: message_delta (stop_reason, output token count)
    API-->>App: message_stop
```

| Use streaming when                     | Skip it when                         |
| -------------------------------------- | ------------------------------------ |
| A person is watching (chat UI, CLI)    | Backend jobs that need the full JSON |
| Long outputs (avoids HTTP timeouts)    | Short replies, simple scripts        |

- **Same total time and same cost.** Streaming only improves how fast it **feels**.
- The metric to know: **TTFT (Time To First Token)**, how long until the first word shows.
- Token usage arrives at the **end** of the stream (`message_delta`), so read it there.
- Errors can arrive **in the middle** of a stream after a 200 OK. Handle them separately from normal HTTP errors.

## 3. max_tokens and stop reasons
- `max_tokens` = the **most output tokens** the model may generate for this reply. It does not limit input.
- It is a **hard cut-off**: the model does not know the limit, so the reply simply stops mid-sentence.
- Input + `max_tokens` must fit inside the context window.

**Always check `stop_reason` before using the reply:**

| stop_reason     | Meaning                                  | What your code does                         |
| --------------- | ---------------------------------------- | ------------------------------------------- |
| `end_turn`      | Model finished normally                  | Use the reply                               |
| `max_tokens`    | Hit your limit, reply is **cut off**     | Raise the limit, or ask it to continue      |
| `stop_sequence` | Hit a stop string you gave               | Expected, use the reply                     |
| `tool_use`      | Model wants to call a tool               | Run the tool, send back the result          |
| `refusal`       | Model declined for safety reasons        | Show a safe message, do not use the content |

- Common bug: JSON output gets cut by `max_tokens`, then `JSON.parse` fails. **Check `stop_reason` first.**
- Do not set `max_tokens` too low "to save money". You pay only for tokens actually generated, so a low limit mostly gives you broken replies.

## 4. Rate limits and retries
**Rate limits** = how much you may send per minute, set per account tier:
- **RPM**: requests per minute
- **ITPM / OTPM**: input / output tokens per minute
- Response headers tell you what is left (e.g. `anthropic-ratelimit-tokens-remaining`).

**Which errors to retry**

| Status                | Meaning                     | Retry?                      |
| --------------------- | --------------------------- | --------------------------- |
| 429                   | Rate limited                | Yes, after `retry-after`    |
| 500 / 529             | Server error / overloaded   | Yes, with backoff           |
| Timeout, network drop | Connection problem          | Yes                         |
| 400                   | Bad request (your bug)      | **No**, fix the request     |
| 401 / 403             | Bad key / no permission     | **No**                      |

**Exponential backoff with jitter**

```mermaid
flowchart TD
    A["Send request"] --> B{"Response?"}
    B -->|"200 OK"| C["Use reply"]
    B -->|"400, 401, 403"| F["Fail fast and log<br/>(your bug, retry won't help)"]
    B -->|"429, 5xx, timeout"| D{"Retries left?"}
    D -->|"yes"| E["Wait 1s, 2s, 4s...<br/>plus random jitter"]
    E --> A
    D -->|"no"| G["Give up, show error"]
```

- **Backoff**: wait longer after each failure (1s, 2s, 4s, 8s).
- **Jitter**: add a random amount so 1,000 clients don't all retry at the same moment.
- If the server sends `retry-after`, wait that long.
- Official SDKs already retry (Anthropic SDK: 2 retries by default). Don't wrap your own retry loop around them.
- At scale: put a **queue** in front, limit how many calls run at once, and send non-urgent work to the **Batch API** (about 50% cheaper, results within 24 hours).

## 5. Cost per input and output token
Prices are quoted **per million tokens (MTok)**, and **output costs more than input** (about 5x on Claude).

```
cost = input_tokens  / 1,000,000 × input price
     + output_tokens / 1,000,000 × output price
```

**Example:** Sonnet 5.5 ($2 in / $10 out). One turn with 2,000 input and 500 output tokens:
- Input: 2,000 / 1M × $2 = $0.004
- Output: 500 / 1M × $10 = $0.005
- **Total = $0.009** (less than one cent)

**What makes the bill grow**
1. **Chat history**: by turn 20 you resend every earlier message, so input tokens keep rising.
2. **Long system prompts and documents** sent on every call.
3. **Thinking or reasoning tokens**: they are billed as **output**, so `output_tokens` can be larger than the visible text.

**Ways to cut cost**
1. **Prompt caching**: reuse an unchanged prefix (system prompt, documents). Cached reads cost a small fraction of the normal input price.
2. **Smaller model** for easy tasks.
3. **Batch API** for work that can wait (about 50% off).
4. Trim or summarise old history. Ask for shorter answers.

## 6. Picking a model tier
Claude tiers (December 2026 prices, per MTok, **check the pricing page**, these change):

| Tier       | Model ID            | Input / Output | Good for                                            |
| ---------- | ------------------- | -------------- | --------------------------------------------------- |
| **Small**  | `claude-haiku-5-5`  | $0.10 / $0.50  | Classification, extraction, routing, high volume   |
| **Medium** | `claude-sonnet-5-5` | $2 / $10       | Most apps: chat, coding, RAG answers                |
| **Large**  | `claude-opus-5-5`   | $4 / $20       | Hard reasoning, complex agents, top quality         |
| **Top**    | `claude-fable-5-2`  | $8 / $40       | The hardest, longest tasks                          |

**How to choose (interview answer)**
1. Write down what matters: **quality, latency, cost**. You usually trade one for another.
2. Build a small **eval set** (20 to 50 real examples with expected answers).
3. Run it on 2 or 3 models. Pick the **cheapest one that passes**.
4. Compare **cost per finished task**, not per request. A cheap model that needs 3 retries can cost more.
5. Mix models: a small model **routes or classifies**, a big model handles the hard cases.

## 7. Project checklist: CLI chat with token and cost per turn
What the project must do, mapped to this note:
- [ ] API key from an **environment variable**, never in code or git
- [ ] Keep a **message list**: append the user turn, then the assistant reply (section 1)
- [ ] Send a **system prompt** on every request (section 1)
- [ ] **Stream** the reply to the terminal as it arrives (section 2)
- [ ] After each turn, read `usage.input_tokens` and `usage.output_tokens` (section 5)
- [ ] Print the cost of the turn and a running total, with prices in config, not hardcoded (section 5)
- [ ] Warn when `stop_reason` is `max_tokens` (section 3)
- [ ] Catch 429 and 5xx errors cleanly instead of crashing (section 4)
- [ ] Watch input tokens grow each turn, and notice why (section 1)

**Example output**
```
You > What is a HashMap?
AI  > A HashMap stores key-value pairs...
[turn 1] in: 45  out: 180  cost: $0.00189  total: $0.00189
You > How is it different from TreeMap?
AI  > TreeMap keeps keys sorted...
[turn 2] in: 238  out: 160  cost: $0.00208  total: $0.00397
```

## 8. Interview questions
Try to answer first, then click to open.

> [!question]- The LLM API is stateless. How does a chatbot remember the conversation?
> The app keeps the message history and sends all of it on every request. That is why cost and latency grow as the chat gets longer, and why long chats need trimming, summarising or caching.

> [!question]- Does streaming make responses faster or cheaper?
> Neither. Total time and token cost stay the same. It shows the first tokens sooner (lower time to first token), so it feels faster to the user. It also helps avoid HTTP timeouts on long outputs.

> [!question]- Your JSON parsing fails randomly in production. What do you check first?
> `stop_reason`. If it is `max_tokens`, the output was cut off. Raise `max_tokens`, ask for smaller outputs, or use the provider's structured output feature.

> [!question]- You keep getting 429 errors under load. What do you do?
> Retry with exponential backoff and jitter, and respect `retry-after`. Then fix the cause: limit concurrent calls with a queue, cache repeated prompts, move non-urgent work to the Batch API, use a smaller model where it is good enough, or ask for a higher rate limit.

> [!question]- Which errors should you never retry?
> 400 (bad request), 401 (bad key) and 403 (no permission). Retrying cannot fix them. Fix the request or the credentials.

> [!question]- Estimate the monthly cost of a support bot.
> Requests per day × average input tokens × input price, plus requests per day × average output tokens × output price, times 30. Example: 10,000 chats a day, 3,000 in and 300 out each, on Sonnet 5.5: input 30M × $2 = $60, output 3M × $10 = $30, so about $90 a day, or $2,700 a month. Then say how to lower it: caching, a smaller model for simple questions, shorter history.

> [!question]- A client asks which model to use. How do you answer?
> It depends on their quality, latency and cost needs. I build an eval set from their real examples, test two or three tiers, and pick the cheapest that meets the quality bar, measured as cost per completed task. Often a small model routes and a larger one handles hard cases.

## 9. Quick revision
- **Stateless**: send the full history every time
- **system / user / assistant**: rules / questions / replies
- **Streaming**: same cost, feels faster (TTFT)
- **max_tokens**: hard cut on output, check `stop_reason`
- **Retry**: 429, 5xx and timeouts, with backoff + jitter. Never 400, 401, 403
- **Cost**: tokens / 1M × price, output costs about 5x input
- **Model choice**: cheapest model that passes your evals

# References
- [Anthropic Messages API](https://platform.claude.com/docs/en/api/messages)
- [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming)
- [Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)
- [Rate limits](https://platform.claude.com/docs/en/api/rate-limits)
- [Errors](https://platform.claude.com/docs/en/api/errors)
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)
