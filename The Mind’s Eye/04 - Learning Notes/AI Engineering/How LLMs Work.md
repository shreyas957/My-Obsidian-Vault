2026-12-17 20:45

Status: [[complete]]

Tags: [[AI Engineering]]


# How LLMs Work

**One line:** An LLM is a next-token predictor. It reads tokens, predicts the next one, adds it to the text, and repeats.

```mermaid
flowchart LR
    A["Prompt text"] --> B["Tokenizer<br/>text to token IDs"]
    B --> C["LLM"]
    C --> D["Probability for<br/>every possible token"]
    D --> E["Pick one<br/>(temperature, top-p)"]
    E -->|"append and repeat"| C
    E -->|"stop token or max tokens"| F["Final text"]
```

## 1. Tokens and tokenization
- **Token** = a chunk of text: a word, part of a word, or punctuation. Models see token IDs (numbers), not letters.
- Example: `unbelievable` might become `un` + `believ` + `able`. The exact split depends on the model's tokenizer.
- Rule of thumb for English: **1 token ≈ 4 characters ≈ 0.75 words**, so 1000 tokens ≈ 750 words.
- Code and many non-English languages often need more tokens for the same content.

**Why it matters**
- Cost: APIs bill per token, and output tokens usually cost more than input.
- Speed: output is generated one token at a time, so long answers are slow.
- Odd mistakes: counting the r's in "strawberry" is hard because the model sees chunks, not letters.

## 2. Context window
- The maximum number of tokens the model can handle in one request: **system prompt + chat history + documents + output**.
- Think of it as a **desk**: the model can only use what is on the desk right now.
- The model itself is **stateless**. Chat "memory" is the app sending the old messages again each time.
- Bigger is not always better: more cost, more latency, and facts buried in the middle can be missed (**lost in the middle**).
- When it gets full: drop old messages, summarise them, or retrieve only the relevant parts (RAG).

## 3. Next-token prediction
Prompt: `The cat sat on the ...`

The model gives each token a raw score (**logit**). **Softmax** turns the scores into probabilities. Then one token is picked (**sampling**).

| Token | Probability |
| ----- | ----------- |
| mat   | 66%         |
| sofa  | 24%         |
| floor | 9%          |
| moon  | 1%          |

- It predicts what is **likely**, not what is **true**. Most LLM behaviour follows from this.

## 4. Temperature and top-p
Both control **how** the token is picked. They do not change what the model knows.

**Temperature** changes the shape of the probabilities. Same example:

| Token | T = 0.5 (focused) | T = 1 (normal) | T = 2 (random) |
| ----- | ----------------- | -------------- | -------------- |
| mat   | 87%               | 66%            | 47%            |
| sofa  | 12%               | 24%            | 29%            |
| floor | 2%                | 9%             | 17%            |
| moon  | ~0%               | 1%             | 6%             |

**Top-p** cuts off the unlikely tail. It keeps the smallest set of top tokens whose total reaches `p`.
- At T = 1 with `top_p = 0.8`: mat (66%) + sofa (24%) = 90%, so only these two stay.

| Task                           | Temperature    |
| ------------------------------ | -------------- |
| Extraction, classification     | Low (0 to 0.3) |
| Chat, general writing          | Medium         |
| Brainstorming, creative writing | High           |

- Usually tune **one of them, not both**.
- Temperature 0 = always take the top token. It is **mostly** repeatable, but not guaranteed identical, and **not** guaranteed correct.
- Some newer reasoning models do not let you change these settings, so check the API docs.

## 5. Training cutoff
- The date where the training data ends. The model does not know later events by itself.
- Fix: put fresh information in the context, using **RAG**, **web search** or **tools**.
- **Cutoff vs context window**: cutoff = what it learned in training (long-term memory). Context window = what it can see now (the desk).

## 6. Why models hallucinate
**Hallucination** = a fluent, confident answer that is wrong or made up.

**Causes**
1. It is trained to predict likely text, and has no built-in fact check.
2. The fact is rare, missing, or newer than the cutoff.
3. Training and benchmarks often reward guessing over saying "I don't know".
4. The prompt is vague, or has missing or wrong context.

**How to reduce it** (you cannot remove it fully)
1. Ground it: give source documents (RAG) and ask for citations.
2. Allow "I don't know" in the prompt.
3. Use tools for maths, live data and database lookups.
4. Verify: validate outputs, run evals, add human review for risky cases.

## 7. Pretraining vs fine-tuning vs RLHF

```mermaid
flowchart LR
    A["Random weights"] -->|"Pretraining<br/>huge text data"| B["Base model<br/>completes text"]
    B -->|"Fine-tuning (SFT)<br/>example answers"| C["Instruct model<br/>follows instructions"]
    C -->|"RLHF<br/>human preferences"| D["Chat assistant<br/>helpful and safer"]
```

|             | Pretraining                  | Fine-tuning (SFT)              | RLHF                                        |
| ----------- | ---------------------------- | ------------------------------ | ------------------------------------------- |
| Data        | Huge web, books, code        | Smaller set of prompt + answer | Humans rank answers (A better than B)       |
| Teaches     | Language, facts, patterns    | Task, format, style            | Which answers people prefer                 |
| Cost        | Very high                    | Much lower                     | Medium, needs human feedback                |
| **Analogy** | Reading the whole library    | On-the-job training            | Feedback from a manager                     |

- **RLHF** = Reinforcement Learning from Human Feedback. Rankings train a **reward model**, which then scores the LLM's answers so it learns to give better ones.
- **DPO** is a simpler alternative: it learns from the rankings directly, with no separate reward model.
- RLHF side effect: **sycophancy**, where the model agrees with the user too easily.

**Prompt, RAG or fine-tune?** (common FDE question)
1. Start with **prompting**: cheapest and fastest.
2. Model is missing **knowledge** → **RAG**.
3. Model is wrong in **behaviour** (format, tone, narrow task) → **fine-tuning**.

## 8. Interview questions
Try to answer first, then click to open.

> [!question]- Explain how an LLM works in 30 seconds.
> Text is split into tokens. The model gives a probability for every possible next token, one is sampled, it is added to the input, and the loop repeats until a stop token. It learned these probabilities from huge text data, then was tuned to follow instructions and match human preferences.

> [!question]- Does temperature 0 stop hallucinations?
> No. It only makes the model pick its most likely token. If the most likely answer is wrong, you get the same wrong answer more consistently.

> [!question]- How does ChatGPT remember my earlier messages?
> The model is stateless. The app sends the earlier messages again in the context window. Long-term memory features store notes outside the model and add them to the prompt.

> [!question]- A client wants a bot that answers from their internal docs. Fine-tune or RAG?
> RAG first. Docs change often, answers need citations, and access can be controlled per user. Fine-tuning is better for behaviour and is unreliable for adding facts. I would add it only if format or tone is still wrong after prompting.

> [!question]- The context window is huge. Why not send all the documents every time?
> Cost and latency grow with tokens, and accuracy can drop when the key fact is buried in noise. Send only what is relevant.

> [!question]- The bot gave a customer a wrong answer. How do you debug it?
> Check the exact prompt and context that was sent. If the right fact was **missing**, fix retrieval or data. If it was **present** but ignored, fix the prompt, reduce noise, or try another model. Then add the case to the eval set so it does not come back.

## 9. Quick revision
- **Token**: chunk of text, about 4 characters
- **Context window**: the desk, what it sees now
- **Cutoff**: where its learned knowledge ends
- **Temperature**: how random the pick is
- **Top-p**: how many candidates stay
- **Hallucination**: likely is not the same as true
- **Pretraining → SFT → RLHF**: knows → follows → preferred

# References
- [Deep Dive into LLMs like ChatGPT (Andrej Karpathy, video)](https://www.youtube.com/watch?v=7xTGNNLPyMI)
- [OpenAI Tokenizer (try splitting text)](https://platform.openai.com/tokenizer)
- [Lost in the Middle (paper)](https://arxiv.org/abs/2307.03172)
- [Why Language Models Hallucinate (paper)](https://arxiv.org/abs/2509.04664)
- [InstructGPT: SFT + RLHF (paper)](https://arxiv.org/abs/2203.02155)
