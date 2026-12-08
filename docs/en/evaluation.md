# Evaluation

[Versão em português](../pt-BR/avaliacao.md) · [Back to start](../../README.en.md)

This page describes how the experiment evaluates the pipelines: the question dataset, the evaluation procedure, the metrics, and the data recorded for each answer.

> To run or replicate the benchmark, see the [`benchmarking-rags-dataset`](https://github.com/RSPLE/benchmarking-rags-dataset) repository.

## Evaluation dataset

The `eval-dataset/qa_dataset_90.json` dataset holds **90 questions** with reference answers, all on programming logic and algorithms. Each item has four fields:

| Field | Description |
|---|---|
| `id` | Stable identifier, `Q001` to `Q090` |
| `question` | Question in English, in a colloquial technical tone |
| `ground_truth` | Reference answer paraphrased from the source book (2 to 5 sentences) |
| `source_book` | Portuguese title of the edition consulted, with an English gloss in brackets |

Example:

```json
{
  "id": "Q001",
  "question": "What does 'programming logic' mean in simple words?",
  "ground_truth": "It is the correct use of the laws of thought and organized reasoning processes applied to creating computer programs, with the goal of producing valid and coherent solutions that properly solve the proposed problems.",
  "source_book": "Lógica de programação (André Luiz Villar Forbellone) [Programming Logic]"
}
```

### How the dataset was built

1. Direct reading of the relevant chapters of each source book.
2. Questions written in the same style as the projects' original 10 questions.
3. Reference answers **paraphrased**, never copied verbatim from the books.
4. The source book recorded in `source_book`.
5. A check that each question can be answered from the corpus alone.
6. A check that no question repeats or trivially rephrases another.

The dataset raises the number of questions from the original projects' 10 to 90. With only 10 questions, the metrics varied widely from one run to the next. The per-book distribution is in [Corpus](corpus.md#questions-per-book).

## Evaluation procedure

Each pipeline answers the 90 questions **one at a time**, independently of the other pipelines. For each question:

1. The pipeline retrieves passages from the corpus and generates an answer.
2. The response time and tokens of that step are measured.
3. RAGAS scores the question, the answer, the retrieved passages (contexts), and the reference answer.
4. The question counts as done only after all four metrics are computed.

Each question is evaluated once per pipeline. If an attempt fails, the question is retried later without repeating the ones that already succeeded. Results from different dataset versions are never mixed.

## Metrics

### Quality (RAGAS)

| Metric | What it measures | Inputs |
|---|---|---|
| `faithfulness` | Whether the answer's claims are supported by the retrieved contexts | answer + contexts |
| `answer_relevancy` | Whether the answer is relevant to the question | question + answer |
| `context_precision` | Whether relevant contexts appear in the top positions | contexts + reference |
| `context_recall` | How much of the reference answer the contexts cover | contexts + reference |

The RAGAS evaluator uses the **same provider and language model** as generation and the evaluated pipeline's own embeddings.

### Cost and performance

| Metric | What it measures |
|---|---|
| `answer_response_time_seconds` | Time to generate the answer |
| `answer_input_tokens` | Input tokens used in generation |
| `answer_output_tokens` | Output tokens used in generation |
| `answer_total_tokens` | Sum of input and output tokens |

Time and tokens measure **answer generation only**. The RAGAS evaluator's calls are not included.

## Recorded data

For each pipeline, results go into a table with one row per completed question:

| Columns | Source |
|---|---|
| `id`, `question`, `ground_truth`, `source_book` | dataset |
| `faithfulness`, `answer_relevancy`, `context_precision`, `context_recall` | RAGAS |
| `answer_response_time_seconds`, `answer_input_tokens`, `answer_output_tokens`, `answer_total_tokens` | generation measurements |

Because `source_book` sits next to the metrics, results can be analyzed by source book as well as by pipeline.

## Conditions for a valid comparison

Comparing pipelines is valid only when they all use:

- the same generation model;
- the same embedding model;
- the same corpus (the seven books in [`books/`](../../books/));
- the same dataset version;
- the same token and time limits.

Even under these conditions, some parameters belong to each architecture, such as chunk size and the number of retrieved chunks. See the [methodological notes](pipelines.md#methodological-notes).
