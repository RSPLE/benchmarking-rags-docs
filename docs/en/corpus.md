# Book corpus

[Versão em português](../pt-BR/corpus.md) · [Back to start](../../README.md)

The corpus is the set of documents that the RAG pipelines index and search to answer questions. In `benchmarking-rags-dataset` it is made of **seven PDF books**, all in Portuguese, on programming logic, algorithms, and programming languages.

## The seven books

| # | File in `books/` | Book | Authors | Pages | Size |
|---:|---|---|---|---:|---:|
| 1 | `forbellone-logica-de-programacao.pdf` | Lógica de Programação: a construção de algoritmos e estruturas de dados (*Programming Logic*) | André Luiz Villar Forbellone, Henri Frederico Eberspächer | 154 | 19 MB |
| 2 | `bhargava-entendendo-algoritmos.pdf` | Entendendo Algoritmos: um guia ilustrado (Portuguese edition of *Grokking Algorithms*) | Aditya Y. Bhargava | 273 | 9.5 MB |
| 3 | `ascencio-fundamentos-da-programacao-de-computadores.pdf` | Fundamentos da Programação de Computadores: algoritmos, Pascal, C/C++ (ANSI) e Java (*Fundamentals of Computer Programming*) | Ana Fernanda Gomes Ascencio, Edilene Aparecida Veneruchi de Campos | 535 | 9.3 MB |
| 4 | `menezes-introducao-a-programacao-com-python.pdf` | Introdução à Programação com Python: algoritmos e lógica de programação para iniciantes (*Introduction to Programming with Python*) | Nilo Ney Coutinho Menezes | 274 | 1.2 MB |
| 5 | `manzano-oliveira-algoritmos-logica-para-desenvolvimento.pdf` | Algoritmos: Lógica para Desenvolvimento de Programação de Computadores, 28th ed., Érica (*Algorithms: Logic for Computer Programming Development*) | José Augusto N. G. Manzano, Jayr Figueiredo de Oliveira | 288 | 74 MB |
| 6 | `junior-nakamiti-algoritmos-e-programacao-de-computadores.pdf` | Algoritmos e Programação de Computadores (*Algorithms and Computer Programming*) | Dilermando Piva Junior, Gilberto Nakamiti et al. | 470 | 18 MB |
| 7 | `sebesta-conceitos-de-linguagens-de-programacao.pdf` | Conceitos de Linguagens de Programação (Portuguese edition of *Concepts of Programming Languages*) | Robert W. Sebesta | 610 | 97 MB |

Total: 2,604 pages, about 228 MB.

The PDFs are **cleaned** versions of the books, without cover or catalog record. For that reason, edition and publisher are recorded only where the text itself shows them, as in Manzano and Oliveira's book. Page counts are those of the PDF used and may differ from the printed edition.

## How the corpus is used

The corpus plays two different roles in the experiment:

1. **Retrieval base.** All seven books are loaded, split into chunks, embedded, and stored in each pipeline's Chroma collection. When answering, the pipelines search only this index.
2. **Source of the evaluation dataset.** The 90 questions and reference answers in `eval-dataset/qa_dataset_90.json` were written by reading **six** of these books directly. Each item's `source_book` field names its source.

## Where the corpus lives in the code repository

In `benchmarking-rags-dataset`, each pipeline reads the books from its own folder:

| Pipeline | PDF folder |
|---|---|
| `context-rag` | `rags/context-rag/docs/` |
| `graph-rag` | `rags/graph-rag/docs/` |
| `hybrid-rag` | `rags/hybrid-rag/docs/` |
| `memory-augmented-rag` | `rags/memory-augmented-rag/docs/` |
| `self-rag` | `rags/self-rag/docs/` |
| `knowledge-enhanced-rag` | `rags/knowledge-enhanced-rag/data/apostilas/` |

Every pipeline must index the same set of books; only then is the comparison between them valid. To prepare the corpus and run the benchmark, see [`benchmarking-rags-dataset`](https://github.com/RSPLE/benchmarking-rags-dataset).

## Original file names

In the code repository the files have long names inherited from where the PDFs came from. They were renamed here for readability; the content is unchanged.

| File in this repository | Name in `benchmarking-rags-dataset` (beginning) |
|---|---|
| `forbellone-logica-de-programacao.pdf` | `Lógica de programação (André Luiz Villar Forbellone) ...` |
| `bhargava-entendendo-algoritmos.pdf` | `Entendendo-Algoritmos-_Aditya-Y.-Bhargava_ ...` |
| `ascencio-fundamentos-da-programacao-de-computadores.pdf` | `Fundamentos da programação de computadores algoritmos, PASCAL, CC++ ...` |
| `menezes-introducao-a-programacao-com-python.pdf` | `Introdução à programação com Python algoritmos e lógica ...` |
| `manzano-oliveira-algoritmos-logica-para-desenvolvimento.pdf` | `Algoritmos Lógica para desenvolvimento de programação de computadores ...` |
| `junior-nakamiti-algoritmos-e-programacao-de-computadores.pdf` | `Algoritmos e Programação de Computadores-(Dilermando Junior, Gilberto Nakamiti ...` |
| `sebesta-conceitos-de-linguagens-de-programacao.pdf` | `Conceitos de Linguagens de Programação (Robert W. Sebesta) ...` |

## Copyright

The books are copyrighted works that belong to their authors and publishers. They are here only as a reference for the academic experiment, and no license of this project covers them.
