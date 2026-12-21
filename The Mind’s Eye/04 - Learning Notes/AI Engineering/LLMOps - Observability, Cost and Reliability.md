2026-12-22 18:00

Status: [[needs-review]]

Tags: [[AI Engineering]]


# LLMOps: Observability, Cost and Reliability

**One line:** LLMOps = running LLM features **in production** like any serious service: **trace** every request, **watch** cost and latency, **cut** spend with caching, batching and routing, **survive** provider failures, and put **guardrails** around inputs and outputs.

Builds on [[Calling LLM APIs]], [[Evaluation Basics]], [[RAG]], [[Agents]] and [[LLM Security]].

## 1. Tracing each request
A **trace** = the full story of one request; each step inside it is a **span**.

```mermaid
flowchart TD
    T["Trace: request 8f2a<br/>user u-77, tenant acme, 3.4 s, $0.0121"] --> S1["Span: query rewrite<br/>Haiku 5.5, 210 ms, 180 tokens"]
    T --> S2["Span: hybrid search<br/>85 ms, 50 candidates"]
    T --> S3["Span: rerank<br/>240 ms, top 5 ids"]
    T --> S4["Span: answer<br/>Sonnet 5.5, 2.6 s, TTFT 620 ms"]
    S4 --> S5["Span: tool call get_order<br/>40 ms, ok"]
    T --> S6["Span: output guardrail<br/>PII scan, pass"]
```

**What to record on every LLM call**

| Field                        | Why                                                        |
| ---------------------------- | ---------------------------------------------------------- |
| Request / trace ID           | Find one bad answer among millions                         |
| User, tenant, feature        | Cost and quality per customer and per feature              |
| **Prompt version, model ID** | Know which version produced which answer ([[Prompt Engineering]] section 6) |
| Input / output tokens        | Cost; spot prompt bloat                                    |
| Cache read / write tokens    | Is caching working?                                        |
| Latency: **TTFT** and total  | User experience                                            |
| `stop_reason`                | A spike in `max_tokens` = cut-off answers                  |
| Tool calls (name, args, result, time) | Debug agents                                      |
| Retrieved doc IDs and scores | Debug RAG ("was the right chunk there?")                   |
| Errors and retries           | Reliability                                                |
| Cost in $                    | Budgets and dashboards                                     |
| User feedback                | Quality signal                                             |

**Tools:** OpenTelemetry (has GenAI conventions) into Grafana / Datadog, or LLM-specific tools such as Langfuse, LangSmith, Arize Phoenix, Helicone. **Mask PII** before storing traces ([[LLM Security]] section 4).

## 2. Cost and latency dashboards
**Panels worth having**

| Panel                                         | Alert example                                           |
| --------------------------------------------- | ------------------------------------------------------- |
| **Cost per day** by feature, tenant, model    | Daily cost > 150% of the 7-day average                  |
| **Cost per request / per completed task**     | Jumps after a release → prompt got longer               |
| Tokens in/out per request (p50, p95)          | p95 input tokens doubled                                |
| **Latency p50 / p95 / p99**, **TTFT**         | p95 TTFT > 2 s                                          |
| **Error rate** by type (429, 5xx, timeouts)   | 429s > 1% → rate limit problem                          |
| `stop_reason` mix                             | `max_tokens` > 2% → answers cut off                     |
| **Cache hit rate**                            | Drops to 0 → someone put a timestamp in the system prompt |
| Tool error rate                               | A tool's errors spike → its downstream API is down      |
| Guardrail block rate                          | Sudden spike → attack or broken prompt                  |
| 👎 rate, eval scores over time                | Quality dropped after a model change                    |

**Unit economics:** know "**cost per resolved ticket**" or "**cost per processed invoice**". That's what a client or manager cares about, not cost per token.

## 3. Prompt caching
**Idea:** if many requests start with the **same prefix** (system prompt, tools, a big document), the provider stores the processed prefix and reuses it. Cheaper **and** faster (lower TTFT).

**Claude pricing rules (check the docs for your model)**
- Cache **write**: **1.25×** the input price (5-minute cache) or **2×** (1-hour cache).
- Cache **read**: about **0.1×** the input price (some models even less).
- The 5-minute cache refreshes for free each time it's used.

**Example:** 20,000-token prefix (policy manual + instructions), 1,000 requests within the cache window, Sonnet 5.5 ($2 / M input, cached read $0.10 / M):

| Setup         | Calculation                                          | Cost        |
| ------------- | ---------------------------------------------------- | ----------- |
| No caching    | 1,000 × 20k tokens × $2 / M                          | **$40.00**  |
| With caching  | 1 write (20k × $2.50 / M) + 999 reads (20k × $0.10 / M) | **≈ $2.05** |

About **95% cheaper** for the repeated part.

**How to make caching work**
1. **Stable content first**: tools → system prompt → documents → then the changing parts ([[Context Engineering and Memory]] section 1).
2. **Nothing that changes** in the prefix: no timestamps, request IDs, user names, or tools in random order.
3. The prefix must pass a **minimum length** (model-dependent) or it silently won't cache.
4. **Check `cache_read_input_tokens`** in usage. If it's always 0, something is breaking the prefix.

## 4. Batch APIs
For work that **doesn't need an instant answer**: submit thousands of requests at once and collect results later.
- **About 50% cheaper** (Anthropic and OpenAI both offer this), results within 24 hours (often much sooner).
- Use for: nightly document processing, back-filling embeddings or summaries, running **eval suites**, bulk classification.
- Results can come back **in any order**: match them by your `custom_id`.
- Combine with caching for extra savings.

## 5. Model routing
**Don't send everything to the biggest model.** Route each request to the cheapest model that does it well.

| Approach              | How                                                                 | Example                                          |
| --------------------- | ------------------------------------------------------------------- | ------------------------------------------------ |
| **Rules**             | By feature or input type                                            | Classification → Haiku; contract analysis → Opus |
| **Classifier router** | A small model rates difficulty, then picks the model                | "Simple FAQ" → Haiku, "multi-step" → Sonnet      |
| **Cascade**           | Try the small model; escalate if validation fails or confidence is low | Haiku extracts invoice → validation fails → retry on Sonnet |

**Example traffic split (support assistant, 100k requests / day)**

| Route              | Share | Model       | Avg cost / request | Daily cost |
| ------------------ | ----- | ----------- | ------------------ | ---------- |
| FAQ / simple       | 70%   | Haiku 5.5   | $0.0004            | $28        |
| Normal             | 25%   | Sonnet 5.5  | $0.008             | $200       |
| Hard / escalated   | 5%    | Opus 5.5    | $0.016             | $80        |
| **Total**          |       |             |                    | **$308**   |
| *All on Sonnet*    | 100%  | Sonnet 5.5  | $0.008             | *$800*     |

**Check routing with evals**: quality per route must hold, or the savings are fake.

## 6. Fallbacks and reliability
Providers have outages, rate limits and slow periods. Plan for them.

```mermaid
flowchart LR
    R["Request"] --> P["Primary model<br/>timeout 30 s"]
    P -->|"ok"| OK["Answer"]
    P -->|"429 or 5xx<br/>after retries"| F1["Fallback model<br/>(other tier or region)"]
    F1 -->|"ok"| OK
    F1 -->|"fails"| F2["Fallback provider<br/>(if allowed)"]
    F2 -->|"fails"| G["Graceful message:<br/>'Busy right now, try again'<br/>or queue the job"]
```

**Toolbox**
| Technique                 | What it does                                                      |
| ------------------------- | ----------------------------------------------------------------- |
| **Retries with backoff**  | Handle short 429 / 5xx blips ([[Calling LLM APIs]] section 4)     |
| **Timeouts**              | Never wait forever; streaming helps with long outputs             |
| **Fallback model**        | Same provider, another model or region                            |
| **Fallback provider**     | Another vendor (prompts need testing on both!)                    |
| **Circuit breaker**       | After many failures, stop calling for a while instead of piling on |
| **Queue + workers**       | Smooth out spikes; retry later for async work                     |
| **Per-tenant rate limits** | One customer can't use all your capacity                         |
| **Graceful degradation**  | Show search results without an AI summary, or "try again later"   |
| **Idempotency**           | A retried "create ticket" tool call shouldn't create two tickets  |

Some providers offer **built-in fallbacks** (Claude can fall back to another model inside the same API call when a request is declined).

## 7. Guardrails in production
**Guardrails** = checks around the model, written **in code**, so behaviour doesn't depend only on the prompt.

```mermaid
flowchart LR
    U["User input"] --> I["Input guardrails"]
    I --> M["LLM + tools"]
    M --> A["Action guardrails"]
    A --> O["Output guardrails"]
    O --> R["Response to user"]
```

| Stage       | Checks                                                                                   |
| ----------- | ---------------------------------------------------------------------------------------- |
| **Input**   | Max length / tokens; injection classifier; PII redaction; topic allowed?; per-user rate limit |
| **Action**  | Tool allowlist; argument validation; human approval for risky actions; spend limits      |
| **Output**  | Schema validation; moderation; PII scan; grounding / citation check; link allowlist; length |
| **Budget**  | Max tokens per request, per user per day, max agent steps (stops "denial of wallet")      |

When a guardrail blocks something: return a **helpful** message, **log** it, and track the **block rate** (too many blocks frustrate users; too few means weak checks).

## 8. Releasing changes safely
1. **Eval gate** in CI for every prompt or model change ([[Evaluation Basics]]).
2. **Shadow test**: run the new version on real traffic in the background, compare, don't show users.
3. **Canary**: 5% of traffic → watch dashboards → 100%.
4. **A/B test** for product metrics (resolution rate, 👍 rate).
5. **Instant rollback**: prompt and model ID are config, not hard-coded.
6. **Model upgrades are releases too**: a new model version can change behaviour with the same prompt.

## 9. Interview questions
Try to answer first, then click to open.

> [!question]- What do you log for each LLM request?
> A trace ID, user/tenant/feature, prompt version and model, input, output and cache tokens, TTFT and total latency, stop_reason, tool calls with inputs and results, retrieved document IDs and scores, errors and retries, cost, and user feedback, with PII masked.

> [!question]- How do you reduce LLM costs?
> Measure first per feature. Then: prompt caching for repeated prefixes, the Batch API for anything not real-time, routing easy requests to smaller models, trimming context and history, fewer RAG chunks via reranking, shorter outputs, and per-user budgets. Check quality with evals after each change and track cost per completed task.

> [!question]- How does prompt caching work and how do you make it effective?
> The provider stores the processed prefix of a prompt and reuses it when later requests start with exactly the same tokens. Reads cost a small fraction of normal input. Put stable content first, keep anything that changes (timestamps, IDs) after the cached part, and check cache read tokens in the usage data.

> [!question]- What happens when your LLM provider goes down?
> Retries with backoff for blips, timeouts, then a fallback model or region, possibly a second provider tested on the same evals, a circuit breaker, queues for async work, and a graceful degraded experience for users. Tool calls are idempotent so retries don't double actions.

> [!question]- What is model routing?
> Sending each request to the cheapest model that handles it well, by rules, a small classifier, or a cascade that escalates when validation fails. Validate every route with evals and measure cost per task.

> [!question]- What guardrails do you put in production?
> Input: length limits, injection detection, PII redaction, rate limits. Actions: tool allowlists, argument validation, human approval. Output: schema validation, moderation, PII scans, grounding and link checks. Plus token and step budgets per user and request.

## 10. Quick revision
- **Trace** every request: spans for each model, tool and retrieval step
- **Log**: prompt version, model, tokens, cache, TTFT, stop_reason, tools, docs, cost, feedback
- **Dashboards**: cost per feature/tenant, p95 latency, errors, cache hit rate, 👎 rate
- **Caching**: stable prefix first; write 1.25×, read ~0.1× → huge savings
- **Batch API**: ~50% off for non-urgent work
- **Routing**: small model for easy requests, escalate the hard ones
- **Reliability**: retries, timeouts, fallbacks, circuit breaker, queues, graceful degradation
- **Guardrails**: input → action → output → budget, all in code
- **Release**: eval gate → shadow → canary → rollback

# References
- [Prompt caching (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Batch processing (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [OpenTelemetry semantic conventions for GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Langfuse docs (LLM observability)](https://langfuse.com/docs)
