2026-12-22 18:30

Status: [[needs-review]]

Tags: [[AI Engineering]]


# Fine-tuning Concepts

**One line:** Fine-tuning = **continue training** a model on your own examples so its **weights change**. It teaches **behaviour** (format, style, a narrow skill) well, and is a poor way to add **knowledge** that changes.

Builds on [[How LLMs Work]] (pretraining → SFT → RLHF), [[Prompt Engineering]] and [[RAG]].

## 1. The ladder: try these in order
```mermaid
flowchart LR
    A["1. Better prompt"] --> B["2. Few-shot examples"]
    B --> C["3. RAG<br/>(missing knowledge)"]
    C --> D["4. Fine-tuning<br/>(behaviour, cost, speed)"]
```
Each step costs more to build and maintain. Move up **only** when evals show the step below isn't enough.

## 2. Which tool for which problem
| Problem                                                          | Best fix                     | Why                                              |
| ---------------------------------------------------------------- | ---------------------------- | ------------------------------------------------ |
| Model doesn't know our products / policies                       | **RAG**                      | Facts change; need sources and permissions       |
| Answers need to be up to date                                    | **RAG**                      | No retraining when docs change                   |
| Output format or tone is inconsistent                            | Prompt + few-shot, then **fine-tune** | Behaviour is what fine-tuning teaches   |
| A narrow task at **huge volume** (classify 10M tickets / month)  | **Fine-tune a small model**  | Cheaper and faster than a big model per call     |
| Very long prompts (50 examples) on every call                    | **Fine-tune**                | Bake the examples into the weights; shorter prompts |
| Need strict latency (e.g. < 200 ms)                              | **Fine-tune / distil small** | Small models are faster                          |
| Domain language (medical codes, legal shorthand)                 | Fine-tune (often + RAG)      | Learns the vocabulary and patterns               |
| Must run **on-premise / offline**                                | Fine-tune an open-weights model | You host it yourself                         |
| Model refuses or behaves badly on safety                         | **Not** fine-tuning by you   | Provider's job; adjust prompts and guardrails    |

**Interview line:** *"RAG for knowledge, fine-tuning for behaviour. And prompting first, because it's the cheapest to change."*

**When fine-tuning is a bad idea**
- Facts change weekly (you'd retrain all the time).
- You need citations or per-user permissions.
- You have only 20 examples, or messy ones.
- Prompting already passes your evals.
- A new base model comes out and you'd have to redo it (fine-tunes don't carry over).

## 3. Types of fine-tuning
| Type                               | What changes                               | Notes                                          |
| ---------------------------------- | ------------------------------------------ | ---------------------------------------------- |
| **Full fine-tuning**               | All the weights                            | Best quality, very expensive (big GPUs, big storage) |
| **PEFT** (parameter-efficient)     | A small number of extra weights            | LoRA, QLoRA: the common choice                 |
| **SFT** (supervised fine-tuning)   | Learns from input → ideal output pairs     | The usual "fine-tuning"                        |
| **Preference tuning** (RLHF, DPO)  | Learns which of two answers is better      | For tone, helpfulness, style ([[How LLMs Work]] section 7) |

**Where you can do it**
- **Hosted APIs**: some providers offer fine-tuning of their models (e.g. OpenAI). Availability differs by provider and model, so check: not every API, including Claude's standard API, offers it.
- **Open-weights models** (Llama, Mistral, Qwen, Gemma): fine-tune yourself with LoRA using libraries like Hugging Face PEFT, then host the model.

## 4. LoRA at a high level
**Problem:** a model has billions of weights. Updating all of them needs huge GPUs and a full copy of the model per customer.

**LoRA (Low-Rank Adaptation) idea:** **freeze** the original weights and learn a **small add-on** for each weight matrix.

```
New weights = W (frozen, original) + B × A (small, trained)

W: 4096 × 4096 = 16,777,216 numbers
A: 8 × 4096, B: 4096 × 8 (rank r = 8) = 65,536 numbers  → about 0.4% of W
```

**Analogy:** instead of rewriting a whole textbook, you add **sticky notes** to some pages. The book stays the same; the notes change how it's read.

**Why it's popular**
- Trains **far fewer** parameters (often under 1%) → cheaper GPUs, faster training.
- The adapter is **small** (megabytes): keep **one base model** and swap adapters per customer or task.
- Quality is often close to full fine-tuning for narrow tasks.
- **QLoRA**: the frozen base model is loaded in **4-bit** precision, so even big models fit on a single GPU.
- **Rank `r`** (e.g. 8, 16, 64): higher = more capacity to learn, more parameters.

## 5. The data it needs
**Format: pairs of input → ideal output**, usually chat-style JSONL:
```json
{"messages": [
  {"role": "system", "content": "Classify the support ticket. Reply with JSON."},
  {"role": "user", "content": "App crashes when I upload a 2 GB file"},
  {"role": "assistant", "content": "{\"category\": \"bug\", \"priority\": \"high\"}"}
]}
```

**How much**
- **Hundreds to a few thousand** high-quality examples for a narrow task.
- **Quality beats quantity**: 500 clean, consistent examples beat 50,000 noisy ones. The model learns your mistakes too.

**Checklist**
1. **Consistent**: same input → same style of output; labelling rules written down.
2. **Diverse**: cover edge cases, not 1,000 copies of the easy case.
3. **Real**: from production data (with PII removed, [[LLM Security]]).
4. **Split**: train / validation / test; **never** test on training examples.
5. **Baseline first**: measure the prompted model on the test set, so you can **prove** the fine-tune helps.
6. **Labels**: often a strong model drafts them and humans review a sample.

**Risks**
- **Overfitting**: perfect on training data, worse on new data.
- **Catastrophic forgetting**: gets worse at general things it used to do well.
- **Safety regressions**: fine-tuning can weaken safety behaviour. Test for it.
- **Maintenance**: new data, new base model → retrain and re-evaluate.

## 6. Distillation into smaller models
**Distillation** = a big **teacher** model generates answers; a small **student** model is trained on them, learning to imitate the teacher on **your** task.

```mermaid
flowchart LR
    D["20,000 real tickets<br/>(no labels)"] --> T["Teacher: big model<br/>labels each ticket"]
    T --> C["Clean + human spot-check"]
    C --> S["Fine-tune small student<br/>(e.g. 8B open model with LoRA)"]
    S --> E["Evaluate vs teacher<br/>on a held-out set"]
```

**Example result (illustrative)**

| Model                         | Accuracy on test set | Cost / 1M tickets | Latency |
| ----------------------------- | -------------------- | ----------------- | ------- |
| Big model with prompt (teacher) | 95%                | ~$8,000           | 2 s     |
| Small model, prompt only      | 81%                  | ~$400             | 0.3 s   |
| **Small model, distilled**    | **93%**              | ~$400             | 0.3 s   |

Almost teacher quality at a small fraction of the cost and latency, **for this one task**.

**Watch out**
- Check the provider's **terms**: some forbid using their outputs to train competing models.
- The student is only as good as the teacher's labels on **your** data; review a sample.
- It is narrow: great at ticket classification, not a general assistant.

## 7. Interview questions
Try to answer first, then click to open.

> [!question]- When does fine-tuning beat prompting or RAG?
> When the problem is behaviour, not knowledge: a consistent format or tone that prompting can't hold, a narrow task at very high volume where a small fine-tuned model is much cheaper and faster, long few-shot prompts you want to remove, strict latency, or on-premise hosting. For changing facts, citations or permissions, RAG is better.

> [!question]- Explain LoRA simply.
> The original weights are frozen, and for some weight matrices we learn a small low-rank update, two thin matrices whose product is added to the original. That trains well under 1% of the parameters, so it's cheap, and the adapter is small enough to swap per task or customer. QLoRA also loads the base model in 4-bit to save memory.

> [!question]- What data do you need for fine-tuning?
> Hundreds to a few thousand high-quality, consistent input-to-output examples from real data, diverse and including edge cases, with PII removed, split into train, validation and test sets, plus a baseline measurement of the prompted model to compare against.

> [!question]- What is distillation?
> Using a large teacher model to generate outputs on your task, then training a small student model on them. You get close to teacher quality on that task at a fraction of the cost and latency. Check the provider's terms and review the labels.

> [!question]- A client wants to fine-tune so the bot knows their product catalogue. What do you say?
> That's knowledge, which changes, so RAG is the better first choice: the catalogue updates without retraining, answers can cite sources, and permissions can be enforced. Fine-tuning would make sense later if we need a specific style or a cheaper small model at high volume.

> [!question]- What are the risks of fine-tuning?
> Overfitting, forgetting general abilities, weaker safety behaviour, cost of data preparation, and maintenance: every new base model or data change means retraining and re-evaluating.

## 8. Quick revision
- **Fine-tuning** = change the weights with your examples
- **Ladder**: prompt → few-shot → RAG → fine-tune
- **RAG for knowledge, fine-tuning for behaviour**, cost and speed
- **SFT** = input → ideal output; **DPO / RLHF** = preferences
- **LoRA** = frozen weights + small trained add-on (B × A); <1% of parameters; swap adapters
- **QLoRA** = LoRA on a 4-bit base model
- **Data**: hundreds to thousands of clean, consistent, diverse examples; train/test split; baseline first
- **Distillation**: big teacher labels → small student learns → cheap and fast for one task

# References
- [LoRA: Low-Rank Adaptation of Large Language Models (paper)](https://arxiv.org/abs/2106.09685)
- [QLoRA (paper)](https://arxiv.org/abs/2305.14314)
- [Hugging Face PEFT docs](https://huggingface.co/docs/peft/index)
- [Fine-tuning guide (OpenAI)](https://platform.openai.com/docs/guides/fine-tuning)
- [Distilling the Knowledge in a Neural Network (Hinton et al.)](https://arxiv.org/abs/1503.02531)
