2026-12-22 12:00

Status: [[complete]]

Tags: [[AI Engineering]]


# Embeddings and Vector Similarity

**One line:** An embedding turns text into a **list of numbers** (a vector) so that **similar meaning = nearby vectors**. Then "find similar text" becomes "find nearby points".

Builds on [[How LLMs Work]]. This is the base of **semantic search** and **RAG**.

## 1. What an embedding is
- An **embedding model** reads text and outputs a fixed-length vector, e.g. `[0.12, -0.48, 0.91, ...]`.
- It captures **meaning**, not spelling:
  - "How do I reset my password?" and "I forgot my login" → **close** vectors (different words, same meaning)
  - "Java the language" and "Java the island" → **far apart** (same word, different meaning)
- It is a **different model** from a chat LLM. It doesn't write text, it only outputs vectors. Embeddings are cheap and fast.

**Analogy: a map of meaning.** Every sentence gets a GPS location. Sentences about pets sit in one neighbourhood, cars in another. Searching = "what's near this spot?"

**Toy example (3 dimensions, with made-up labels so you can picture it)**

| Word   | animal | pet  | vehicle |
| ------ | ------ | ---- | ------- |
| cat    | 0.90   | 0.80 | 0.10    |
| kitten | 0.85   | 0.75 | 0.20    |
| dog    | 0.80   | 0.30 | 0.10    |
| car    | 0.10   | 0.10 | 0.95    |

```mermaid
quadrantChart
    title Toy map of meaning (2 of the dimensions)
    x-axis "Less animal" --> "More animal"
    y-axis "Less vehicle" --> "More vehicle"
    quadrant-1 "animal + vehicle (rare)"
    quadrant-2 Vehicles
    quadrant-3 Other
    quadrant-4 Animals
    cat: [0.90, 0.10]
    kitten: [0.85, 0.20]
    dog: [0.80, 0.10]
    car: [0.10, 0.95]
    truck: [0.15, 0.88]
```

Real models are different in one way: the dimensions **have no human labels**. The model learns them in training, so you can't point at dimension 17 and say "that's pet-ness".

## 2. Dimensions
**Dimensions** = how many numbers are in each vector.

| Example model                     | Dimensions |
| --------------------------------- | ---------- |
| `all-MiniLM-L6-v2` (small, free)  | 384        |
| Voyage AI models (Anthropic's recommended provider) | 1024 by default |
| OpenAI `text-embedding-3-small`   | 1536       |
| OpenAI `text-embedding-3-large`   | 3072       |

**Trade-off**
- **More dimensions**: can hold finer details of meaning, but uses more storage and slower search.
- **Fewer**: cheaper and faster, slightly less accurate.
- Storage maths: 1 million docs × 1536 dims × 4 bytes (float32) ≈ **6 GB**.
- Some models let you **cut** vectors to fewer dimensions (e.g. 3072 → 256) with little quality loss.
- Every vector from one model has the **same** length, whether the text is 3 words or 3 pages.

**Note:** Claude has no embeddings endpoint. Anthropic points you to Voyage AI; OpenAI, Cohere, Google and open-source models also offer them.

## 3. Measuring similarity: cosine vs dot product
Two arrows from the origin. How close are they?

**Dot product** = multiply matching numbers and add them up.
```
cat · kitten = 0.90×0.85 + 0.80×0.75 + 0.10×0.20 = 1.385
```

**Cosine similarity** = the dot product divided by both lengths. It measures only the **angle** between the arrows.
```
cos(a, b) = (a · b) / (|a| × |b|)        |a| = √(a₁² + a₂² + ...)
```

| Score  | Meaning                       |
| ------ | ----------------------------- |
| **1**  | Same direction = same meaning |
| **0**  | Unrelated                     |
| **-1** | Opposite direction (rare with text) |

**Toy results (from the table above)**

| Pair         | Dot product | Cosine    | Verdict      |
| ------------ | ----------- | --------- | ------------ |
| cat, kitten  | 1.385       | **0.996** | Very similar |
| cat, dog     | 0.970       | **0.933** | Similar      |
| cat, car     | 0.265       | **0.228** | Unrelated    |

**Why they can disagree: length**

Query `Q = (1, 1)`. Doc A `= (1, 1)` (same direction). Doc B `= (5, 0)` (long arrow, different direction).

| Doc | Dot with Q | Cosine with Q |
| --- | ---------- | ------------- |
| A   | 2          | **1.00** ✅    |
| B   | **5** ❌    | 0.71          |

The dot product picks B **just because its arrow is longer**. Cosine ignores length and correctly picks A.

- **Cosine** = "same direction?" Safe default for text.
- **Dot product** = direction **and** length. Faster (no division).
- **Euclidean (L2) distance** = straight-line distance; smaller = closer. A third option some databases use.

## 4. Normalisation
**Normalise** = scale a vector to **length 1**, keeping its direction.
```
v = (3, 4)      length = √(3² + 4²) = 5
normalised = (3/5, 4/5) = (0.6, 0.8)     length = 1
```

**Why it matters**
- When **every** vector has length 1, **dot product = cosine similarity**. Same ranking, and dot is cheaper to compute.
- Many embedding models (e.g. OpenAI's) **already return normalised vectors**. Check the docs.
- In the example above, normalise B to `(1, 0)`: its dot with normalised Q is `0.71`, same as cosine. The length trick goes away.

**Rule of thumb:** normalise once when you store, then use dot product (or "inner product") in the database.

## 5. Why you can't mix vectors from two models
Each model builds its **own** map of meaning. Dimension 1 in model A has **nothing** to do with dimension 1 in model B.

**Analogy:** two maps of Pune, each with its own grid and starting point. "Grid 12, 40" on map A and "Grid 12, 40" on map B are different places. Comparing them is meaningless, even if both maps use the same number of squares.

```mermaid
flowchart LR
    T["'reset my password'"] --> A["Model A"]
    T --> B["Model B"]
    A --> VA["[0.12, -0.48, 0.91, ...]"]
    B --> VB["[-0.77, 0.05, 0.33, ...]"]
    VA -.->|"cosine = garbage"| VB
```

**What this means in practice**
1. Embed the **query and all documents with the same model** (and same version).
2. **Store the model name and version** next to each vector.
3. **Changing models = re-embed everything.** Plan for it: it costs time and money at scale.
4. Even the **same dimension count** (e.g. both 1536) doesn't make two models compatible.
5. Some models take an `input_type` (`query` vs `document`). Use it the same way every time.

## 6. Nearest-neighbour search
**Goal:** given a query vector, find the **k closest** stored vectors (top-k, e.g. k = 5).

```mermaid
flowchart LR
    subgraph Indexing["Indexing (once)"]
        D["Documents"] --> E1["Embedding model"] --> V["Vector database"]
    end
    subgraph Search["Search (every query)"]
        Q["User query"] --> E2["Same embedding model"] --> S["Find top-k nearest"]
    end
    V --> S
    S --> R["Top 5 most similar docs"]
```

**Two ways to search**

| Exact kNN (brute force)                             | Approximate (ANN)                                              |
| --------------------------------------------------- | -------------------------------------------------------------- |
| Compare the query with **every** vector             | Use an **index** to check only promising areas                 |
| Always finds the true top-k                         | Finds **almost** the true top-k (e.g. 95 to 99% recall)        |
| Fine up to roughly 100k vectors                     | Needed for millions                                            |
| Simple loop                                         | Index types: **HNSW** (graph of neighbours), **IVF** (clusters) |

- **HNSW analogy:** a network of "friends of friends". Start somewhere, keep hopping to the neighbour closest to your query, stop when no one is closer.
- **IVF analogy:** split the map into districts. Find the nearest districts first, then search only inside them.
- **Recall** = how many of the true top-k you found. ANN trades a little recall for big speed.

**Where vectors live**
- **pgvector**: a PostgreSQL extension. You already know Postgres, so it's the easiest start.
- Dedicated vector DBs: Pinecone, Weaviate, Qdrant, Milvus.
- Search libraries: FAISS. Also Elasticsearch / OpenSearch with vector fields.

**pgvector taste**
```sql
CREATE EXTENSION vector;
CREATE TABLE docs (id serial PRIMARY KEY, content text, embedding vector(1024));
CREATE INDEX ON docs USING hnsw (embedding vector_cosine_ops);

-- <=> is cosine distance (smaller = closer)
SELECT content FROM docs ORDER BY embedding <=> :query_vector LIMIT 5;
```

**Watch out**
- Similarity search **always returns k results**, even when nothing is truly relevant. Add a **minimum score** threshold.
- Embeddings are weaker on **exact matches** (product codes, error IDs like `ORA-00942`). Combine with keyword search: **hybrid search**.

## 7. Interview questions
Try to answer first, then click to open.

> [!question]- What is an embedding?
> A fixed-length vector of numbers that represents the meaning of a piece of text, produced by an embedding model. Texts with similar meaning get vectors that are close together, so similarity search becomes nearest-neighbour search.

> [!question]- Cosine similarity vs dot product?
> Cosine measures only the angle between vectors, so length doesn't matter. Dot product depends on both angle and length. If vectors are normalised to length 1, they give the same ranking, and dot product is cheaper.

> [!question]- Why normalise vectors?
> So length can't bias the result, and so dot product equals cosine similarity. That lets the database use the faster inner-product operation.

> [!question]- Can you compare embeddings from two different models?
> No. Each model learns its own vector space, so the same position means different things in each, even with the same number of dimensions. Queries and documents must use the same model, and switching models means re-embedding everything.

> [!question]- How do you pick the number of dimensions?
> Trade quality against storage, cost and speed. Start with the model's default, measure retrieval quality on an eval set, and reduce dimensions only if storage or latency is a problem and the quality holds.

> [!question]- Exact vs approximate nearest-neighbour search?
> Exact compares the query with every vector, which is accurate but slow at scale. ANN indexes such as HNSW or IVF search only likely regions, giving slightly lower recall but much faster queries over millions of vectors.

> [!question]- Semantic search returns irrelevant results. What do you check?
> Same model for query and documents; documents chunked to a sensible size; a minimum similarity threshold; hybrid search for exact terms such as IDs; and an eval set measuring whether the right document appears in the top k.

## 8. Quick revision
- **Embedding**: text → vector; similar meaning = nearby
- **Dimensions**: vector length; more = finer, but bigger and slower
- **Cosine**: angle only (1 same, 0 unrelated)
- **Dot**: angle + length; equals cosine when normalised
- **Normalise**: scale to length 1
- **Never mix models**: same model for query and docs, re-embed on switch
- **kNN**: exact but slow; **ANN** (HNSW, IVF): fast, almost exact

# References
- [Embeddings (Anthropic docs, Voyage AI)](https://platform.claude.com/docs/en/build-with-claude/embeddings)
- [Embeddings guide (OpenAI)](https://platform.openai.com/docs/guides/embeddings)
- [pgvector (GitHub)](https://github.com/pgvector/pgvector)
- [HNSW paper](https://arxiv.org/abs/1603.09320)
- [Cosine similarity (Wikipedia)](https://en.wikipedia.org/wiki/Cosine_similarity)
