# Benchmarking RAGs — Documentation and Corpus

[Versão em português](README.md)

This repository holds the **documentation** and the **book corpus** for the [`benchmarking-rags-dataset`](https://github.com/RSPLE/benchmarking-rags-dataset) project. That project is a monorepo that compares six Retrieval-Augmented Generation (RAG) architectures on one shared set of 90 questions with reference answers, in the domain of **programming logic and algorithms**.

This repository explains **what** the experiment does and **with which books**. It has no installation or usage instructions. To apply or replicate the benchmark, use the [`benchmarking-rags-dataset`](https://github.com/RSPLE/benchmarking-rags-dataset) repository, which holds the code and the usage instructions.

> The Portuguese documentation is the primary version. This English version mirrors it.

## Contents

```text
.
├── README.md            # Portuguese (primary)
├── README.en.md         # this file (English)
├── books/               # the 7 PDF books used as the corpus
└── docs/
    ├── pt-BR/           # Portuguese documentation (primary)
    │   ├── corpus.md
    │   ├── pipelines.md
    │   └── avaliacao.md
    └── en/              # English documentation
        ├── corpus.md
        ├── pipelines.md
        └── evaluation.md
```

## Documentation

| Document | Topic |
|---|---|
| [Book corpus](docs/en/corpus.md) | The 7 books and how they are used for indexing and for building the dataset |
| [RAG pipelines](docs/en/pipelines.md) | Monorepo architecture and how each of the six RAGs works, with its parameters |
| [Evaluation](docs/en/evaluation.md) | The 90-question dataset, evaluation procedure, RAGAS metrics, and recorded data |

## The project at a glance

- **Goal:** measure how different RAG strategies perform on the same questions and the same documents, in terms of **quality** (RAGAS), **latency**, and **token usage**.
- **Pipelines compared:** Context RAG (classic), Graph RAG, Hybrid RAG (BM25 + vector), Knowledge-Enhanced RAG (Neo4j), Memory-Augmented RAG, and Self-RAG.
- **Corpus:** 7 books on programming logic and algorithms, in Portuguese, available in [`books/`](books/).
- **Evaluation dataset:** 90 questions (`Q001`–`Q090`), each with a reference answer and its source book.
- **Metrics:** `faithfulness`, `answer_relevancy`, `context_precision`, and `context_recall`, plus response time and tokens.
- **Technologies:** Python, LangChain and LangGraph, Chroma as the vector store, OpenRouter or OpenAI for language and embedding models, and Neo4j in the knowledge-graph pipeline.

## Books in the corpus

| File in `books/` | Book | Authors | Pages | Dataset questions |
|---|---|---|---:|---:|
| `forbellone-logica-de-programacao.pdf` | Lógica de Programação (*Programming Logic*) | André Luiz Villar Forbellone, Henri Frederico Eberspächer | 154 | 51 |
| `bhargava-entendendo-algoritmos.pdf` | Entendendo Algoritmos (Portuguese edition of *Grokking Algorithms*) | Aditya Y. Bhargava | 273 | 21 |
| `ascencio-fundamentos-da-programacao-de-computadores.pdf` | Fundamentos da Programação de Computadores (*Fundamentals of Computer Programming*) | Ana Fernanda Gomes Ascencio, Edilene Aparecida Veneruchi de Campos | 535 | 9 |
| `menezes-introducao-a-programacao-com-python.pdf` | Introdução à Programação com Python (*Introduction to Programming with Python*) | Nilo Ney Coutinho Menezes | 274 | 4 |
| `manzano-oliveira-algoritmos-logica-para-desenvolvimento.pdf` | Algoritmos: Lógica para Desenvolvimento de Programação de Computadores, 28th ed. (*Algorithms: Logic for Computer Programming Development*) | José Augusto N. G. Manzano, Jayr Figueiredo de Oliveira | 288 | 3 |
| `junior-nakamiti-algoritmos-e-programacao-de-computadores.pdf` | Algoritmos e Programação de Computadores (*Algorithms and Computer Programming*) | Dilermando Piva Junior, Gilberto Nakamiti et al. | 470 | 2 |
| `sebesta-conceitos-de-linguagens-de-programacao.pdf` | Conceitos de Linguagens de Programação (Portuguese edition of *Concepts of Programming Languages*) | Robert W. Sebesta | 610 | 0 |

The pipelines index all seven books. Sebesta's book is part of the index, but no dataset question uses it as a source. See [docs/en/corpus.md](docs/en/corpus.md) for details.

## Copyright

The books in `books/` are copyrighted works that belong to their authors and publishers. They are here only as a reference for the academic experiment, and no license of this project covers them.

## Relationship to the code repository

| Repository | Contents |
|---|---|
| `benchmarking-rags-dataset` | Code for the six pipelines, the `qa_dataset_90.json` dataset, and instructions for running and replicating the benchmark |
| `benchmarking-rags-docs` (this one) | Bilingual documentation and the book corpus |

This documentation describes `benchmarking-rags-dataset` as of commit `2b31b32`.
