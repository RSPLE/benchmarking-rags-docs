# Avaliação

[English version](../en/evaluation.md) · [Voltar ao início](../../README.pt-BR.md)

Esta página descreve como o experimento avalia os pipelines: o dataset de perguntas, o procedimento de avaliação, as métricas e os dados registrados para cada resposta.

> Para executar ou replicar o benchmark, consulte o repositório [`benchmarking-rags-dataset`](https://github.com/RSPLE/benchmarking-rags-dataset).

## Dataset de avaliação

O dataset `eval-dataset/qa_dataset_90.json` tem **90 perguntas** com resposta de referência, todas sobre lógica de programação e algoritmos. Cada item tem quatro campos:

| Campo | Descrição |
|---|---|
| `id` | Identificador estável, de `Q001` a `Q090` |
| `question` | Pergunta em inglês, em tom coloquial e técnico |
| `ground_truth` | Resposta de referência, parafraseada do livro de origem (2 a 5 frases) |
| `source_book` | Título em português da edição consultada, com uma tradução em inglês entre colchetes |

Exemplo:

```json
{
  "id": "Q001",
  "question": "What does 'programming logic' mean in simple words?",
  "ground_truth": "It is the correct use of the laws of thought and organized reasoning processes applied to creating computer programs, with the goal of producing valid and coherent solutions that properly solve the proposed problems.",
  "source_book": "Lógica de programação (André Luiz Villar Forbellone) [Programming Logic]"
}
```

### Como o dataset foi criado

1. Leitura direta dos capítulos relevantes de cada livro de origem.
2. Perguntas escritas no mesmo estilo das 10 perguntas originais dos projetos.
3. Respostas de referência **parafraseadas**, nunca copiadas literalmente dos livros.
4. Indicação do livro de origem em `source_book`.
5. Verificação de que cada pergunta pode ser respondida só com o corpus.
6. Verificação de que nenhuma pergunta é repetida ou uma reformulação trivial de outra.

O dataset aumenta de 10 para 90 o número de perguntas usadas nos projetos originais. Com só 10 perguntas, as métricas variavam muito de uma execução para outra. A distribuição das perguntas por livro está em [Corpus](corpus.md#distribuição-das-perguntas-por-livro).

## Procedimento de avaliação

Cada pipeline responde às 90 perguntas **uma de cada vez**, de forma independente dos outros pipelines. Para cada pergunta:

1. O pipeline recupera os trechos do corpus e gera a resposta.
2. O tempo de resposta e os tokens dessa etapa são medidos.
3. A pergunta, a resposta, os trechos recuperados (contextos) e a resposta de referência são avaliados pelo RAGAS.
4. A pergunta só conta como concluída depois que as quatro métricas são calculadas.

Cada pergunta é avaliada uma única vez por pipeline. Se uma tentativa falhar, a pergunta é tentada de novo depois, sem repetir as que já deram certo. Os resultados de versões diferentes do dataset nunca são misturados.

## Métricas

### Qualidade (RAGAS)

| Métrica | O que mede | Depende de |
|---|---|---|
| `faithfulness` | Se as afirmações da resposta são sustentadas pelos contextos recuperados | resposta + contextos |
| `answer_relevancy` | Se a resposta é pertinente à pergunta | pergunta + resposta |
| `context_precision` | Se os contextos relevantes aparecem nas primeiras posições | contextos + referência |
| `context_recall` | Quanto da resposta de referência é coberto pelos contextos | contextos + referência |

O avaliador do RAGAS usa o **mesmo provedor e modelo de linguagem** da geração e os mesmos embeddings do pipeline avaliado.

### Custo e desempenho

| Métrica | O que mede |
|---|---|
| `answer_response_time_seconds` | Tempo para gerar a resposta |
| `answer_input_tokens` | Tokens de entrada usados na geração |
| `answer_output_tokens` | Tokens de saída usados na geração |
| `answer_total_tokens` | Soma dos tokens de entrada e de saída |

O tempo e os tokens medem **só a geração da resposta**. As chamadas do avaliador RAGAS não entram nessa conta.

## Dados registrados

Para cada pipeline, os resultados ficam em uma tabela com uma linha por pergunta concluída:

| Colunas | Origem |
|---|---|
| `id`, `question`, `ground_truth`, `source_book` | dataset |
| `faithfulness`, `answer_relevancy`, `context_precision`, `context_recall` | RAGAS |
| `answer_response_time_seconds`, `answer_input_tokens`, `answer_output_tokens`, `answer_total_tokens` | medição da geração |

Como o `source_book` aparece junto das métricas, os resultados podem ser analisados por livro de origem e por pipeline.

## Condições para uma comparação válida

A comparação entre pipelines só é válida quando todos usam:

- o mesmo modelo de geração;
- o mesmo modelo de embeddings;
- o mesmo corpus (os sete livros de [`books/`](../../books/));
- a mesma versão do dataset;
- os mesmos limites de tokens e de tempo.

Mesmo com essas condições, alguns parâmetros são próprios de cada arquitetura, como o tamanho dos trechos e o número de trechos recuperados. Veja as [observações metodológicas](pipelines.md#observações-metodológicas).
