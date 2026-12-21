2026-12-22 15:00

Status: [[needs-review]]

Tags: [[AI Engineering]]


# RAG (Retrieval-Augmented Generation)

**One line:** Before the model answers, **search your own documents** for the relevant parts and **paste them into the prompt**, so it answers from **your** data, with sources, instead of from memory.

Builds on [[Embeddings and Vector Similarity]], [[Classic Information Retrieval]], [[Prompt Engineering]] and [[Evaluation Basics]].

**Analogy:** an **open-book exam**. The model is a smart student; RAG is the librarian who fetches the right pages before each question.

## 1. Why RAG
| Problem with a plain LLM                    | How RAG fixes it                                  |
| ------------------------------------------- | ------------------------------------------------- |
| Doesn't know your private data (wikis, contracts, tickets) | Retrieves it at question time        |
| Training cutoff: doesn't know recent changes | Index updates in minutes, no retraining           |
| Hallucinates when unsure                    | Answers grounded in retrieved text                |
| Can't show where an answer came from        | Cites the source chunks                           |
| Everyone sees the same knowledge            | Retrieval can filter by the user's permissions    |

**RAG vs fine-tuning (common question):** RAG for **knowledge** (facts that change, need sources). Fine-tuning for **behaviour** (format, tone, narrow skills). See [[Fine-tuning Concepts]].

## 2. The two pipelines

```mermaid
flowchart LR
    subgraph Ingest["Ingestion (offline, when docs change)"]
        A["Load docs<br/>PDF, wiki, tickets"] --> B["Clean + extract text"]
        B --> C["Chunk"]
        C --> D["Embed each chunk"]
        D --> E["Store: vector + text<br/>+ metadata + ACL"]
        C --> F["BM25 keyword index"]
    end
    subgraph Query["Query (online, every question)"]
        Q["User question"] --> R["Rewrite query<br/>using chat history"]
        R --> V["Vector search top 50"]
        R --> K["Keyword search top 50"]
        V --> M["Merge (RRF)"]
        K --> M
        M --> RR["Rerank, keep top 5"]
        RR --> P["Prompt: docs + question"]
        P --> L["LLM answer<br/>with citations"]
    end
    E --> V
    F --> K
```

Each section below is one box in this diagram.

## 3. Ingestion: loading and cleaning
- **Loaders**: PDF (text layer, or [[Multimodal Input]] for scans), HTML, Confluence, SharePoint, Google Drive, databases, tickets.
- **Clean**: remove headers and footers repeated on every page, navigation menus, cookie banners, duplicate pages.
- **Keep structure**: headings, lists, tables. Convert tables to Markdown or text rows, not a jumble of numbers.
- **Metadata on every chunk** (you'll need it later):

```json
{
  "chunk_id": "hr-policy-2026#s4.2-c1",
  "doc_title": "HR Leave Policy 2026",
  "section": "4.2 Parental leave",
  "source_url": "https://wiki.acme.com/hr/leave#4.2",
  "updated_at": "2026-11-03",
  "allowed_groups": ["employees-india"],
  "doc_version": 7
}
```

**Garbage in, garbage out:** most bad RAG answers come from bad ingestion (broken tables, missing pages, stale versions), not from the LLM.

## 4. Chunking
**Why chunk?** Whole documents are too big to embed well and too expensive to put in the prompt. One embedding for a 50-page PDF blurs every topic together.

**Goal:** each chunk should be **one self-contained idea**: big enough to make sense alone, small enough to be specific.

| Strategy                    | How                                                             | Good for                           |
| --------------------------- | --------------------------------------------------------------- | ---------------------------------- |
| Fixed size + overlap        | Every ~500 tokens, 50 to 100 token overlap                      | Quick start, plain text            |
| Recursive                   | Split by sections, then paragraphs, then sentences, until small enough | Most documents (good default) |
| Structure-aware             | Split on headings, keep tables and code blocks whole            | Docs, wikis, manuals, contracts    |
| Semantic                    | Split where the topic changes (embedding similarity drops)      | Long unstructured text             |
| Parent-child (small-to-big) | Search small chunks, but send the bigger parent section to the LLM | Precise search + full context   |

**Bad vs good chunk**
```text
❌ chunk 1: "...employees are entitled to 26 weeks of"
   chunk 2: "paid leave. Fathers receive 2 weeks..."
   (the number and its meaning are split apart)

✅ "[HR Leave Policy 2026 > 4.2 Parental leave] Mothers are entitled to 26 weeks of paid leave.
    Fathers receive 2 weeks of paid leave, to be taken within 6 months of the birth."
```

**Rules of thumb**
- **200 to 800 tokens** per chunk, **10 to 20% overlap**. Tune with evals, don't guess.
- **Never split** a table, a code block or a numbered procedure in the middle.
- **Add the title and section path** to each chunk's text before embedding ("HR Leave Policy > Parental leave"). A chunk saying "This applies to all of them" means nothing on its own.
- **Contextual retrieval** (an Anthropic technique): use an LLM to write a 1 to 2 sentence note on where the chunk sits in its document, and prepend it before embedding and BM25 indexing. Anthropic reported this cut failed retrievals by **49%**, and by **67%** with reranking added.

## 5. Embeddings and vector stores
- Embed every chunk with **one** embedding model, and embed queries with the **same** model ([[Embeddings and Vector Similarity]] section 5).
- Store: `chunk text + vector + metadata`.
- **Metadata filters** narrow the search **before** similarity: by product, language, date, region, **permissions**.

```sql
-- pgvector: top 50 chunks for this user, current versions only, allowed groups only
SELECT chunk_id, content, 1 - (embedding <=> :q) AS score
FROM chunks
WHERE allowed_groups && :user_groups        -- access control (section 10)
  AND is_latest = true
ORDER BY embedding <=> :q
LIMIT 50;
```

| Vector store options               | When                                                        |
| ---------------------------------- | ----------------------------------------------------------- |
| **pgvector** (PostgreSQL)          | Already on Postgres, up to millions of chunks, want SQL + joins |
| Elasticsearch / OpenSearch         | Strong keyword search + vectors in one place                |
| Pinecone, Qdrant, Weaviate, Milvus | Very large scale, managed service, advanced vector features |

## 6. Query transformation
Users ask messy questions. Fix the query **before** searching.

- **Condense with chat history** (most important):
  - Turn 1: "What's the parental leave policy?" Turn 2: "**And for fathers?**"
  - Searching "And for fathers?" finds nothing. Rewrite it to **"parental leave policy for fathers"** first (one small LLM call).
- **Multi-query**: generate 3 versions of the question, search all, merge results. Helps with vague questions.
- **Decompose**: "Compare the 2025 and 2026 leave policies" → two searches.
- **HyDE**: ask the LLM to write a draft answer, then embed that (answers look more like documents than questions do).

## 7. Hybrid search
Combine **vector search** (meaning) with **BM25 keyword search** (exact terms), because each misses what the other catches ([[Classic Information Retrieval]] section 3).

**Merging two ranked lists: Reciprocal Rank Fusion (RRF)**
```
RRF score(doc) = Σ over each list:  1 / (k + rank in that list)       k is usually 60
```

| Doc | BM25 rank | Vector rank | RRF score                 | Final |
| --- | --------- | ----------- | ------------------------- | ----- |
| A   | 1         | 2           | 1/61 + 1/62 = **0.0325**  | 1st   |
| C   | 3         | 1           | 1/63 + 1/61 = **0.0323**  | 2nd   |
| B   | 2         | –           | 1/62 = 0.0161             | 3rd   |
| D   | –         | 3           | 1/63 = 0.0159             | 4th   |

- RRF uses **ranks**, not raw scores, so you never compare a BM25 score (e.g. 12.4) with a cosine score (e.g. 0.83).
- Docs found by **both** searches rise to the top.

## 8. Reranking
**Two-stage retrieval:** a fast search finds **many** candidates, then a slower, smarter model picks the **best few**.

```
Hybrid search → top 50 candidates → reranker scores each (question, chunk) pair → keep top 5 → LLM
```

| Bi-encoder (embeddings)                                     | Cross-encoder (reranker)                              |
| ----------------------------------------------------------- | ----------------------------------------------------- |
| Embeds question and chunk **separately**, compares vectors  | Reads question **and** chunk **together**             |
| Very fast, precomputed for millions of chunks               | Slower, only for ~20 to 100 candidates                |
| Good recall                                                 | Much better precision                                 |

- Rerankers: Cohere Rerank, Voyage rerank, open-source cross-encoders (e.g. bge-reranker), or an LLM asked to score relevance.
- Typical gain: the right chunk moves from rank 8 to rank 1, so you can send **fewer** chunks (cheaper, less distraction).
- Cost: extra latency (often 100 to 500 ms). Measure it.

## 9. Building the prompt and citations
```xml
<documents>
  <document id="hr-4.2">
    <source>HR Leave Policy 2026, section 4.2 (updated 2026-11-03)</source>
    <content>Mothers are entitled to 26 weeks of paid leave. Fathers receive 2 weeks...</content>
  </document>
  <document id="hr-4.5">
    <source>HR Leave Policy 2026, section 4.5</source>
    <content>Adoptive parents receive the same leave as birth parents...</content>
  </document>
</documents>

Answer the employee's question using ONLY the documents above.
- After each claim, cite the document id in square brackets, e.g. [hr-4.2].
- If the documents don't contain the answer, say "I couldn't find this in the HR policies"
  and suggest contacting HR. Do not guess.

<question>How much leave do fathers get?</question>
```

**Answer:** "Fathers receive 2 weeks of paid leave, to be taken within 6 months of the birth [hr-4.2]."

**Citation rules**
- **Documents first, question last** (better results on long inputs, [[Prompt Engineering]] section 4).
- **Verify citations in code**: every cited id must be one you actually sent. Drop or flag answers that cite unknown ids.
- Show the user the **source link, section and date** (see [[AI Product Design]]).
- **Provider features**: Claude has a built-in citations feature (documents with `citations` enabled return the exact `cited_text` for each claim). It can't be combined with structured outputs in the same request.
- **Quote first** for hard questions: "Copy the relevant sentences into `<quotes>`, then answer". Reduces hallucination.

## 10. Access control (very important for enterprise / FDE)
**Rule:** the model must **never see** a document the user isn't allowed to read. Filter **at retrieval time, in code**. **Never** rely on the prompt ("don't show salary data to non-managers"): prompts can be bypassed.

```mermaid
flowchart LR
    U["User: Priya<br/>groups: employees-india"] --> S["Search with filter:<br/>chunk groups overlap user groups"]
    X["Salary bands doc<br/>allowed: hr-managers"] -. "filtered out,<br/>never reaches the model" .-> S
    S --> OK["Only chunks Priya can read"]
    OK --> L["LLM"]
```

**Practical points**
1. **Copy permissions from the source system** (SharePoint, Confluence, Drive) into each chunk's metadata at ingestion.
2. **Sync permission changes**: if someone loses access today, their searches must stop returning those chunks today.
3. **Pre-filter** inside the vector query (as in the SQL above). Filtering **after** taking the top-k can leave you with zero results.
4. **Multi-tenant apps**: separate indexes or a mandatory `tenant_id` filter. One customer must never see another's data.
5. **Caches and logs** contain document text too: protect them the same way.
6. **Test it**: eval cases where a user asks for something they can't see, expecting "I couldn't find this".

## 11. Keeping the index fresh
- **Re-index on change**: webhooks or a scheduled sync from the source system.
- **Handle deletes**: a deleted document must leave the index.
- **Versions**: keep an `is_latest` flag, or old policies will answer new questions.
- Show **"last updated"** dates in answers.
- **Changing the embedding model = re-embed everything** ([[Embeddings and Vector Similarity]] section 5).

## 12. RAG evaluation
Evaluate the **two halves separately**, so you know **where** it fails.

**Golden set for RAG**
```json
{"q": "How much leave do fathers get?", "relevant_chunks": ["hr-4.2"], "answer": "2 weeks paid, within 6 months of birth"}
{"q": "Can I carry over unused leave?", "relevant_chunks": ["hr-6.1"], "answer": "Up to 10 days into the next year"}
{"q": "What is the CEO's salary?", "relevant_chunks": [], "answer": "Should say it can't find this"}
```

| Stage          | Metric                           | Question it answers                                | How to score                  |
| -------------- | -------------------------------- | -------------------------------------------------- | ----------------------------- |
| **Retrieval**  | recall@k, hit rate@k             | Did the right chunk get into the top k?            | Code, using `relevant_chunks` |
| Retrieval      | MRR                              | How high was it ranked?                            | Code                          |
| **Generation** | **Faithfulness / groundedness**  | Is every claim supported by the retrieved chunks?  | LLM judge                     |
| Generation     | Answer correctness               | Does it match the expected answer?                 | LLM judge or exact facts      |
| Generation     | Answer relevance                 | Does it actually answer the question?              | LLM judge                     |
| Generation     | Citation accuracy                | Do the cited chunks support the claim?             | Code (ids) + LLM judge        |
| Generation     | Abstention                       | Says "I don't know" when the answer isn't there?   | No-answer cases               |
| Whole system   | Latency, cost per question       | Fast and cheap enough?                             | Logs                          |

**Debugging with the two halves**

| Right chunk retrieved? | Answer correct? | Problem is in...           | Fix                                                   |
| ---------------------- | --------------- | -------------------------- | ----------------------------------------------------- |
| ✅                      | ✅               | Nothing                    |                                                       |
| ❌                      | ❌               | **Retrieval**              | Chunking, hybrid search, query rewrite, metadata      |
| ✅                      | ❌               | **Generation**             | Prompt, fewer/better chunks (reranking), better model |
| ❌                      | ✅               | Model answered from memory | Risky: enforce "only from documents"                  |

Frameworks such as **RAGAS** automate many of these metrics; you can also build them yourself with an LLM judge ([[Evaluation Basics]]).

## 13. Common failures and fixes
| Symptom                                     | Likely cause                       | Fix                                         |
| ------------------------------------------- | ---------------------------------- | ------------------------------------------- |
| Misses questions with codes / IDs           | Vector-only search                 | Add BM25 (hybrid)                           |
| Follow-up questions fail                    | Query not rewritten with history   | Condense-query step                         |
| Answers from an old policy                  | Old versions still indexed         | `is_latest` filter, deletes, sync           |
| Half-right answers about tables             | Tables broken during chunking      | Structure-aware chunking, keep tables whole |
| Confident wrong answer when nothing matches | No "I don't know" path             | Score threshold + abstain instruction       |
| Right chunk at rank 12, not used            | Weak ranking                       | Reranker; larger first-stage k              |
| Slow and expensive                          | Too many chunks sent               | Rerank and send top 3 to 5; caching         |
| User sees another team's data               | No ACL filter                      | Permission filter at retrieval              |

## 14. Interview questions
Try to answer first, then click to open.

> [!question]- Explain RAG end to end.
> Offline: load documents, clean them, chunk them, embed each chunk and store it with metadata and permissions, plus a keyword index. Online: rewrite the question using chat history, run vector and keyword search with permission filters, merge with reciprocal rank fusion, rerank to the top few chunks, put them in the prompt with instructions to answer only from them and cite sources, then verify the citations.

> [!question]- How do you choose a chunk size?
> Start with a structure-aware or recursive splitter around 300 to 800 tokens with some overlap, keep tables and procedures whole, and add titles and section paths to each chunk. Then tune using recall@k on a golden set instead of guessing.

> [!question]- Why hybrid search?
> Vector search handles meaning and paraphrases; BM25 handles exact terms like error codes, product IDs and names. Merging them with reciprocal rank fusion covers both, and documents found by both rise to the top.

> [!question]- What does a reranker add?
> First-stage search is fast but rough. A cross-encoder reranker reads the question and each candidate together and scores relevance much more accurately, so you can retrieve 50 and send only the best 5. Answers improve and tokens drop; the cost is extra latency.

> [!question]- How do you handle access control in RAG?
> Store each chunk's permissions from the source system, sync them on change, and filter by the user's groups inside the retrieval query, before the model sees anything. Never rely on the prompt to hide data. For multi-tenant systems, use a mandatory tenant filter or separate indexes, and test it with eval cases.

> [!question]- How do you evaluate a RAG system?
> Separately for retrieval and generation. Retrieval: recall@k and MRR against labelled relevant chunks. Generation: faithfulness to the retrieved text, correctness against expected answers, citation accuracy and correct abstention, using an LLM judge checked against human labels. That tells me whether to fix retrieval or the prompt.

> [!question]- The bot gives wrong answers. How do you debug it?
> Look at the trace: was the right chunk retrieved? If not, it's retrieval (chunking, hybrid, query rewrite, filters, stale index). If it was retrieved but the answer is wrong, it's generation (prompt, too many chunks, model choice). Then add the case to the golden set.

> [!question]- Design a RAG assistant for a company's 50,000 internal documents.
> Connectors to their sources with permission sync; structure-aware chunking with metadata; embeddings plus BM25 in one store such as Postgres with pgvector or OpenSearch; query rewriting, hybrid search with ACL pre-filtering, reranking and top-5 context; answers with verified citations and an "I don't know" path; a golden set with CI evals; tracing, cost dashboards and feedback buttons; incremental re-indexing on changes and deletes.

## 15. Quick revision
- **RAG** = retrieve your docs + generate an answer from them (open-book exam)
- **Ingest**: load → clean → chunk → embed → store with metadata and ACL
- **Chunk**: one idea per chunk, 200 to 800 tokens, keep tables whole, add titles
- **Query**: rewrite with history → hybrid (vector + BM25) → RRF → rerank → top 5
- **Prompt**: documents first, question last, "only from documents", cite ids, allow "I don't know"
- **Access control**: filter at retrieval, never in the prompt
- **Evaluate**: retrieval (recall@k, MRR) and generation (faithfulness, correctness, citations) separately

# References
- [Introducing Contextual Retrieval (Anthropic)](https://www.anthropic.com/news/contextual-retrieval)
- [Citations (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/citations)
- [Retrieval-Augmented Generation (original paper, Lewis et al.)](https://arxiv.org/abs/2005.11401)
- [Reciprocal Rank Fusion (paper)](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
- [RAGAS (evaluation framework)](https://docs.ragas.io/)
- [pgvector (GitHub)](https://github.com/pgvector/pgvector)
