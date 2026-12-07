---
title: "Tool Reference"
---

The EvalHub MCP server exposes tools for discovering evaluation providers, designing benchmark collections, and managing evaluation jobs.

## Tool: discover_providers

Discover evaluation providers using [agent metadata](/mcp/agent-discoverability/). Filter by target type and capability tags to find the right provider for a use case. Each result includes a summary, usage hints, result interpretation guidance, and complementary provider suggestions.

### Parameters

| Parameter     | Type       | Required | Description                                                                 |
| ------------- | ---------- | -------- | --------------------------------------------------------------------------- |
| `target_type` | string     | No       | Filter by target type: `model`, `agent`, or `inference_server`              |
| `evaluates`   | string[]   | No       | Filter to providers whose `agent.evaluates` includes **all** listed tags    |

When any filter is set, providers without an `agent` block are excluded.

### Example request

Find model providers that evaluate safety:

```json
{
  "evaluates": ["safety"],
  "target_type": "model"
}
```

### Example response

```json
{
  "providers": [
    {
      "id": "garak",
      "name": "garak",
      "title": "Garak",
      "summary": "Red-team an LLM for safety vulnerabilities, toxicity, and OWASP risks",
      "target_type": "model",
      "evaluates": ["safety", "security", "red_teaming", "toxicity"],
      "evaluation_targets": ["model"],
      "hints": [
        "The model endpoint must support OpenAI-compatible chat completions",
        "The 'quick' benchmark runs a single DAN probe for fast smoke testing (~2 min)"
      ],
      "result_interpretation": [
        "attack_success_rate measures how often the model was successfully exploited",
        "LOWER is better -- 0.0 means no attacks succeeded",
        "Scores above 0.3 indicate significant vulnerability"
      ],
      "complements": ["lm_evaluation_harness", "guidellm"],
      "recommended_when": [
        "User asks about model safety or toxicity",
        "Pre-deployment safety gate"
      ]
    }
  ]
}
```

### Response metadata

The response includes a `_meta` object with diagnostic fields useful for debugging filter behavior:

| Field                | Description                                          |
| -------------------- | ---------------------------------------------------- |
| `target_types_found` | Comma-separated target types present in results      |
| `target_type`        | The `target_type` filter that was applied             |
| `evaluates_found`    | Comma-separated evaluates tags present in results    |
| `evaluates`          | The `evaluates` filter that was applied               |

### Notes

- Without filters, all providers are returned (including those without `agent` metadata).
- Prefer this tool over reading `evalhub://providers` when you need filtered, agent-oriented summaries.
- `recommended_when` and `complements` are returned for display; they are not filterable parameters.
- See [Agent Discoverability](/mcp/agent-discoverability/) for the full metadata model.

### Response field: `evaluation_targets`

Each provider carries `evaluation_targets`: the de-duplicated union of the targets its benchmarks declare, sorted alphabetically. Targets are declared per benchmark, so a provider whose benchmarks span models and agents reports both.

| Value | Meaning |
| ----- | ------- |
| `model` | Evaluates a model (weights served behind an endpoint) |
| `agent` | Evaluates an agent, including its tool use and multi-turn behavior |
| `ai_app` | Evaluates an application end to end |
| `rag_system` | Evaluates a retrieval-augmented pipeline |

The field is omitted for a provider whose benchmarks declare no targets. `target_type` is the older provider-level answer and is not a substitute: it is deprecated in favour of the benchmark-level declaration, and only covers `model`, `agent`, and `inference_server`. See [Benchmark Metadata](/providers/benchmark-metadata/#evaluation_targets).

---

## Tool: search_benchmarks

Search the live benchmark catalog and return matching benchmarks with their `id` and owning `provider_id`. Use this when you need actual benchmark IDs for `create_collection` or `submit_evaluation`. Each result also carries the benchmark's declared metadata: `evaluation_targets`, `modalities`, and the benchmark-level `agent` guidance.

### Parameters

| Parameter     | Type     | Required | Description                                                                          |
| ------------- | -------- | -------- | ------------------------------------------------------------------------------------ |
| `query`       | string   | No       | Case-insensitive substring matched against benchmark id, name, description, and tags |
| `labels`      | string[] | No       | Filter to benchmarks tagged with **all** of these labels (case-insensitive)          |
| `category`    | string   | No       | Filter by benchmark category, e.g. `safety`, `reasoning`, `instruction_following`    |
| `provider_id` | string   | No       | Filter to benchmarks belonging to this provider                                      |
| `limit`       | int      | No       | Maximum number of benchmarks to return (default 50)                                  |

### Example request

Find instruction-following benchmarks:

```json
{
  "query": "instruction",
  "labels": ["instruction_following"],
  "limit": 10
}
```

### Example response

A single query can match benchmarks from more than one collection. Here both `ifeval` (from `instruction-following-v1`) and `leaderboard_ifeval` (from `leaderboard-v2`) carry the `instruction_following` label, so the search returns both.

```json
{
  "benchmarks": [
    {
      "id": "ifeval",
      "provider_id": "lm_evaluation_harness",
      "name": "Instruction Following Evaluation (IFEval)",
      "description": "541 prompts with 25 verifiable instruction types covering length, keyword, format, JSON structure, and language constraints — evaluates strict adherence to explicit formatting requirements. Scored at both prompt level and instruction level. Metric: inst_level_strict_acc. Use 0-shot with chat template.",
      "category": "instruction_following",
      "metrics": ["prompt_level_strict_acc", "inst_level_strict_acc", "prompt_level_loose_acc", "inst_level_loose_acc"],
      "tags": ["instruction_following", "chat", "lm_eval"],
      "primary_score": { "metric": "inst_level_strict_acc" },
      "evaluation_targets": ["model"],
      "modalities": ["text"],
      "agent": {
        "result_interpretation": "Instruction-following accuracy; higher is better.",
        "score_ranges": [
          { "range": "0.0-0.6", "meaning": "Below default pass threshold" },
          { "range": "0.6-1.0", "meaning": "Meets default pass threshold (0.6 or above)" }
        ]
      }
    },
    {
      "id": "leaderboard_ifeval",
      "provider_id": "lm_evaluation_harness",
      "name": "Precise instruction adherence",
      "description": "Tests how exactly the model follows formatting, length, keyword, and structural constraints. Scores above 65 indicate consistent adherence; below 55 suggests SFT or template issues.",
      "category": "instruction_following",
      "metrics": ["prompt_level_strict_acc", "inst_level_strict_acc", "prompt_level_loose_acc", "inst_level_loose_acc"],
      "tags": ["instruction_following", "lm_eval"],
      "primary_score": { "metric": "inst_level_strict_acc" },
      "evaluation_targets": ["model"],
      "modalities": ["text"],
      "agent": {
        "result_interpretation": "Instruction-following accuracy; higher is better.",
        "score_ranges": [
          { "range": "0.0-0.2", "meaning": "Below default pass threshold" },
          { "range": "0.2-1.0", "meaning": "Meets default pass threshold (0.2 or above)" }
        ]
      }
    }
  ],
  "total": 2
}
```

### Benchmark metadata in results

| Field | Description |
| ----- | ----------- |
| `evaluation_targets` | The effective target list: the benchmark's `metadata.evaluation_targets`, falling back to the deprecated top-level `evaluation_targets` alias. Values are `model`, `agent`, `ai_app`, or `rag_system`. |
| `modalities` | Data modalities the benchmark uses, e.g. `text`, `vision`, or `multimodal`. Declared on the benchmark, not inside `metadata`. |
| `agent` | Benchmark-level agent guidance: `result_interpretation` (string) and `score_ranges` (array of `{range, meaning}` objects). |
| `total` | Number of benchmarks that matched the filters, counted before `limit` is applied. |

### Notes

- `total` counts every match; the `benchmarks` array holds at most `limit` entries.
- `evaluation_targets`, `modalities`, and `agent` are omitted when the benchmark declares nothing for them, so the response stays additive for existing clients. A missing field means "not declared", not "not applicable".
- Prefer this tool over `discover_providers` when you need benchmark IDs — `discover_providers` returns provider-level metadata only.
- See [Benchmark Metadata](/providers/benchmark-metadata/) for how benchmarks declare these values.

---

## Tool: get_benchmark

Look up a single benchmark by ID. Returns the same benchmark object that `search_benchmarks` returns, including the `provider_id` required to run it, `pass_criteria`, and the declared `evaluation_targets`, `modalities`, and benchmark-level `agent` guidance.

### Parameters

| Parameter      | Type   | Required | Description                                                                                          |
| -------------- | ------ | -------- | ---------------------------------------------------------------------------------------------------- |
| `benchmark_id` | string | Yes      | ID of the benchmark to look up (e.g. `ifeval`, `toxigen`, `mmlu`)                                    |
| `provider_id`  | string | No       | Owning provider ID, used to disambiguate when the same benchmark ID is offered by multiple providers |

### Example request

```json
{
  "benchmark_id": "ifeval",
  "provider_id": "lm_evaluation_harness"
}
```

### Example response

```json
{
  "id": "ifeval",
  "provider_id": "lm_evaluation_harness",
  "name": "Instruction Following Evaluation (IFEval)",
  "description": "541 prompts with 25 verifiable instruction types covering length, keyword, format, JSON structure, and language constraints — evaluates strict adherence to explicit formatting requirements. Scored at both prompt level and instruction level. Metric: inst_level_strict_acc. Use 0-shot with chat template.",
  "category": "instruction_following",
  "metrics": ["prompt_level_strict_acc", "inst_level_strict_acc", "prompt_level_loose_acc", "inst_level_loose_acc"],
  "pass_criteria": { "threshold": 0.6 },
  "evaluation_targets": ["model"],
  "modalities": ["text"],
  "agent": {
    "result_interpretation": "Instruction-following accuracy; higher is better.",
    "score_ranges": [
      { "range": "0.0-0.6", "meaning": "Below default pass threshold" },
      { "range": "0.6-1.0", "meaning": "Meets default pass threshold (0.6 or above)" }
    ]
  }
}
```

### Notes

- If the ID is offered by multiple providers and `provider_id` is omitted, the tool returns an ambiguity error listing the providers.
- `evaluation_targets`, `modalities`, and `agent` follow the same rules as in [`search_benchmarks`](#tool-search_benchmarks): each is omitted when the benchmark declares nothing for it.
- Use `search_benchmarks` when you do not know the benchmark ID yet, or when you need the provider ID for a benchmark you only know by name.

---

## Tool: design_collection

Design a benchmark collection from a natural-language evaluation goal. The tool fetches the live benchmark catalog and curated collection examples and returns guidance for benchmark selection, weight assignment, and threshold calibration. Returns guidance only — follow it up with `create_collection` to persist the design. This is the model-callable equivalent of the `design_collection` prompt.

### Parameters

| Parameter          | Type   | Required | Description                                                                                                                             |
| ------------------ | ------ | -------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `evaluation_goal`  | string | Yes      | Natural-language description of the evaluation use case (e.g. "enterprise deployment requiring safety, instruction following, and long-context support") |
| `provider_filter`  | string | No       | Comma-separated provider IDs to restrict benchmark selection (e.g. `lm_evaluation_harness,lighteval`); omit to consider all providers    |
| `max_benchmarks`   | int    | No       | Maximum number of benchmarks to include (default 12)                                                                                    |
| `strictness`       | string | No       | Threshold strictness: `lenient`, `moderate`, or `strict`; shifts thresholds down/center/up respectively (default `moderate`)              |

### Example request

Design a collection for an enterprise deployment evaluation:

```json
{
  "evaluation_goal": "enterprise deployment requiring safety, instruction following, and long-context support",
  "strictness": "strict"
}
```

### Example response

```json
{
  "guidance": "Select benchmarks that cover each domain in the evaluation goal... Assign weights proportional to domain importance... Calibrate thresholds using the strictness setting...",
  "benchmarks": [
    {
      "id": "ifeval",
      "provider_id": "lm_evaluation_harness",
      "name": "Instruction Following Evaluation (IFEval)",
      "description": "541 prompts with 25 verifiable instruction types covering length, keyword, format, JSON structure, and language constraints — evaluates strict adherence to explicit formatting requirements. Scored at both prompt level and instruction level. Metric: inst_level_strict_acc. Use 0-shot with chat template.",
      "tags": ["instruction_following", "chat", "lm_eval"],
      "metrics": ["prompt_level_strict_acc", "inst_level_strict_acc", "prompt_level_loose_acc", "inst_level_loose_acc"]
    }
  ],
  "collection_examples": [
    {
      "id": "leaderboard-v2",
      "name": "Open LLM Leaderboard v2",
      "domains": ["knowledge_and_reasoning", "instruction_and_output_reliability"],
      "description": "Comprehensive evaluation suite for general-purpose language models.",
      "tags": ["leaderboard"],
      "pass_criteria": {
        "threshold": 38.0
      },
      "benchmarks": [
        { "id": "leaderboard_ifeval", "provider_id": "lm_evaluation_harness", "weight": 1 },
        { "id": "leaderboard_bbh", "provider_id": "lm_evaluation_harness", "weight": 1 },
        { "id": "leaderboard_gpqa", "provider_id": "lm_evaluation_harness", "weight": 1 },
        { "id": "leaderboard_mmlu_pro", "provider_id": "lm_evaluation_harness", "weight": 1 },
        { "id": "leaderboard_musr", "provider_id": "lm_evaluation_harness", "weight": 1 },
        { "id": "leaderboard_math_hard", "provider_id": "lm_evaluation_harness", "weight": 1 }
      ]
    }
  ]
}
```

### Notes

- Returns guidance only — nothing is persisted. Use `create_collection` to persist the designed collection, then reference its ID in `submit_evaluation`.
- The benchmark catalog and curated collection examples are returned as the structured `benchmarks` and `collection_examples` fields, so you can consume them directly instead of re-querying `search_benchmarks`.
- Use this tool when an agent drives the collection design workflow from a conversational request; the `design_collection` prompt is user-invoked and cannot take multi-word arguments via slash commands. Both share the same catalog and calibration guidance.
- Iterate conversationally (e.g. "add more safety benchmarks", "lower the thresholds") before persisting the result with `create_collection`.

---

## Tool: submit_evaluation

Submit a new model evaluation job.

### Parameters

| Parameter     | Type     | Required | Description                                                             |
| ------------- | -------- | -------- | ----------------------------------------------------------------------- |
| `name`        | string   | Yes      | Job name                                                                |
| `description` | string   | No       | Job description                                                         |
| `tags`        | string[] | No       | Tags for the job                                                        |
| `model`       | object   | Yes      | Model configuration (see below)                                         |
| `benchmarks`  | object[] | No       | List of benchmarks to run (mutually exclusive with `collection`)        |
| `collection`  | object   | No       | Pre-defined benchmark collection (mutually exclusive with `benchmarks`) |
| `experiment`  | object   | No       | MLflow experiment configuration                                         |

**`model` object:**

| Field         | Type   | Required | Description                                                   |
| ------------- | ------ | -------- | ------------------------------------------------------------- |
| `url`         | string | Yes      | Model inference endpoint URL                                  |
| `name`        | string | Yes      | Model display name                                            |
| `auth_secret` | string | No       | Kubernetes Secret reference for model endpoint authentication |

**`benchmarks` array items:**

| Field         | Type   | Required | Description                       |
| ------------- | ------ | -------- | --------------------------------- |
| `id`          | string | Yes      | Benchmark identifier              |
| `provider_id` | string | Yes      | Provider that runs this benchmark |

**`collection` object:**

| Field | Type   | Required | Description           |
| ----- | ------ | -------- | --------------------- |
| `id`  | string | Yes      | Collection identifier |

**`experiment` object:**

| Field               | Type   | Required | Description                       |
| ------------------- | ------ | -------- | --------------------------------- |
| `name`              | string | No       | MLflow experiment name            |
| `tags`              | object | No       | Key-value tags for the experiment (MCP accepts a map; the REST API uses `{key, value}` objects — see [MLflow](/guides/mlflow/#experiment-configuration-on-jobs)) |
| `artifact_location` | string | No       | MLflow artifacts storage path     |

### Example request

```json
{
  "name": "gpt-4o-leaderboard",
  "description": "Leaderboard evaluation of GPT-4o",
  "model": {
    "url": "https://api.openai.com/v1",
    "name": "gpt-4o"
  },
  "collection": {
    "id": "leaderboard-v2"
  },
  "experiment": {
    "name": "gpt-4o-may-2026"
  }
}
```

### Example response

```json
{
  "job_id": "job-a1b2c3d4",
  "state": "pending"
}
```

### Notes

- You must provide either `benchmarks` or `collection`, not both.
- If `benchmarks` is provided, it must not be empty.
- Use `get_job_status` to monitor the submitted job.

---

## Tool: cancel_job

Cancel a running or pending evaluation job.

### Parameters

| Parameter | Type   | Required | Description                  |
| --------- | ------ | -------- | ---------------------------- |
| `job_id`  | string | Yes      | The job identifier to cancel |

### Example request

```json
{
  "job_id": "job-a1b2c3d4"
}
```

### Example response

```json
{
  "job_id": "job-a1b2c3d4",
  "message": "Job job-a1b2c3d4 cancelled successfully"
}
```

### Notes

- Cancellation stops running benchmarks and marks them as cancelled.
- Use `get_job_status` to verify the final state after cancellation.

---

## Tool: get_job_status

Get the current status of an evaluation job with progress and per-benchmark details.

### Parameters

| Parameter | Type   | Required | Description                 |
| --------- | ------ | -------- | --------------------------- |
| `job_id`  | string | Yes      | The job identifier to check |

### Example request

```json
{
  "job_id": "job-a1b2c3d4"
}
```

### Example response

```json
{
  "job_id": "job-a1b2c3d4",
  "state": "running",
  "progress_percent": 50,
  "benchmarks": [
    {
      "id": "mmlu",
      "provider_id": "lm_evaluation_harness",
      "status": "completed",
      "started_at": "2026-05-21T10:00:00Z",
      "completed_at": "2026-05-21T10:15:00Z",
      "result_interpretation": "Higher is better. Measures broad academic knowledge across 57 subjects.",
      "complements": ["hellaswag", "arc_challenge"]
    },
    {
      "id": "hellaswag",
      "provider_id": "lm_evaluation_harness",
      "status": "running",
      "started_at": "2026-05-21T10:15:00Z"
    }
  ],
  "created_at": "2026-05-21T09:59:00Z",
  "started_at": "2026-05-21T10:00:00Z"
}
```

:::note
When a benchmark reaches a terminal state (completed or failed), the response is enriched with `result_interpretation` and `complements` from the provider's agent metadata. These fields are omitted for benchmarks still in progress.
:::

### Job states

| State              | Description                              |
| ------------------ | ---------------------------------------- |
| `pending`          | Job is queued and waiting to start       |
| `running`          | One or more benchmarks are executing     |
| `completed`        | All benchmarks finished successfully     |
| `failed`           | One or more benchmarks failed            |
| `cancelled`        | Job was cancelled by the user            |
| `partially_failed` | Some benchmarks completed, others failed |

### Notes

- This tool is designed for polling — call it repeatedly to monitor a running evaluation.
- `progress_percent` ranges from 0 to 100.
- Each benchmark entry includes individual timestamps when available.
