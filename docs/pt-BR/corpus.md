# Corpus de livros

[English version](../en/corpus.md) · [Voltar ao início](../../README.pt-BR.md)

O corpus é o conjunto de documentos que os pipelines RAG indexam e consultam para responder às perguntas. No `benchmarking-rags-dataset`, ele é formado por **sete livros em PDF**, todos em português, sobre lógica de programação, algoritmos e linguagens de programação.

## Os sete livros

| # | Arquivo em `books/` | Obra | Autoria | Páginas | Tamanho |
|---:|---|---|---|---:|---:|
| 1 | `forbellone-logica-de-programacao.pdf` | Lógica de Programação: a construção de algoritmos e estruturas de dados | André Luiz Villar Forbellone, Henri Frederico Eberspächer | 154 | 19 MB |
| 2 | `bhargava-entendendo-algoritmos.pdf` | Entendendo Algoritmos: um guia ilustrado (tradução de *Grokking Algorithms*) | Aditya Y. Bhargava | 273 | 9,5 MB |
| 3 | `ascencio-fundamentos-da-programacao-de-computadores.pdf` | Fundamentos da Programação de Computadores: algoritmos, Pascal, C/C++ (padrão ANSI) e Java | Ana Fernanda Gomes Ascencio, Edilene Aparecida Veneruchi de Campos | 535 | 9,3 MB |
| 4 | `menezes-introducao-a-programacao-com-python.pdf` | Introdução à Programação com Python: algoritmos e lógica de programação para iniciantes | Nilo Ney Coutinho Menezes | 274 | 1,2 MB |
| 5 | `manzano-oliveira-algoritmos-logica-para-desenvolvimento.pdf` | Algoritmos: Lógica para Desenvolvimento de Programação de Computadores, 28ª ed. (Érica) | José Augusto N. G. Manzano, Jayr Figueiredo de Oliveira | 288 | 74 MB |
| 6 | `junior-nakamiti-algoritmos-e-programacao-de-computadores.pdf` | Algoritmos e Programação de Computadores | Dilermando Piva Junior, Gilberto Nakamiti et al. | 470 | 18 MB |
| 7 | `sebesta-conceitos-de-linguagens-de-programacao.pdf` | Conceitos de Linguagens de Programação | Robert W. Sebesta | 610 | 97 MB |

Total: 2.604 páginas, cerca de 228 MB.

Os PDFs são versões **limpas** dos livros, sem capa e sem ficha catalográfica. Por isso, a edição e a editora só foram registradas quando aparecem no próprio texto, como no livro de Manzano e Oliveira. A contagem de páginas é a do PDF usado, que pode ser diferente da edição impressa.

## Como o corpus é usado

O corpus tem dois papéis diferentes no experimento:

1. **Base de recuperação.** Todos os sete livros são carregados, divididos em trechos (*chunks*), convertidos em embeddings e gravados no Chroma de cada pipeline. Os pipelines só consultam esse índice ao responder.
2. **Fonte do dataset de avaliação.** As 90 perguntas e respostas de referência de `eval-dataset/qa_dataset_90.json` foram escritas a partir da leitura direta de **seis** desses livros. O campo `source_book` de cada item indica a obra de origem.

## Onde o corpus fica no repositório de código

No `benchmarking-rags-dataset`, cada pipeline lê os livros de uma pasta própria:

| Pipeline | Pasta dos PDFs |
|---|---|
| `context-rag` | `rags/context-rag/docs/` |
| `graph-rag` | `rags/graph-rag/docs/` |
| `hybrid-rag` | `rags/hybrid-rag/docs/` |
| `memory-augmented-rag` | `rags/memory-augmented-rag/docs/` |
| `self-rag` | `rags/self-rag/docs/` |
| `knowledge-enhanced-rag` | `rags/knowledge-enhanced-rag/data/apostilas/` |

Todos os pipelines devem indexar o mesmo conjunto de livros. Só assim a comparação entre eles é válida. Para preparar o corpus e executar o benchmark, consulte o [`benchmarking-rags-dataset`](https://github.com/RSPLE/benchmarking-rags-dataset).

## Nomes originais dos arquivos

No repositório de código, os arquivos têm nomes longos herdados da origem dos PDFs. Neste repositório eles foram renomeados para facilitar a leitura, sem mudança no conteúdo.

| Arquivo neste repositório | Nome no `benchmarking-rags-dataset` (início) |
|---|---|
| `forbellone-logica-de-programacao.pdf` | `Lógica de programação (André Luiz Villar Forbellone) ...` |
| `bhargava-entendendo-algoritmos.pdf` | `Entendendo-Algoritmos-_Aditya-Y.-Bhargava_ ...` |
| `ascencio-fundamentos-da-programacao-de-computadores.pdf` | `Fundamentos da programação de computadores algoritmos, PASCAL, CC++ ...` |
| `menezes-introducao-a-programacao-com-python.pdf` | `Introdução à programação com Python algoritmos e lógica ...` |
| `manzano-oliveira-algoritmos-logica-para-desenvolvimento.pdf` | `Algoritmos Lógica para desenvolvimento de programação de computadores ...` |
| `junior-nakamiti-algoritmos-e-programacao-de-computadores.pdf` | `Algoritmos e Programação de Computadores-(Dilermando Junior, Gilberto Nakamiti ...` |
| `sebesta-conceitos-de-linguagens-de-programacao.pdf` | `Conceitos de Linguagens de Programação (Robert W. Sebesta) ...` |

## Direitos autorais

Os livros são obras protegidas por direitos autorais e pertencem aos seus autores e editoras. Eles estão aqui somente como referência do experimento acadêmico e não são cobertos por nenhuma licença deste projeto.
