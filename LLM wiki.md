# 🧠 LLM Wiki — Concept Notes

> **Source:** Video by Piyush Garg | Concept originally by Andrej Karpathy (co-founder, OpenAI)  
> **Topic:** A new pattern for building persistent, efficient knowledge bases for LLMs

---

## 📌 Table of Contents

1. [The Core Problem — Context in LLMs](#1-the-core-problem--context-in-llms)
2. [Traditional RAG (Vector Embeddings)](#2-traditional-rag-vector-embeddings)
3. [Vectorless RAG (Tree-based)](#3-vectorless-rag-tree-based)
4. [What is LLM Wiki?](#4-what-is-llm-wiki)
5. [Why Markdown is the Best Format](#5-why-markdown-is-the-best-format)
6. [How LLM Wiki Works — Architecture](#6-how-llm-wiki-works--architecture)
7. [Analogy: Source Code vs Executable](#7-analogy-source-code-vs-executable)
8. [LLM Wiki in Team/Org Context](#8-llm-wiki-in-teamorg-context)
9. [Summary Comparison Table](#9-summary-comparison-table)
10. [Key Takeaways](#10-key-takeaways)

---

## 1. The Core Problem — Context in LLMs

LLMs have **no memory by default** — they only know what's in their training data and what you put in the current context window.

### How LLMs receive information:

```
[User Prompt] + [Context String] → LLM → Output
```

**Example:**  
If you tell the LLM: *"My name is Piyush Garg"*, then ask *"What's my name?"* — it can answer correctly, because that info is in the **current context window**.

### The 3 Context Problems

| Problem | Description |
|---|---|
| **Hallucinations** | Too much irrelevant context confuses the model, causing it to generate incorrect answers |
| **Cost** | More tokens = more money. Feeding 250GB of personal data on every query is not feasible |
| **Context Window Limit** | LLMs have a fixed maximum context window size — you literally cannot fit unlimited data |

### Diagram — Context Overload

```
Your Total Personal Context (e.g., 250 GB)
         │
         ▼
┌─────────────────────────────────┐
│  LLM Context Window (LIMITED)   │  ← You CANNOT fit everything here
└─────────────────────────────────┘
         │
         ▼
    Hallucinations + High Cost + Failures
```

**Solution needed:** *Smart context injection* — give only the relevant slice of data based on the user's query.

---

## 2. Traditional RAG (Vector Embeddings)

**RAG = Retrieval Augmented Generation**

The idea: store your data in a vector database, and at query time, fetch only the most **semantically similar** chunks.

### Pipeline:

```
Raw Data
   │
   ▼
Chunking (paragraph / page / character)
   │
   ▼
Vector Embeddings (per chunk)
   │
   ▼
Vector DB (e.g., Pinecone, Weaviate)
   │
   ▼ (at query time)
User Query → Embed Query → Similarity Search → Fetch Top Chunks → Feed to LLM
```

### Problems with Traditional RAG

| Issue | Detail |
|---|---|
| **Chunking is arbitrary** | No clear rule — chunk by page? paragraph? character? Context can get trimmed |
| **Query quality dependency** | Poor/vague user queries = poor vector matches = bad retrieval |
| **No accumulation** | LLM re-discovers knowledge from scratch on every query |
| **Developer pipeline needed** | You must build and maintain a dev pipeline |

> *"LLM is rediscovering knowledge from scratch on every question. There is no accumulation."*

---

## 3. Vectorless RAG (Tree-based)

An improvement over traditional RAG — **no vectors, no embeddings**, instead uses a **tree structure**.

### Concept:

```
           [Index / Root Node]
                   │
      ┌────────────┼────────────┐
      ▼            ▼            ▼
  [Read Ops]   [Write Ops]  [DB Internals]
      │              │             │
  [Single      [Bulk Write]   [B+ Trees]
   Insert]     [Write from     [Indexing]
  [Efficient    File]
   WHERE]
```

### How traversal works (example query: *"How to do a bulk insert?"*):

1. LLM reads the **Index node** → understands available chapters
2. Determines *"bulk insert"* → belongs under **Write Ops**
3. Navigates to **Write Ops** node → sees sub-topics
4. Picks **Bulk Write** → reads that node
5. Returns answer to user

### Advantages over Vector RAG

- LLM decides what to fetch (not the developer)
- No dependency on query phrasing quality
- No vector embedding infrastructure needed

### Remaining Problem

- **How do you store this tree?** → JSON? XML? MongoDB? Format unclear
- **Who constructs the tree?** → Still requires manual or scripted setup

---

## 4. What is LLM Wiki?

> *"A pattern for building persistent knowledge bases for LLMs"* — Andrej Karpathy

### Core Idea:

Instead of re-fetching from raw documents every time, the **LLM incrementally builds and maintains a persistent wiki** (a structured collection of Markdown files) as you interact with it.

```
User Query
    │
    ▼
LLM processes query (using RAG/Vectorless RAG etc.)
    │
    ▼
LLM updates its own Wiki (Markdown files)
    │
    ▼
Answer returned to user
    │
    ▼
Next time — LLM checks Wiki FIRST (like a cache)
```

### Key Properties

- **Persistent** — knowledge accumulates over time
- **Structured** — organized as interlinked Markdown files
- **Self-maintained** — the LLM writes and updates it, not the human
- **Acts like a cache** — avoids redundant processing for repeated/related queries

---

## 5. Why Markdown is the Best Format

When feeding context into an LLM, format matters. Here's a comparison:

| Format | Pros | Cons |
|---|---|---|
| **HTML** | Web-standard, structured | Huge token overhead (tags, classes, attributes) — *context poisoning* |
| **XML** | Structured | Same token overhead problem as HTML |
| **Plain English** | Low token count | No structure — can't represent headings, lists, hierarchy |
| **JSON** | Structured | Key-value syntax adds extra tokens; requires predefined schema |
| **Markdown** ✅ | Low tokens + structure | Best balance for LLMs |

### Why Markdown wins:

```markdown
# Heading       ← 1 token (#) vs <h1>Heading</h1> (many tokens)
## Sub-heading  ← 2 tokens vs <h2>...</h2>
- Bullet        ← 1 token (-) vs <ul><li>...</li></ul>
```

- No unnecessary attributes, IDs, or classes
- Preserves hierarchy and structure
- LLMs are trained on Markdown — they understand it natively
- Human-readable too

---

## 6. How LLM Wiki Works — Architecture

### File Structure

```
llm-wiki/
├── index.md              ← Master index of all wiki files
├── write.md              ← Notes on write operations
├── read.md               ← Notes on read operations
├── bulk_write.md         ← Detailed notes on bulk writes (linked from write.md)
├── select.md             ← Notes on SELECT queries
└── db_indexing.md        ← Notes on database indexing
```

### index.md acts like a Table of Contents:

```markdown
# LLM Wiki Index

- [Write Operations](write.md)
- [Read Operations](read.md)
- [DB Internals & Indexing](db_indexing.md)
```

### Query traversal flow:

```
User asks: "How to do a bulk insert?"
         │
         ▼
LLM reads index.md
(sees: write.md, read.md, db_indexing.md)
         │
         ▼
Decides: "bulk insert → write operations"
→ reads write.md
         │
         ▼
write.md links to bulk_write.md
→ reads bulk_write.md
         │
         ▼
Returns accurate, context-rich answer
```

### Important Rules

> **You (the human) rarely or never write these wiki files directly.**  
> The LLM writes and maintains them. You focus on asking questions and sourcing exploration.

- LLM writes files as it learns
- LLM updates existing files when it learns something new or contradictory
- LLM cross-links files (like a real wiki)
- Files live on your local machine — **no network calls needed**

---

## 7. Analogy: Source Code vs Executable

This is a powerful analogy for understanding why **storing the wiki/plan matters**.

### Pre-AI Era:

```
Developer writes Source Code
         │
         ▼ (compile)
Executable Binary
         │
         ▼ (distribute)
Users / Customers

→ You back up: SOURCE CODE (not the binary)
  Because binary can always be regenerated from source.
```

### AI Era (Today):

```
Developer + LLM have Conversations / Prompts / Planning
         │
         ▼ (LLM generates)
Source Code
         │
         ▼ (compile)
Executable Binary

→ You back up: SOURCE CODE only
  BUT you're LOSING the Prompt + Planning context!
```

### The Problem:

If a new developer joins and needs to understand or modify the code — the LLM they use will **start from scratch**. The thought process, decisions, tradeoffs, and planning that led to the code is **lost**.

### The Solution — Store the Wiki:

```
Prompts + Planning + Decisions
         │
         ▼ stored as
LLM Wiki (Markdown files) ← commit this to GitHub!
         │
         ▼ generates
Source Code
         │
         ▼
Executable Binary
```

> **The LLM Wiki IS the "source" of your AI-assisted development process.**  
> Without it, future LLMs (or developers) have no prior context.

---

## 8. LLM Wiki in Team/Org Context

### Current Reality (Broken):

```
Dev A → uses Claude → generates code → pushes to GitHub
Dev B → uses Claude → generates code → pushes to GitHub

No shared context. Each LLM starts from scratch.
Code is LLM-generated but the "why" is completely lost.
```

### With LLM Wiki (Ideal):

```
Dev A → LLM builds Wiki → pushes code + wiki to GitHub
Dev B → imports wiki → LLM has full prior context → continues from where Dev A left off
```

### Benefits for Teams:

| Scenario | Without Wiki | With Wiki |
|---|---|---|
| New dev joins project | Starts from scratch | Imports wiki, has full context |
| Bug fix in old feature | Must re-understand the code | Wiki explains decisions and architecture |
| Onboarding LLM agent | No memory of past decisions | Wiki = persistent organizational memory |
| Code review / audit | No design rationale | Wiki provides reasoning |

### Shareable Format:

- ZIP the wiki folder
- Share with teammates or clients
- They import it as "memory" into their LLM tool
- Start from where you left off — instantly

---

## 9. Summary Comparison Table

| Approach | How it works | Pros | Cons |
|---|---|---|---|
| **No RAG (raw context)** | Dump everything into prompt | Simple | Hallucinations, high cost, context limit |
| **Traditional RAG** | Chunk → Embed → Vector DB → Similarity search | Scalable | Arbitrary chunking, query-quality dependent, no accumulation |
| **Vectorless RAG** | Build a tree; LLM traverses it | No vector infra, LLM-driven | Storage format problem, tree construction needed |
| **LLM Wiki** ✅ | LLM builds/maintains Markdown wiki incrementally | Persistent, cached, shareable, low-token | Still emerging; tooling not yet standard |

---

## 10. Key Takeaways

1. **Context is a resource** — it costs money and has hard limits. Engineer it wisely.

2. **RAG is good but not optimal** — traditional chunking + vector search has inherent flaws.

3. **LLM Wiki = persistent, incremental, LLM-maintained knowledge base** in Markdown format.

4. **Markdown is the ideal LLM context format** — balanced between structure and token efficiency.

5. **The wiki is like a cache layer** — reduces redundant retrieval and builds up organizational knowledge over time.

6. **Store your prompts and planning, not just your code** — in the AI era, the "source" is the thinking process that generated the code.

7. **LLM Wiki enables team collaboration** — shareable, importable, re-usable context across developers and agents.

8. **Adoption will grow fast** — offline tools like Claude will likely integrate this natively soon.

---

## 📚 Further Reading / Related Concepts

- [Andrej Karpathy's LLM Wiki implementation](https://github.com/karpathy) — original concept
- **RAG (Retrieval Augmented Generation)** — foundational context injection pattern
- **Vector Embeddings** — semantic similarity search (e.g., OpenAI `text-embedding-ada-002`)
- **Context Window** — the fixed-size memory available per LLM call
- **Markdown** — lightweight markup language, ideal for structured LLM context

---

*Notes compiled from video transcript. For personal revision and GitHub storage.*
