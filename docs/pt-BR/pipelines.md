# Pipelines RAG

[English version](../en/pipelines.md) · [Voltar ao início](../../README.pt-BR.md)

Esta página descreve a arquitetura do `benchmarking-rags-dataset` e o funcionamento de cada um dos seis pipelines comparados.

> Para executar ou replicar o benchmark, consulte o repositório [`benchmarking-rags-dataset`](https://github.com/RSPLE/benchmarking-rags-dataset).

## Arquitetura do monorepo

```text
benchmarking-rags-dataset/
├── main.py                  # orquestrador (linha de comando)
├── benchmark_runner.py      # execução sequencial e retomável, com checkpoint por pergunta
├── rag_provider.py          # construção do LLM, dos embeddings e do avaliador RAGAS
├── ragas_compat.py          # timeout e paralelismo do RAGAS
├── docker-compose.yml       # Neo4j local opcional
├── eval-dataset/            # qa_dataset_90.json (90 perguntas)
├── tests/                   # testes do orquestrador
└── rags/
    ├── context-rag/
    ├── graph-rag/
    ├── hybrid-rag/
    ├── knowledge-enhanced-rag/
    ├── memory-augmented-rag/
    └── self-rag/
```

### Isolamento de dependências

O orquestrador da raiz não contém nenhuma biblioteca de RAG. Cada pipeline em `rags/` tem seu próprio ambiente Python, gerenciado com `uv`, e roda em um subprocesso isolado. Assim, um pipeline pode usar versões diferentes de bibliotecas (LangChain, LangGraph, RAGAS, Neo4j etc.) sem afetar os outros.

### Fluxo de uma execução

```text
orquestrador
  └── subprocesso no ambiente do pipeline: rags/<pipeline>/main.py
        ├── ingestão: PDFs → chunks → embeddings → Chroma (só na primeira vez)
        ├── preparação específica (grafo, BM25, agente...)
        └── benchmark_runner.run_resumable_benchmark()
              para cada pergunta pendente do dataset:
                ├── answer_question()   → resposta + contextos + tempo + tokens
                ├── evaluate_question() → 4 métricas RAGAS
                └── grava o estado e o resultado da pergunta
```

### Componentes compartilhados

| Componente | Função |
|---|---|
| `rag_provider.build_llm()` | Cria o modelo de linguagem, acessado pelo OpenRouter (padrão) ou diretamente pela OpenAI |
| `rag_provider.build_embeddings()` | Cria o modelo de embeddings, cujo provedor é escolhido de forma independente do modelo de linguagem |
| `rag_provider.build_ragas_llm()` | Cria o avaliador do RAGAS com o mesmo modelo usado na geração |
| `rags/<pipeline>/rag_settings.py` | Configuração do Chroma, extração do texto da resposta, contagem de tokens e chamada `run_ragas()` |
| Chroma | Banco vetorial persistido localmente. Cada pipeline tem sua própria coleção |

### Ingestão

Todos os pipelines usam o mesmo procedimento básico:

1. Carregam todos os `*.pdf` da pasta do corpus com `PyPDFLoader` (ou `PyPDFDirectoryLoader`).
2. Dividem o texto com `RecursiveCharacterTextSplitter`.
3. Geram embeddings e gravam os chunks no Chroma em lotes.
4. Se a coleção já existir, pulam a ingestão e reutilizam o índice.

## Comparação dos pipelines

| Pipeline | Chunk / sobreposição | Recuperação | Contextos avaliados pelo RAGAS | Geração |
|---|---|---|---|---|
| Context RAG | 800 / 100 | Chroma, top-5 | os 5 chunks recuperados | uma chamada ao LLM, restrita ao contexto |
| Graph RAG | 1000 / 200 | Chroma top-3 + grafo NetworkX | top-3 do Chroma para a pergunta | agente LangGraph com duas ferramentas |
| Hybrid RAG | 800 / 100 | BM25 (peso 0,4) + Chroma (peso 0,6), `k=3` em cada | os chunks combinados | uma chamada ao LLM |
| Knowledge-Enhanced RAG | 800 / 100 | Chroma top-5 + grafo curado no Neo4j | os 5 chunks do Chroma | chatbot com fatos do grafo e histórico da sessão no prompt |
| Memory-Augmented RAG | 800 / 100 | ferramenta de busca no Chroma, top-5 | top-5 do Chroma para a pergunta | agente com `MemorySaver` |
| Self-RAG | 800 / 100 | Chroma, top-5 | os 5 chunks recuperados | geração, autocrítica e até um refinamento |

## Detalhes de cada pipeline

### Context RAG (`rags/context-rag/`)

RAG clássico e linha de base do experimento.

- Recupera os 5 chunks mais similares à pergunta.
- Monta um prompt que instrui o modelo a responder **somente** com base no contexto recuperado. Quando a resposta não está no contexto, o modelo deve dizer "A informação não está presente no contexto."
- Faz uma única chamada ao LLM.
- Índice padrão: `./chroma_context_db_openai`, coleção `context_collection_openai`.

### Graph RAG (`rags/graph-rag/`)

Graph RAG experimental que combina busca vetorial com um grafo de conhecimento extraído por LLM.

- Chunks maiores (1000 caracteres, sobreposição de 200).
- **Construção do grafo:** na inicialização, o LLM extrai entidades e relações dos **primeiros 20 chunks** do corpus. Cada chunk é truncado em 1.500 caracteres antes da extração. O resultado é guardado em um grafo `networkx` em memória.
- **Agente LangGraph** com duas ferramentas:
  - `retrieve_graph_context`: procura no grafo entidades com os nomes das palavras da pergunta (palavras com mais de 3 letras), expande vizinhos até profundidade 2 e limita o resultado a 40 nós;
  - `retrieve_vector_context`: top-3 do Chroma.
- O prompt de sistema pede que o agente use o grafo primeiro, complemente com a busca vetorial, cite entidades e relações e **responda em português**.
- Os contextos avaliados pelo RAGAS são os 3 chunks mais similares à pergunta.
- **Não é** a implementação GraphRAG da Microsoft. O grafo é pequeno e cobre só o início do corpus.

### Hybrid RAG (`rags/hybrid-rag/`)

Combina busca lexical e busca semântica.

- `BM25Retriever` (lexical) e o retriever do Chroma (semântico), cada um com `k = 3` por padrão.
- Os dois são combinados por um `EnsembleRetriever` com pesos **0,4 (BM25)** e **0,6 (vetorial)**.
- O BM25 é construído em memória a partir de todos os chunks a cada execução.
- O prompt pede que o modelo use o contexto e diga que não sabe quando a resposta não estiver nele.

### Knowledge-Enhanced RAG (`rags/knowledge-enhanced-rag/`)

Enriquece a busca vetorial com um grafo pedagógico curado no Neo4j.

- Corpus em `data/apostilas/`, não em `docs/`.
- Recupera os 5 chunks mais similares no Chroma.
- Identifica o conceito principal da pergunta e consulta o Neo4j para obter:
  - fatos relacionados ao conceito;
  - **pré-requisitos** (relação `REQUER`);
  - **próximos conceitos** (relação `LEVA_A`).
- O grafo tem nós `:Conceito` com nome e dificuldade, por exemplo: Variáveis, Operadores, Tipos de Dados, Condicionais IF/ELSE, Switch/Case, Loops FOR/WHILE/DO-WHILE, Funções, Vetores/Arrays, Matrizes, Recursão, Ordenação, Entrada e Saída.
- O grafo é construído em uma etapa separada, por uma API do próprio pipeline. O benchmark só consulta o grafo e não o cria.
- Se o Neo4j estiver indisponível ou vazio, o pipeline registra um aviso e continua só com a busca vetorial.
- O prompt (um "professor assistente" didático) junta os trechos das apostilas, os fatos do grafo, os pré-requisitos e os próximos conceitos. Ele pede **resposta em português** e permite usar **conhecimento geral** quando os trechos não trazem a informação, o que pode reduzir `faithfulness`.
- O chatbot guarda as últimas 10 mensagens (5 pares de pergunta e resposta) por sessão. No benchmark, todas as perguntas usam a sessão `"default"`, então **o histórico das perguntas anteriores entra no prompt das seguintes**. Ao contrário do Memory-Augmented RAG, as perguntas não ficam isoladas.

### Memory-Augmented RAG (`rags/memory-augmented-rag/`)

Agente conversacional com memória.

- Agente criado com `create_agent` e uma ferramenta `retrieve_context`, que busca os 5 chunks mais similares.
- Usa `MemorySaver` do LangGraph como memória de conversa.
- No benchmark, **cada pergunta usa um `thread_id` novo**, para que as perguntas fiquem isoladas e a comparação seja justa. A memória não acumula entre perguntas.
- Os contextos enviados ao RAGAS são obtidos com uma nova busca top-5 para a pergunta. Eles podem ser diferentes dos que o agente consultou, porque o agente reformula a consulta.
- O prompt de sistema pede que o agente **responda sempre em português**.

### Self-RAG (`rags/self-rag/`)

Aproximação do Self-RAG feita só com prompts.

1. Recupera os 5 chunks mais similares e gera uma resposta restrita ao contexto.
2. Pede ao próprio LLM uma **autocrítica binária**: "A resposta está fundamentada no contexto? Responda apenas SIM ou NAO."
3. Se a crítica contiver `NAO`, faz **um único refinamento** e devolve a nova resposta.

Diferente do Self-RAG original, não há tokens de reflexão treinados nem decisão adaptativa sobre quando recuperar. Como podem acontecer até três chamadas ao LLM por pergunta, o consumo de tokens tende a ser maior.

## Observações metodológicas

- **Idioma:** as perguntas e respostas de referência do dataset estão em inglês, e o corpus está em português. O Graph RAG, o Memory-Augmented RAG e o Knowledge-Enhanced RAG recebem a instrução de responder em português. Os outros usam prompts em português, mas não fixam o idioma da resposta. Considere isso ao interpretar `answer_relevancy` e `faithfulness`.
- **Isolamento entre perguntas:** o Memory-Augmented RAG usa uma thread nova por pergunta. O Knowledge-Enhanced RAG reaproveita a sessão `"default"` e carrega até 5 pares anteriores no prompt. Os outros pipelines não guardam estado entre perguntas.
- **Contextos avaliados:** nos pipelines baseados em agente (Graph e Memory-Augmented), os contextos enviados ao RAGAS vêm de uma busca separada com a pergunta original. Os outros usam exatamente os chunks que alimentaram a geração.
- **Parâmetros diferentes:** o tamanho de chunk e o `k` variam entre pipelines (veja a tabela acima). As diferenças de desempenho refletem a arquitetura e também esses parâmetros.
- **Controle:** compare os pipelines somente com o mesmo modelo de geração, o mesmo modelo de embeddings, o mesmo corpus e os mesmos limites. Veja [Avaliação](avaliacao.md#condições-para-uma-comparação-válida).
