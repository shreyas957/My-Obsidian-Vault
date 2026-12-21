2026-12-22 15:30

Status: [[needs-review]]

Tags: [[AI Engineering]]


# Context Engineering and Memory

**One line:** **Context engineering** = deciding **exactly what goes into the context window, and in what order**, on every call. The context window is a small, expensive desk: put the right papers on it, in the right place.

Builds on [[How LLMs Work]] (context window), [[Prompt Engineering]] and [[RAG]].

**Prompt engineering vs context engineering**
- **Prompt engineering**: how you **write** the instructions.
- **Context engineering**: the whole **assembly** (instructions + tools + retrieved docs + memory + history + tool results), kept within budget, on every turn.

## 1. What goes into the context window
```mermaid
flowchart TD
    A["1. System prompt<br/>role, rules, output format"] --> B["2. Tool definitions"]
    B --> C["3. Examples (few-shot)"]
    C --> D["4. Long-term memory<br/>facts about this user"]
    D --> E["5. Retrieved documents<br/>RAG chunks"]
    E --> F["6. Chat history<br/>summary + recent turns"]
    F --> G["7. Current user message<br/>the question, last"]
    G --> H["Space reserved for the reply<br/>max_tokens"]
```

**Why this order**
1. **Stable first, changing last**: system prompt, tools and examples barely change, so they form a **cacheable prefix**. Prompt caching reuses an identical start of the prompt (see [[LLMOps - Observability, Cost and Reliability]]).
2. **Long documents above the question**: models answer better when the question comes **after** the material.
3. **The question last**, so it's the freshest thing the model reads.
4. **Reserve output space**: input + `max_tokens` must fit in the window.

**Example token budget: HR assistant on a large-window model, using far less than the maximum**

| Part                       | Tokens   | Notes                                  |
| -------------------------- | -------- | -------------------------------------- |
| System prompt              | 1,500    | Cached                                 |
| Tool definitions (4 tools) | 2,000    | Cached                                 |
| Few-shot examples          | 1,000    | Cached                                 |
| User memory                | 300      | "Works in Pune, prefers short answers" |
| Retrieved chunks (top 5)   | 4,000    | After reranking                        |
| Chat history               | 3,000    | Summary + last 6 turns                 |
| User question              | 100      |                                        |
| **Reserved for answer**    | 2,000    | `max_tokens`                           |
| **Total**                  | **~14k** | Fast and cheap, not 200k               |

**Key idea:** a bigger window is **capacity**, not a target. Every extra token costs money and latency and can **distract** the model.

## 2. Chat history
The API is **stateless** ([[Calling LLM APIs]] section 1), so the app decides how much history to resend.

| Strategy                   | How                                                        | Pros / cons                                         |
| -------------------------- | ---------------------------------------------------------- | --------------------------------------------------- |
| Full history               | Send everything                                            | Simple; cost grows every turn; eventually overflows |
| Sliding window             | Last N turns (e.g. 10)                                     | Cheap; forgets important early facts                |
| Token-based truncation     | Drop the oldest turns until under a budget                 | Predictable cost; same forgetting problem           |
| **Summary + recent turns** | Running summary of old turns + last few turns word for word | Good balance (common choice)                       |
| Retrieval over history     | Embed old turns, fetch the relevant ones                   | Very long chats; more complex                       |

**Rules**
- Keep each **`tool_use` and its `tool_result` together**. Dropping one half gives an API error ([[Tool Use]] section 2).
- Never drop the **system prompt**.
- **Trim big tool results** once used: keep "Order ORD-1042: shipped, total 250 USD", not the full 5,000-token JSON.

## 3. Summarising when it overflows
**Trigger:** when history passes a threshold (e.g. **70 to 80%** of your budget), summarise the oldest part.

```mermaid
flowchart LR
    A["Turns 1 to 40<br/>(too long)"] --> B["Summariser call<br/>(small, cheap model)"]
    B --> C["Summary ~300 tokens"]
    C --> D["New context:<br/>summary + turns 35 to 40"]
```

**Summary prompt sketch**
```text
Summarise this conversation for an assistant who will continue it.
Keep: the user's goal, decisions made, facts the user gave (names, IDs, numbers, dates),
open questions and next steps. Drop: greetings, repeated text, dead ends.
Under 300 words.
```

**Example summary**
```text
User (Rahul, Pune office) is planning paternity leave starting 2027-02-10.
Confirmed: 2 weeks paid leave [hr-4.2]; must apply 30 days in advance via the HR portal.
Open: whether he can add 5 days of annual leave. Next: check the carry-over policy (section 6.1).
```

**Watch out**
- Summaries **lose detail**. Keep exact values (IDs, amounts, dates) word for word.
- A summary of a summary of a summary drifts. Store the **full log** outside the model so you can go back to it.
- Some APIs do this for you: Claude has **server-side compaction** (beta), which summarises older context automatically near a threshold.

## 4. Memory
| Type                     | Lives in                              | Example                                          |
| ------------------------ | ------------------------------------- | ------------------------------------------------ |
| **Short-term (working)** | The context window, this conversation | "The order we're discussing is ORD-1042"         |
| **Long-term**            | A database outside the model          | "Prefers replies in Hindi", "Has 2 accounts"     |
| Episodic                 | Stored past conversations or events   | "Last month we fixed their SSO login issue"      |
| Procedural               | Learned ways of doing tasks           | "For this client, always CC the account manager" |

**How long-term memory works**
1. **Write**: after a conversation, an LLM call extracts lasting facts → store them (a DB row or a vector).
2. **Read**: at the start of a new conversation, load or retrieve the relevant facts → put them in the context (box 4 in the diagram).
3. **Update / forget**: newer facts replace older ones ("moved to Bangalore").

**Good practice**
- Store **facts**, not whole transcripts.
- Let users **see and delete** their memory (privacy, GDPR).
- **Don't store** secrets or sensitive data unless needed and allowed ([[LLM Security]]).
- Memory can be **poisoned**: a malicious document could plant a false "fact". Save only what's confirmed.

## 5. "Lost in the middle"
**Finding (Liu et al., 2023):** models use information at the **start** and **end** of a long context well, and information in the **middle** worse. Accuracy on a fact drops when it's buried among many documents.

```text
Accuracy
  high |█                        █
       | █                     █
       |   █                 █
  low  |      █  █  █  █  █
       +---------------------------
        start     middle      end     (position of the key fact)
```

Newer models are much better at this, but the advice still holds.

**What to do**
1. **Fewer, better chunks**: rerank and send the top 5, not the top 50.
2. **Best chunk first** (or last); weakest in the middle.
3. **Instructions and question at the end**, after the documents.
4. **Quote first, then answer**: makes the model find the evidence explicitly.
5. **Measure**: put the key fact at different positions in your eval set and check.

**Related: context rot / distraction.** Irrelevant text in the window lowers accuracy even when it fits. More context isn't free.

## 6. RAG vs long context
Modern models take **hundreds of thousands to 1 million tokens**. So why not paste everything in?

| Question                            | RAG                                      | Long context (paste it all)             |
| ----------------------------------- | ---------------------------------------- | --------------------------------------- |
| Data size                           | Any size (millions of docs)              | Must fit the window                     |
| Cost per question                   | Low (a few thousand tokens)              | High (all tokens, every time)           |
| Latency                             | Low                                      | Higher (reading 500k tokens takes time) |
| Accuracy on one fact                | Depends on retrieval quality             | Good, but can miss things in the middle |
| Questions needing the **whole** doc | Weak ("list every risk in this contract") | **Strong**                             |
| Access control per user             | Easy (filter at retrieval)               | Hard (one big blob)                     |
| Data changes often                  | Re-index changed docs                    | Re-send each time                       |
| Build effort                        | More (a pipeline to build and run)       | Very little                             |

**Cost example (Sonnet 5.5 at $2 per million input tokens):** a 500-page manual ≈ 300,000 tokens.
- Long context: 300k × $2 / 1M = **$0.60 per question**.
- RAG with 5k tokens: **$0.01 per question**.
- Long context **with prompt caching** (cached reads cost a small fraction of the input price, $0.10 per million here): about **$0.03 per question** after the first.

**Rule of thumb**
- **Small, fixed document set + whole-document questions** → long context (+ caching).
- **Large or changing data, many users, permissions** → RAG.
- **Often both**: RAG finds the right 3 documents, then those **whole** documents go into the context.

## 7. Interview questions
Try to answer first, then click to open.

> [!question]- What is context engineering?
> Deciding what goes into the context window on every call, and in what order: system prompt, tools, examples, memory, retrieved documents, history and the user's message, within a token budget. Stable content goes first so it can be cached, long material before the question, and only what helps the current step.

> [!question]- How do you handle chat history that grows too long?
> Keep a running summary of older turns plus the last few turns word for word, triggered at around 70 to 80% of the budget. Keep exact values like IDs and dates in the summary, keep tool calls and results paired, trim large tool outputs, and store the full log outside the model.

> [!question]- What is "lost in the middle"?
> Research showing models use information at the start and end of a long context better than in the middle. Mitigate by sending fewer, reranked chunks, putting the best ones first, putting the question last, and asking the model to quote evidence before answering.

> [!question]- RAG or long context?
> Long context for a small, fixed set of documents and questions that need the whole document, ideally with prompt caching. RAG for large or changing data, per-user permissions and low cost per question. Often a mix: retrieve the right documents, then include them whole.

> [!question]- How would you add long-term memory to an assistant?
> After each conversation, extract lasting facts with an LLM call and store them per user; at the start of the next one, load or retrieve the relevant facts into the context. Newer facts overwrite old ones, users can view and delete them, and sensitive data isn't stored.

> [!question]- The model has a 1M-token window. Why not always fill it?
> Cost and latency grow with every token, accuracy can drop when key facts are buried in noise, and access control gets harder. Use the smallest context that contains what's needed.

## 8. Quick revision
- **Context engineering** = what goes in the window, in what order, within budget
- **Order**: system → tools → examples → memory → documents → history → question; reserve output
- **Stable first** = cacheable; **question last** = better answers
- **History**: summary + recent turns; keep tool pairs; trim tool results
- **Summarise at 70 to 80%**; keep IDs, numbers, decisions
- **Memory**: short-term (window) vs long-term (DB); users can view and delete
- **Lost in the middle**: fewer chunks, best first, question last
- **RAG vs long context**: big/changing/permissioned → RAG; small/whole-doc → long context + caching

# References
- [Lost in the Middle (paper)](https://arxiv.org/abs/2307.03172)
- [Effective context engineering for AI agents (Anthropic)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Prompt caching (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Compaction (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/compaction)
