2026-12-22 14:00

Status: [[needs-review]]

Tags: [[AI Engineering]]


# Classic Information Retrieval

**One line:** Before embeddings, search engines found documents by **matching words** smartly: an **inverted index** to find them fast, and **TF-IDF / BM25** to rank them. These are still a core part of RAG today.

Builds on [[Embeddings and Vector Similarity]]. Feeds into [[RAG]] and [[Evaluation Basics]].

**Why an AI engineer needs this**
- **BM25** is still a strong baseline and is half of **hybrid search**.
- It wins where embeddings are weak: **exact terms** like `ORA-00942`, product codes, names.
- **Precision, recall, recall@k and MRR** are how you measure any retriever, including vector search.

## 1. Inverted index
**Analogy:** the **index at the back of a book**: "HashMap → pages 12, 45, 80". You don't read the whole book to find a word.

**Example documents**
- D1: "Reset your password from the login page"
- D2: "Refund policy: refunds within 30 days"
- D3: "Login fails after password change"

**Index (word → documents that contain it), after lowercasing and removing stop words like "the", "your"**

| Term     | Postings list (doc IDs) |
| -------- | ----------------------- |
| password | D1, D3                  |
| login    | D1, D3                  |
| reset    | D1                      |
| refund   | D2                      |
| policy   | D2                      |
| fails    | D3                      |

**Query "login password"** → look up both lists → D1 and D3 contain both → candidates found **without scanning every document**.

**Text processing before indexing**
1. **Tokenise**: split into words.
2. **Lowercase**: `Login` = `login`.
3. **Stop words**: drop very common words ("the", "is") (optional today).
4. **Stemming / lemmatising**: `refunds`, `refunded` → `refund`.

The **same** steps must run on the query, or words won't match. Elasticsearch, OpenSearch, Lucene and PostgreSQL full-text search (`tsvector`) all use inverted indexes.

## 2. TF-IDF
An index **finds** matches. Now **rank** them: which document is **most** about the query?

- **TF (term frequency)**: how often the word appears **in this document**. More = more about it.
- **IDF (inverse document frequency)**: how **rare** the word is across **all** documents. Rare words carry more meaning.

```
idf(term)    = log(N / df)          N = total docs, df = docs containing the term
tfidf(term)  = tf × idf
score(doc)   = sum of tfidf for each query term
```

**Worked example** (N = 1,000 documents, log base 10)

| Term     | df (docs containing it) | idf = log(1000/df) | Meaning                 |
| -------- | ----------------------- | ------------------ | ----------------------- |
| the      | 1,000                   | 0                  | In every doc, worthless |
| password | 100                     | 1                  | Fairly common           |
| refund   | 10                      | 2                  | Rare, very informative  |
| ORA-00942| 1                       | 3                  | Very rare, very strong  |

A document with "refund" 3 times scores `3 × 2 = 6` for that word, while "the" 20 times scores `20 × 0 = 0`.

**Problems TF-IDF has**
1. **No saturation**: a word 100 times scores 10× more than 10 times. Keyword stuffing wins.
2. **Ignores length**: long documents contain more words, so they score higher by default.

## 3. BM25: the idea
BM25 (Best Match 25) fixes both problems. It is the default ranking in Elasticsearch, OpenSearch and Lucene.

**Idea 1: term-frequency saturation.** The 1st mention matters a lot, the 20th barely adds anything (controlled by `k1`, usually 1.2 to 2.0).

| Times the word appears | TF-IDF weight (grows forever) | BM25 weight (k1 = 1.2, levels off) |
| ---------------------- | ----------------------------- | ---------------------------------- |
| 1                      | 1                             | 1.00                               |
| 2                      | 2                             | 1.38                               |
| 5                      | 5                             | 1.77                               |
| 10                     | 10                            | 1.96                               |
| 20                     | 20                            | 2.08                               |

**Idea 2: length normalisation.** The same word count means less in a long document (controlled by `b`, usually 0.75). Word appears 5 times:

| Document length    | BM25 weight |
| ------------------ | ----------- |
| Half the average   | 1.91        |
| Average            | 1.77        |
| Twice the average  | 1.55        |

**Idea 3: IDF** like TF-IDF: rare words count more.

**The formula (you only need to explain it, not memorise it)**
```
score(D, Q) = Σ over query terms t:  idf(t) × tf × (k1 + 1) / (tf + k1 × (1 − b + b × len(D)/avgLen))
```

**BM25 vs embeddings**

| Query                                   | BM25            | Embeddings          |
| --------------------------------------- | --------------- | ------------------- |
| `ORA-00942 table or view does not exist` | ✅ exact code    | ❌ may miss the code |
| "I can't get into my account"           | ❌ no shared words with "login fails" | ✅ same meaning |
| Product SKU `XJ-4410`                    | ✅               | ❌                   |
| Synonyms, paraphrase, other languages    | ❌               | ✅                   |

So production RAG often uses **both** (hybrid search, see [[RAG]]).

## 4. Precision and recall
**Example:** 10 documents in the collection are truly relevant to a query. The system returns 8 documents, and 6 of them are relevant.

```
Precision = relevant returned / total returned  = 6 / 8  = 0.75   "How much of what I showed is useful?"
Recall    = relevant returned / total relevant  = 6 / 10 = 0.60   "How much of the useful stuff did I find?"
F1        = 2 × P × R / (P + R)                         = 0.67   (one number balancing both)
```

**Analogy: fishing with a net**
- **Precision**: of the things in your net, how many are fish (not boots)?
- **Recall**: of all the fish in the lake, how many did you catch?
- Bigger net → higher recall, lower precision. Smaller net → the opposite.

**In RAG**
- **Recall is the priority for retrieval**: if the right chunk isn't retrieved, the LLM **cannot** answer correctly.
- **Precision matters too**: irrelevant chunks cost tokens and can distract the model.

## 5. Ranking metrics
Search returns a **ranked list**, so we also care **where** the good result appears.

**recall@k** = of the relevant docs, how many are in the **top k**?
- 2 relevant docs; top 5 contains one of them → recall@5 = 1/2 = **0.5**.

**precision@k** = how many of the **top k** are relevant?
- top 5 has 1 relevant → precision@5 = 1/5 = **0.2**.

**Hit rate@k** = did **at least one** relevant doc appear in the top k? (yes/no per query, averaged).

**MRR (Mean Reciprocal Rank)** = on average, how high is the **first** relevant result?
```
Reciprocal rank = 1 / rank of first relevant result (0 if none found)
MRR = average over all queries
```

| Query | First relevant result at rank | Reciprocal rank |
| ----- | ----------------------------- | --------------- |
| Q1    | 1                             | 1.000           |
| Q2    | 3                             | 0.333           |
| Q3    | not found                     | 0               |
| **MRR** |                             | **(1 + 0.333 + 0) / 3 = 0.444** |

- MRR **close to 1** = the right answer is usually first.
- **nDCG** (good to name-drop): like MRR but uses graded relevance (very / somewhat / not relevant) and rewards putting **all** good results high.

**Which metric when**

| Situation                                      | Metric                    |
| ---------------------------------------------- | ------------------------- |
| RAG retriever: "did the right chunk get in?"   | **recall@k**, hit rate@k  |
| One right answer, users click the first result | **MRR**                   |
| Many results with different usefulness         | nDCG                      |
| How clean is the context we send?              | precision@k               |

**To measure any of these you need labels**: for each test query, which document IDs are relevant (a golden set, see [[Evaluation Basics]]).

## 6. Interview questions
Try to answer first, then click to open.

> [!question]- What is an inverted index?
> A map from each term to the list of documents that contain it, like the index at the back of a book. At query time you look up each query term's list instead of scanning every document. It's the core of Lucene, Elasticsearch and Postgres full-text search.

> [!question]- Explain TF-IDF.
> Term frequency rewards words that appear often in a document; inverse document frequency rewards words that are rare across the collection. Their product scores how much a document is about a term, so "refund" counts a lot and "the" counts nothing.

> [!question]- How does BM25 improve on TF-IDF?
> Term frequency saturates, so repeating a word has diminishing returns (parameter k1), and scores are normalised by document length so long documents don't win by default (parameter b). It keeps IDF so rare terms count more.

> [!question]- When does BM25 beat embeddings?
> Exact matches: error codes, product IDs, names, rare technical terms. Embeddings win on paraphrases and synonyms. That's why hybrid search combines both.

> [!question]- Precision vs recall: which matters more for RAG retrieval?
> Recall first: if the relevant chunk isn't retrieved, the model can't use it. Then improve precision with reranking so the context is small and clean.

> [!question]- Calculate MRR for first-relevant ranks 1, 2 and 4.
> (1 + 0.5 + 0.25) / 3 = 0.583.

## 7. Quick revision
- **Inverted index**: term → documents (book index)
- **TF**: frequent in this doc; **IDF**: rare across docs
- **BM25**: TF-IDF + saturation (k1) + length normalisation (b)
- **BM25 wins** exact terms; **embeddings win** meaning → hybrid
- **Precision**: useful / returned; **Recall**: found / all useful
- **recall@k**: relevant in top k; **MRR**: average 1/rank of first hit

# References
- [Introduction to Information Retrieval (Manning et al., free book)](https://nlp.stanford.edu/IR-book/)
- [Okapi BM25 (Wikipedia)](https://en.wikipedia.org/wiki/Okapi_BM25)
- [Practical BM25 (Elastic blog)](https://www.elastic.co/blog/practical-bm25-part-2-the-bm25-algorithm-and-its-variables)
- [Mean reciprocal rank (Wikipedia)](https://en.wikipedia.org/wiki/Mean_reciprocal_rank)
