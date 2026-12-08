# RAG pipelines

[Versão em português](../pt-BR/pipelines.md) · [Back to start](../../README.en.md)

This page describes the architecture of `benchmarking-rags-dataset` and how each of the six compared pipelines works.

> To run or replicate the benchmark, see the [`benchmarking-rags-dataset`](https://github.com/RSPLE/benchmarking-rags-dataset) repository.

## Monorepo architecture

```text
benchmarking-rags-dataset/
├── main.py                  # orchestrator (command line)
├── benchmark_runner.py      # sequential, resumable execution with a per-question checkpoint
├── rag_provider.py          # builds the LLM, the embeddings, and the RAGAS evaluator
├── ragas_compat.py          # RAGAS timeout and parallelism
├── docker-compose.yml       # optional local Neo4j
├── eval-dataset/            # qa_dataset_90.json (90 questions)
├── tests/                   # orchestrator tests
└── rags/
    ├── context-rag/
    ├── graph-rag/
    ├── hybrid-rag/
    ├── knowledge-enhanced-rag/
    ├── memory-augmented-rag/
    └── self-rag/
```

### Dependency isolation

The root orchestrator contains no RAG library. Each pipeline in `rags/` has its own Python environment, managed with `uv`, and runs in an isolated subprocess. This way one pipeline can use different library versions (LangChain, LangGraph, RAGAS, Neo4j, and so on) without affecting the others.

### Flow of a run

```text
orchestrator
  └── subprocess in the pipeline's environment: rags/<pipeline>/main.py
        ├── ingestion: PDFs → chunks → embeddings → Chroma (first run only)
        ├── pipeline-specific setup (graph, BM25, agent...)
        └── benchmark_runner.run_resumable_benchmark()
              for each pending dataset question:
                ├── answer_question()   → answer + contexts + time + tokens
                ├── evaluate_question() → 4 RAGAS metrics
                └── saves the question's state and result
```

### Shared components

| Component | Role |
|---|---|
| `rag_provider.build_llm()` | Builds the language model, accessed through OpenRouter (default) or directly through OpenAI |
| `rag_provider.build_embeddings()` | Builds the embedding model, whose provider is chosen independently of the language model |
| `rag_provider.build_ragas_llm()` | Builds the RAGAS evaluator with the same model used for generation |
| `rags/<pipeline>/rag_settings.py` | Chroma settings, answer-text extraction, token counting, and the `run_ragas()` call |
| Chroma | Locally persisted vector store. Each pipeline has its own collection |

### Ingestion

Every pipeline follows the same basic steps:

1. Load every `*.pdf` in the corpus folder with `PyPDFLoader` (or `PyPDFDirectoryLoader`).
2. Split the text with `RecursiveCharacterTextSplitter`.
3. Embed the chunks and write them to Chroma in batches.
4. If the collection already exists, skip ingestion and reuse the index.

## Pipeline comparison

| Pipeline | Chunk / overlap | Retrieval | Contexts scored by RAGAS | Generation |
|---|---|---|---|---|
| Context RAG | 800 / 100 | Chroma, top-5 | the 5 retrieved chunks | one LLM call, restricted to the context |
| Graph RAG | 1000 / 200 | Chroma top-3 + NetworkX graph | Chroma top-3 for the question | LangGraph agent with two tools |
| Hybrid RAG | 800 / 100 | BM25 (weight 0.4) + Chroma (weight 0.6), `k=3` each | the merged chunks | one LLM call |
| Knowledge-Enhanced RAG | 800 / 100 | Chroma top-5 + curated Neo4j graph | the 5 Chroma chunks | chatbot with graph facts and session history in the prompt |
| Memory-Augmented RAG | 800 / 100 | Chroma search tool, top-5 | Chroma top-5 for the question | agent with `MemorySaver` |
| Self-RAG | 800 / 100 | Chroma, top-5 | the 5 retrieved chunks | generation, self-critique, and at most one refinement |

## Pipeline details

### Context RAG (`rags/context-rag/`)

Classic RAG and the experiment's baseline.

- Retrieves the 5 chunks most similar to the question.
- Builds a prompt that tells the model to answer **only** from the retrieved context. When the answer is not in the context, the model must say "A informação não está presente no contexto." ("The information is not present in the context.")
- Makes a single LLM call.
- Default index: `./chroma_context_db_openai`, collection `context_collection_openai`.

### Graph RAG (`rags/graph-rag/`)

Experimental Graph RAG that combines vector search with an LLM-extracted knowledge graph.

- Larger chunks (1,000 characters, 200 overlap).
- **Graph construction:** at startup, the LLM extracts entities and relations from the **first 20 chunks** of the corpus. Each chunk is truncated to 1,500 characters before extraction. The result is kept in an in-memory `networkx` graph.
- **LangGraph agent** with two tools:
  - `retrieve_graph_context`: looks up graph entities named after words in the question (words longer than 3 letters), expands neighbors up to depth 2, and caps the result at 40 nodes;
  - `retrieve_vector_context`: Chroma top-3.
- The system prompt tells the agent to use the graph first, add detail from vector search, cite entities and relations, and **answer in Portuguese**.
- The contexts scored by RAGAS are the 3 chunks most similar to the question.
- This is **not** Microsoft's GraphRAG implementation. The graph is small and covers only the start of the corpus.

### Hybrid RAG (`rags/hybrid-rag/`)

Combines lexical and semantic search.

- `BM25Retriever` (lexical) and the Chroma retriever (semantic), each with `k = 3` by default.
- An `EnsembleRetriever` merges them with weights **0.4 (BM25)** and **0.6 (vector)**.
- BM25 is built in memory from all chunks on every run.
- The prompt asks the model to use the context and to say it does not know when the answer is not there.

### Knowledge-Enhanced RAG (`rags/knowledge-enhanced-rag/`)

Enriches vector search with a curated teaching graph in Neo4j.

- Corpus in `data/apostilas/`, not `docs/`.
- Retrieves the 5 most similar chunks from Chroma.
- Identifies the question's main concept and queries Neo4j for:
  - facts related to the concept;
  - **prerequisites** (`REQUER` relation, "requires");
  - **next concepts** (`LEVA_A` relation, "leads to").
- The graph has `:Conceito` nodes with a name and a difficulty, for example: Variables, Operators, Data Types, IF/ELSE, Switch/Case, FOR/WHILE/DO-WHILE loops, Functions, Arrays, Matrices, Recursion, Sorting, Input and Output.
- The graph is built in a separate step, through the pipeline's own API. The benchmark only queries the graph and does not create it.
- If Neo4j is unavailable or empty, the pipeline logs a warning and continues with vector search only.
- The prompt (a friendly "teaching assistant") combines the book passages, graph facts, prerequisites, and next concepts. It asks for an **answer in Portuguese** and allows **general knowledge** when the passages lack the information, which can lower `faithfulness`.
- The chatbot keeps the last 10 messages (5 question–answer pairs) per session. In the benchmark every question uses the `"default"` session, so **the history of earlier questions goes into the prompt of later ones**. Unlike Memory-Augmented RAG, questions are not isolated.

### Memory-Augmented RAG (`rags/memory-augmented-rag/`)

Conversational agent with memory.

- Agent built with `create_agent` and one tool, `retrieve_context`, which fetches the 5 most similar chunks.
- Uses LangGraph's `MemorySaver` as conversation memory.
- In the benchmark, **each question gets a new `thread_id`**, so questions stay isolated and the comparison is fair. Memory does not build up across questions.
- The contexts sent to RAGAS come from a new top-5 search for the question. They may differ from what the agent looked up, because the agent may rephrase its query.
- The system prompt tells the agent to **always answer in Portuguese**.

### Self-RAG (`rags/self-rag/`)

A prompt-only approximation of Self-RAG.

1. Retrieves the 5 most similar chunks and generates an answer restricted to that context.
2. Asks the same LLM for a **binary self-critique**: "Is the answer grounded in the context? Answer only SIM or NAO" (yes or no).
3. If the critique contains `NAO`, performs **one refinement** and returns the new answer.

Unlike the original Self-RAG, there are no trained reflection tokens and no adaptive decision about when to retrieve. Because a question can take up to three LLM calls, token usage tends to be higher.

## Methodological notes

- **Language:** the dataset questions and reference answers are in English; the corpus is in Portuguese. Graph RAG, Memory-Augmented RAG, and Knowledge-Enhanced RAG are told to answer in Portuguese. The others use Portuguese prompts but do not fix the answer language. Keep this in mind when reading `answer_relevancy` and `faithfulness`.
- **Isolation between questions:** Memory-Augmented RAG uses a new thread per question. Knowledge-Enhanced RAG reuses the `"default"` session and carries up to 5 earlier pairs in the prompt. The other pipelines keep no state between questions.
- **Scored contexts:** in the agent-based pipelines (Graph and Memory-Augmented), the contexts sent to RAGAS come from a separate search with the original question. The others use exactly the chunks that fed generation.
- **Different parameters:** chunk size and `k` vary between pipelines (see the table above). Performance differences reflect these parameters as well as the architecture.
- **Controls:** compare pipelines only with the same generation model, the same embedding model, the same corpus, and the same limits. See [Evaluation](evaluation.md#conditions-for-a-valid-comparison).
