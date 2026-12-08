# Benchmarking RAGs — Documentação e Corpus

[English version](README.en.md)

Este repositório reúne a **documentação** e o **corpus de livros** do projeto [`benchmarking-rags-dataset`](https://github.com/RSPLE/benchmarking-rags-dataset), um monorepo que compara seis arquiteturas de Retrieval-Augmented Generation (RAG) sobre um mesmo conjunto de 90 perguntas e respostas de referência, no domínio de **lógica de programação e algoritmos**.

Este repositório explica **o que** o experimento faz e **com quais livros**. Ele não traz instruções de instalação ou execução. Para aplicar ou replicar o benchmark, use o repositório [`benchmarking-rags-dataset`](https://github.com/RSPLE/benchmarking-rags-dataset), que contém o código e as instruções de uso.

## Conteúdo

```text
.
├── README.md            # este arquivo (português, versão principal)
├── README.en.md         # versão em inglês
├── books/               # os 7 livros em PDF usados como corpus
└── docs/
    ├── pt-BR/           # documentação em português (principal)
    │   ├── corpus.md
    │   ├── pipelines.md
    │   └── avaliacao.md
    └── en/              # documentação em inglês
        ├── corpus.md
        ├── pipelines.md
        └── evaluation.md
```

## Documentação

| Documento | Assunto |
|---|---|
| [Corpus de livros](docs/pt-BR/corpus.md) | Os 7 livros e como são usados na indexação e na criação do dataset |
| [Pipelines RAG](docs/pt-BR/pipelines.md) | Arquitetura do monorepo e funcionamento de cada um dos seis RAGs, com seus parâmetros |
| [Avaliação](docs/pt-BR/avaliacao.md) | Dataset de 90 perguntas, procedimento de avaliação, métricas RAGAS e dados registrados |

## O projeto em resumo

- **Objetivo:** medir, com as mesmas perguntas e os mesmos documentos, como diferentes estratégias de RAG se comportam em **qualidade** (RAGAS), **latência** e **consumo de tokens**.
- **Pipelines comparados:** Context RAG (clássico), Graph RAG, Hybrid RAG (BM25 + vetorial), Knowledge-Enhanced RAG (Neo4j), Memory-Augmented RAG e Self-RAG.
- **Corpus:** 7 livros de lógica de programação e algoritmos, em português, disponíveis em [`books/`](books/).
- **Dataset de avaliação:** 90 perguntas (`Q001`–`Q090`) com resposta de referência e livro de origem.
- **Métricas:** `faithfulness`, `answer_relevancy`, `context_precision` e `context_recall`, além de tempo de resposta e tokens.
- **Tecnologias:** Python, LangChain e LangGraph, Chroma como banco vetorial, OpenRouter ou OpenAI para modelos de linguagem e embeddings, e Neo4j no pipeline com grafo de conhecimento.

## Livros do corpus

| Arquivo em `books/` | Obra | Autoria | Páginas | Perguntas no dataset |
|---|---|---|---:|---:|
| `forbellone-logica-de-programacao.pdf` | Lógica de Programação | André Luiz Villar Forbellone, Henri Frederico Eberspächer | 154 | 51 |
| `bhargava-entendendo-algoritmos.pdf` | Entendendo Algoritmos (*Grokking Algorithms*) | Aditya Y. Bhargava | 273 | 21 |
| `ascencio-fundamentos-da-programacao-de-computadores.pdf` | Fundamentos da Programação de Computadores: algoritmos, Pascal, C/C++ e Java | Ana Fernanda Gomes Ascencio, Edilene Aparecida Veneruchi de Campos | 535 | 9 |
| `menezes-introducao-a-programacao-com-python.pdf` | Introdução à Programação com Python | Nilo Ney Coutinho Menezes | 274 | 4 |
| `manzano-oliveira-algoritmos-logica-para-desenvolvimento.pdf` | Algoritmos: Lógica para Desenvolvimento de Programação de Computadores (28ª ed.) | José Augusto N. G. Manzano, Jayr Figueiredo de Oliveira | 288 | 3 |
| `junior-nakamiti-algoritmos-e-programacao-de-computadores.pdf` | Algoritmos e Programação de Computadores | Dilermando Piva Junior, Gilberto Nakamiti et al. | 470 | 2 |
| `sebesta-conceitos-de-linguagens-de-programacao.pdf` | Conceitos de Linguagens de Programação | Robert W. Sebesta | 610 | 0 |

Todos os sete livros são indexados pelos pipelines. O livro de Sebesta faz parte do índice, mas nenhuma pergunta do dataset usa esse livro como fonte. Os detalhes estão em [docs/pt-BR/corpus.md](docs/pt-BR/corpus.md).

## Direitos autorais

Os livros em `books/` são obras protegidas e pertencem aos seus autores e editoras. Eles estão aqui somente como referência do experimento acadêmico e não são distribuídos sob nenhuma licença deste projeto.

## Relação com o repositório de código

| Repositório | Conteúdo |
|---|---|
| `benchmarking-rags-dataset` | Código dos seis pipelines, dataset `qa_dataset_90.json` e instruções para executar e replicar o benchmark |
| `benchmarking-rags-docs` (este) | Documentação bilíngue e corpus de livros |

Esta documentação descreve o estado do `benchmarking-rags-dataset` no commit `2b31b32`.
