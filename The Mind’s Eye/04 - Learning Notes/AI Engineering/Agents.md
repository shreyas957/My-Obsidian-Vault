2026-12-22 16:00

Status: [[needs-review]]

Tags: [[AI Engineering]]


# Agents

**One line:** An **agent** is an LLM running **in a loop**: it picks a tool, your code runs it, the model reads the result and picks the next step, until the goal is done. The **model decides the path**, not your code.

Builds on [[Tool Use]], [[RAG]] and [[Context Engineering and Memory]].

## 1. The agent loop
```mermaid
flowchart LR
    G["Goal from user"] --> M["Model thinks:<br/>what next?"]
    M -->|"tool_use"| T["Your code runs the tool"]
    T --> R["Tool result added<br/>to context"]
    R --> M
    M -->|"end_turn: goal done"| D["Final answer"]
    M -->|"stuck or risky"| H["Ask the human"]
```

It is the [[Tool Use]] loop, run for **many** rounds on an **open-ended** goal:
```text
while not done:
    response = model(context, tools)
    if response.stop_reason == "end_turn": done
    else: run each tool_use, append the tool_results to the context
    check stopping conditions (section 5)
```

**Example trace: "Why did customer C-77's payment fail yesterday?"**
```text
1. Model → search_customer("C-77")         → account active, card ending 4242
2. Model → get_payments("C-77", "yesterday") → payment P-901 failed, code "card_declined"
3. Model → get_gateway_log("P-901")         → "insufficient_funds" from the bank
4. Model → end_turn: "The payment failed because the bank reported insufficient funds
           on the card ending 4242. Nothing is wrong on our side. Suggest the customer
           retries or uses another card."
```
Nobody wrote "first search, then payments, then logs". The model chose each step **based on what it found**.

## 2. Workflows vs agents
Not everything needs an agent. Anthropic's "Building effective agents" splits LLM systems into:

| Type         | Who decides the steps        | Example                                          |
| ------------ | ---------------------------- | ------------------------------------------------ |
| Single call  | Nothing to decide            | Classify a ticket                                |
| **Workflow** | **Your code** (fixed steps)  | Extract invoice → validate → save → email summary |
| **Agent**    | **The model** (dynamic)      | Investigate a failed payment across 3 systems    |

**Common workflow patterns (no agent needed)**

| Pattern              | How it works                                                 | Example                                   |
| -------------------- | ------------------------------------------------------------ | ----------------------------------------- |
| Prompt chaining      | Step 1's output feeds step 2                                 | Outline → draft → translate               |
| Routing              | A classifier sends input to the right handler or model       | Billing vs tech vs sales tickets          |
| Parallelisation      | Run sub-tasks at the same time, combine                      | Check a contract for 5 risk types at once |
| Orchestrator-workers | One LLM splits the task, workers do the parts                | Change code across many files             |
| Evaluator-optimiser  | One LLM writes, another critiques, loop until good           | Draft a reply, check it against policy    |

## 3. When does an agent beat a fixed pipeline?
| Use an **agent** when...                                  | Use a **workflow** when...                          |
| --------------------------------------------------------- | --------------------------------------------------- |
| You **can't know the steps** in advance                   | The steps are **known and fixed**                   |
| The next step **depends on what was found**               | Every input goes through the same path              |
| The number of steps varies (2 or 20)                      | Predictable latency and cost are required           |
| Errors can be **caught and fixed** (tests, review, undo)  | Errors are costly and hard to undo                  |
| The value of the outcome justifies more tokens            | High volume, low value per item                     |

**Examples**
- **Invoice extraction for 50,000 PDFs** → workflow (same steps every time, cheap, predictable).
- **"Find out why our nightly job failed and propose a fix"** → agent (read logs, check configs, look at recent commits: unknown path).
- **Support bot answering from docs** → usually a workflow (RAG); becomes agentic when it also checks orders, refunds and accounts as needed.

**Interview line:** *"Start with the simplest thing that works: a single call, then a workflow. Use an agent only when the path truly can't be fixed in advance, because agents cost more, are slower and are harder to test."*

## 4. Planning
How the model works out **what to do** before (or while) doing it.

| Approach            | How                                                                         | Good for                            |
| ------------------- | --------------------------------------------------------------------------- | ----------------------------------- |
| **ReAct**           | Reason → Act → Observe, one step at a time                                  | Exploring, debugging, research      |
| Plan-then-execute   | Write the full plan first, then run the steps                               | Tasks with a clear structure        |
| Re-planning         | Plan, run, **update the plan** when results surprise you                    | Long tasks (the realistic default)  |
| To-do list in context | The agent keeps a checklist and ticks items off                          | Long tasks; keeps it on track       |

**Example plan the model writes**
```text
Goal: migrate the 'orders' service from Java 17 to Java 21.
Plan:
1. Read the build file and list dependencies.        [done]
2. Check which dependencies support Java 21.         [done: 2 need upgrades]
3. Upgrade those 2 dependencies, run the tests.      [in progress]
4. Fix compile errors, rerun the tests.
5. Summarise the changes for review.
```

Modern reasoning models plan well **inside their thinking**. You mostly provide **clear goals, good tools, and a place to keep notes** (a to-do list or memory file) for long tasks.

## 5. Stopping conditions
Without limits, an agent can loop forever, burn money or do something harmful. **Always** add several:

| Condition                     | Example                                                       |
| ----------------------------- | ------------------------------------------------------------- |
| **Task done**                 | Model returns `end_turn` with no more tool calls              |
| **Max iterations**            | Stop after 15 tool rounds                                     |
| **Budget**                    | Stop at 200k tokens, $2, or 5 minutes                         |
| **No progress**               | Same tool with the same input 3 times in a row                |
| **Too many errors**           | 3 tool errors in a row → stop and report                      |
| **Needs a human**             | Risky action (refund, delete, email) → pause for approval     |
| **Success check**             | Tests pass / validator says the output is complete            |

```text
for step in 1..MAX_STEPS:
    response = call_model(context)
    if response.stop_reason == "end_turn": return response
    if cost_so_far > BUDGET: return "Stopped: budget reached. Here's what I found so far..."
    if repeated_same_call(3): return "Stopped: not making progress."
    for call in response.tool_calls:
        if is_risky(call) and not approved_by_human(call): return "Waiting for approval"
        context.add(run_tool(call))
return "Stopped: step limit reached."
```

**Always return a useful partial result** when you stop early, never just an error.

## 6. Agentic RAG
**Classic RAG:** your code always runs **one search** with the user's question, then the model answers ([[RAG]]).
**Agentic RAG:** search is a **tool**. The **model decides** what to search, how many times, and when it has enough.

**Tools you give it**
```text
search_docs(query, filters)  → top 5 chunks with ids and titles
read_document(doc_id)        → full text of one document
list_sources()               → which collections exist (HR, IT, Finance...)
```

**Example: "Can I expense a laptop bought during my parental leave?"** (needs 2 policies)
```text
1. search_docs("expense policy laptop purchase")      → finance-3.1: laptops need manager approval
2. search_docs("expenses during parental leave")      → hr-4.7: expenses allowed if pre-approved
3. read_document("finance-3.1")                       → limit: up to 80,000 INR
4. Answer: "Yes, if your manager pre-approves it, up to 80,000 INR [finance-3.1][hr-4.7]."
```
Classic RAG would have searched once with the whole question and probably found only one of the two policies.

| Classic RAG                              | Agentic RAG                                              |
| ---------------------------------------- | -------------------------------------------------------- |
| One fixed search                         | Model plans several searches                             |
| Fast, cheap, predictable                 | Slower, more tokens                                      |
| Fails on multi-part questions            | Handles multi-hop questions ("compare", "both", "and")   |
| Can't tell when results are poor         | Notices weak results and rephrases                       |
| **Default for simple Q&A**               | **Use for research-style questions**                     |

Access control still happens **inside** the `search_docs` tool, in code.

## 7. Multi-agent setups (high level)
Several agents, each with its own prompt, tools and context, working together.

```mermaid
flowchart TD
    U["User: research question"] --> O["Orchestrator agent<br/>plans, splits the work"]
    O --> A["Sub-agent 1<br/>searches internal docs"]
    O --> B["Sub-agent 2<br/>searches the web"]
    O --> C["Sub-agent 3<br/>queries the database"]
    A --> O
    B --> O
    C --> O
    O --> F["Combined answer"]
```

**Why use several agents**
- **Parallel work**: 3 searches at once instead of one after another.
- **Context isolation**: each sub-agent reads lots of material but returns only a **short summary**, so the orchestrator's context stays clean.
- **Specialisation**: different prompts, tools or even cheaper models per role.

**Costs and risks**
- **Many more tokens**: every agent has its own context. Anthropic reported its multi-agent research system used roughly 15× the tokens of a normal chat.
- **Coordination errors**: duplicated work, missed parts, conflicting answers.
- **Harder to debug**: you need tracing across agents ([[LLMOps - Observability, Cost and Reliability]]).

**Use it** for broad, parallelisable tasks (research, large code changes). **Don't** for simple or tightly connected tasks; a single agent is easier.

**Common shapes**
- **Orchestrator → workers** (above): most common.
- **Handoffs**: a triage agent passes the user to a billing agent or tech agent.
- **Writer + reviewer**: one creates, one checks (evaluator-optimiser).

## 8. Making agents reliable
1. **Good tools** matter more than clever prompts: clear names, descriptions, small focused results ([[Tool Use]] section 3).
2. **Least privilege**: only the tools the task needs; read-only where possible.
3. **Human-in-the-loop** for risky actions ([[AI Product Design]]).
4. **Trace every step**: model calls, tool calls, inputs, outputs, cost.
5. **Evaluate agents** on: task success rate, steps taken, cost and time per task, safety violations. Use a golden set of tasks with checkable outcomes ([[Evaluation Basics]]).
6. **Treat tool results as untrusted**: a web page or document can contain injected instructions ([[LLM Security]]).

**Frameworks (name-drop level):** LangGraph, OpenAI Agents SDK, Claude Agent SDK, Anthropic's Managed Agents, plus Java options. They all wrap the same loop. Knowing the loop matters more than the framework.

## 9. Interview questions
Try to answer first, then click to open.

> [!question]- What is an AI agent?
> An LLM in a loop with tools: it chooses an action, my code runs it, the result goes back into the context, and the model chooses the next action until the goal is met or a stopping condition triggers. Unlike a workflow, the model decides the path.

> [!question]- When would you NOT use an agent?
> When the steps are known in advance, volume is high, latency and cost must be predictable, or mistakes are expensive and hard to undo. A single call or a fixed workflow is cheaper, faster and easier to test.

> [!question]- How do you stop an agent from running forever?
> Several limits at once: max iterations, a token/cost/time budget, detecting repeated identical calls, an error limit, and a success check. When a limit triggers, it returns a useful partial result. Risky actions pause for human approval.

> [!question]- What is agentic RAG?
> Search becomes a tool, and the model decides what to search, how many times, and when it has enough evidence. It handles multi-part questions that one fixed search would miss, at the cost of more latency and tokens.

> [!question]- Why use multiple agents?
> To run independent sub-tasks in parallel, keep each context small by having sub-agents return summaries, and specialise prompts or models per role. The trade-off is many more tokens and harder coordination and debugging.

> [!question]- How do you evaluate an agent?
> A golden set of tasks with checkable outcomes. Measure task success rate, number of steps, cost and time per task, and safety violations, and read traces of failures to see which step went wrong.

> [!question]- Explain ReAct.
> Reason, act, observe: the model reasons about the next step, calls a tool, reads the result, and repeats. It adapts to what it finds instead of following a fixed plan.

## 10. Quick revision
- **Agent** = LLM + tools + loop; the **model** picks the path
- **Workflow** = fixed steps in code; prefer it when steps are known
- **Agent wins** when steps are unknown, depend on results, errors are recoverable
- **Planning**: ReAct, plan-then-execute, re-plan, to-do list
- **Stop**: done, max steps, budget, no progress, errors, human approval
- **Agentic RAG**: search is a tool; multi-hop questions
- **Multi-agent**: orchestrator + workers; parallel and clean contexts, but many more tokens

# References
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents)
- [How we built our multi-agent research system (Anthropic)](https://www.anthropic.com/engineering/multi-agent-research-system)
- [ReAct: Synergizing Reasoning and Acting (paper)](https://arxiv.org/abs/2210.03629)
- [Writing effective tools for agents (Anthropic)](https://www.anthropic.com/engineering/writing-tools-for-agents)
