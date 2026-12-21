2026-12-22 19:00

Status: [[needs-review]]

Tags: [[AI Engineering]]


# AI Product Design

**One line:** An AI feature is **probabilistic**: sometimes slow, sometimes wrong. Good AI product design makes it **feel fast**, shows **why** to trust an answer, admits **"I don't know"**, learns from **user feedback**, and puts a **human in charge** of risky actions.

Builds on [[Calling LLM APIs]] (streaming), [[RAG]] (sources), [[Evaluation Basics]] and [[LLM Security]].

## 1. Streaming UX
Waiting 8 seconds on a blank screen feels broken. Showing words after 0.5 seconds feels fast, **even if the total time is the same** ([[Calling LLM APIs]] section 2).

**What good looks like**
| Moment                         | Show                                                              |
| ------------------------------ | ----------------------------------------------------------------- |
| Right after send               | Typing indicator within ~100 ms                                   |
| Tool or retrieval step running | **Status line**: "Searching HR policies...", "Checking order ORD-1042..." |
| Tokens arriving                | Stream text, render Markdown progressively (no flicker)           |
| Long answer                    | **Stop** button; user can scroll while it streams                 |
| Stream fails mid-way           | Keep the partial text, show "Something went wrong. Retry?"        |
| Done                           | Sources, feedback buttons, copy button appear                     |

**Targets to mention:** **TTFT under ~1 second** for chat; status updates for anything longer than ~2 seconds.

**When NOT to stream raw tokens**
- **Structured outputs** that must be validated before use (show a progress state, then the validated result).
- Content that must pass an **output guardrail** first (moderation, PII scan). You can stream a sentence at a time after it passes checks.

## 2. Showing sources
Users trust answers they can **check**.

```text
Fathers get 2 weeks of paid leave, to be taken within 6 months of the birth [1].
If you're adopting, the same rules apply [2].

Sources
[1] HR Leave Policy 2026 · section 4.2 · updated 3 Nov 2026    (hover shows the exact quote)
[2] HR Leave Policy 2026 · section 4.5
```

**Good practice**
- **Inline numbered citations** next to the claim, not just a list at the bottom.
- On hover or click: the **exact quoted text**, a link to the **page or section**, and the **last-updated date**.
- **Verify citations in code** before showing them ([[RAG]] section 9). A fake citation destroys trust faster than none.
- For numbers from tables or charts, link to the **page** in the PDF.
- Show **"based on 2 documents"** so users know the scope.

## 3. Handling "I don't know"
A confident wrong answer is the **worst** outcome. Make "I don't know" a **designed, helpful** state, not a failure.

**How to get it**
1. **Prompt**: "If the documents don't contain the answer, say so. Don't guess."
2. **Retrieval threshold**: if the best chunk's score is below X, don't even ask the LLM to answer.
3. **Validation**: no valid citations → treat it as "not found".
4. **Eval it**: include no-answer questions in the golden set ([[Evaluation Basics]]).

**Three answer states**

| State           | Example                                                                                  | UI                                         |
| --------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------ |
| **Confident**   | Full answer with citations                                                               | Normal answer + sources                    |
| **Partial**     | "The policy covers taxis (2,000 INR limit) [1] but doesn't mention ride-sharing apps."   | Answer + clear note on what's missing      |
| **Not found**   | "I couldn't find this in the HR policies."                                               | **Next step**: "Ask HR" button, search link, suggested related questions |

**Copy matters:** "I couldn't find this in the HR policies. You can ask HR directly →" beats "As an AI language model, I cannot...".

## 4. User feedback loops
Every user is a free tester. Collect signals and **close the loop** into evals.

**Signals**
| Explicit                                            | Implicit                                                    |
| --------------------------------------------------- | ----------------------------------------------------------- |
| 👍 / 👎 buttons                                       | Copied the answer (good sign)                               |
| Reason chips on 👎: "Wrong", "Outdated", "Didn't answer", "Too long" | Clicked **regenerate** (bad sign)                |
| Free-text comment                                   | **Edited** the AI draft before sending (how much changed?) |
| "Report a problem"                                  | Rephrased the same question right away                      |
|                                                     | Escalated to a human / abandoned the chat                   |

**The flywheel**
```mermaid
flowchart LR
    A["Users use the feature"] --> B["Feedback + traces<br/>(👎, edits, regenerate)"]
    B --> C["Review queue:<br/>sample and label failures"]
    C --> D["Add to golden set"]
    D --> E["Fix prompt / retrieval / model,<br/>check with evals"]
    E --> F["Release (canary)"]
    F --> A
```

**Rules**
- Link each 👎 to the **trace** (prompt version, docs retrieved), or you can't debug it ([[LLMOps - Observability, Cost and Reliability]]).
- Make feedback **one click**; reason chips are optional.
- Tell users when their feedback led to a fix: they'll give more.

## 5. Human review for risky actions
Match **how much autonomy** the AI gets to **how bad a mistake would be**.

| Risk tier              | Examples                                         | Design                                                 |
| ---------------------- | ------------------------------------------------ | ------------------------------------------------------ |
| **Read-only**          | Search docs, look up an order                    | Fully automatic                                        |
| **Low, reversible**    | Draft a reply, add a tag, create a draft ticket  | Automatic, with **undo**                               |
| **Medium**             | Send an email to a customer, update a CRM field  | **Show the exact action, user clicks Approve**         |
| **High**               | Refund > 5,000 INR, delete data, change permissions, payments | **Approval by an authorised person**, maybe two people, audit log |
| **Forbidden**          | Production DB writes, firing employees           | **No tool for it at all**                              |

**A good approval card**
```text
The assistant wants to:
  Refund 2,499 INR to Priya Sharma (order ORD-1042)
  Reason: item arrived damaged (photo attached in ticket #8812)
  Policy: Refunds under 5,000 INR for damaged items [refund-policy §3]

  [ Approve ]   [ Edit amount ]   [ Reject ]
```
- Show the **exact** action and parameters, the **reason**, and the **evidence**.
- Allow **edit** before approving.
- **Log** who approved what, and when.
- **Confidence-based review**: auto-approve high-confidence, low-risk cases; route the rest to a human queue.
- Watch for **rubber-stamping**: if reviewers approve 100% in 2 seconds, the review isn't real. Sample audits help.

## 6. Other design points worth mentioning
- **Set expectations**: say it's AI, what it can and can't do; suggest example questions on an empty screen.
- **Editable outputs**: drafts the user can change beat final answers they can't.
- **Consistent behaviour**: the same question shouldn't get wildly different answers; low variability builds trust.
- **Graceful failure**: if the model is down, fall back to normal search or a clear message.
- **Cost-aware features**: don't auto-run an expensive agent on every page load.
- **Privacy UI**: show what memory the assistant keeps; let users delete it ([[Context Engineering and Memory]]).
- **Accessibility**: streaming text should work with screen readers.

## 7. Example: designing a support copilot for human agents
- **Streaming draft reply** appears beside the ticket within 1 s, with status "Reading order history...".
- **Sources** under the draft: the policy sections and past tickets used.
- **"No policy found"** state suggests escalating to a team lead.
- Agent **edits and sends**; the edit distance is logged as feedback.
- **Refunds** above the limit show an approval card for a supervisor.
- Weekly: sample 👎 and heavily edited drafts → golden set → prompt fixes → eval gate → canary release.
- Metrics: **time to resolve a ticket**, % of drafts sent with few edits, CSAT, cost per ticket.

## 8. Interview questions
Try to answer first, then click to open.

> [!question]- How do you design the UX for a slow LLM feature?
> Stream tokens so the first words appear in about a second, show status lines for tool and retrieval steps, offer a stop button, keep partial output if the stream fails, and for structured results show progress and then the validated result.

> [!question]- Why and how do you show sources?
> So users can verify answers and trust them. Inline numbered citations next to each claim, the exact quote on hover, links to the section or page and the last-updated date, and only citations verified in code against the documents actually retrieved.

> [!question]- How do you handle questions the system can't answer?
> Make abstaining a designed state: instruct the model not to guess, skip answering when retrieval scores are low, treat answers without valid citations as not found, and show a helpful next step such as contacting a human. Include no-answer cases in the evals.

> [!question]- How do you use user feedback to improve the system?
> Capture explicit feedback (thumbs, reasons) and implicit signals (regenerate, edits, escalation), link each to its trace, review and label a sample regularly, add failures to the golden set, fix and verify with evals, and release with a canary.

> [!question]- When should a human approve an AI action?
> Based on risk: read-only actions run automatically, reversible low-risk ones run with undo, and anything sending, paying, deleting or changing permissions needs explicit approval with the exact action, reason and evidence shown. Some actions get no tool at all. Everything is logged.

## 9. Quick revision
- **Streaming**: TTFT ~1 s, status lines for tools, stop button, keep partial output
- **Sources**: inline citations, quote on hover, link + date, verified in code
- **"I don't know"**: prompt + score threshold + no-citation check; always give a next step
- **Feedback**: 👍/👎 + reasons + implicit signals → traces → golden set → fix → canary
- **Human review**: autonomy matches risk; approval card shows action, reason, evidence; audit log
- **Trust** = honest limits + checkable answers + human control

# References
- [People + AI Guidebook (Google PAIR)](https://pair.withgoogle.com/guidebook/)
- [Guidelines for Human-AI Interaction (Microsoft)](https://www.microsoft.com/en-us/research/project/guidelines-for-human-ai-interaction/)
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents)
