---
title: "IBM CLEAR Adapter"
---

The IBM CLEAR adapter integrates [IBM CLEAR](https://github.com/IBM/CLEAR) (Comprehensive LLM Error Analysis and Reporting) with the eval-hub evaluation service using the evalhub-sdk framework adapter pattern.

## Overview

CLEAR runs an agentic, step-by-step pipeline over JSON traces (for example MLflow-style agent traces). It uses an LLM-as-judge to identify recurring failure patterns and writes a structured report.

### Key Features

- **Agentic evaluation pipeline**: Multi-step LLM-as-judge analysis of agent interaction traces
- **Failure pattern detection**: Identifies and clusters recurring error patterns across runs
- **Trace-native input**: Processes MLflow-style JSON agent traces directly
- **Structured reporting**: Outputs `clear_results.json` with categorised issue statistics and scores
- **Flexible inference backends**: LiteLLM (default) or direct OpenAI-compatible endpoints

### Supported Trace Formats

- MLflow agent traces (JSON)
- LangGraph agent traces
- Any JSON trace format conforming to the CLEAR input schema

## Architecture

The adapter resolves where traces live, runs the CLEAR agentic pipeline, reads `clear_results.json`, maps CLEAR statistics into `JobResults` / `EvaluationResult` metrics, reports progress to the eval-hub sidecar, and optionally pushes artifacts to MLflow or an OCI bundle.

**Workflow:**

1. **Input traces** — Prefers `/test_data` or `/data` when eval-hub has staged data from S3 (`test_data_ref`), or set `parameters.data_dir` to a directory of `*.json` traces. Alternatively, fetch traces from an MLflow experiment with `parameters.mlflow_traces_experiment_name` (requires `MLFLOW_TRACKING_URI`).
2. **Configuration** — Parameters select `eval_model_name`, `provider: openai`, and evaluation settings. The `judge` Secret pair selects the connection, falling back to `model.url` and the primary Secret key.
3. **Execution** — CLEAR prepares trace data and runs the step-by-step agentic pipeline.
4. **Output** — Metrics (interactions, issues, agent scores) are returned to eval-hub; `clear_results.json` is persisted under the run output. Result upload via `callbacks.mlflow.save()` uses JobSpec `experiment_name` when set; otherwise CLEAR applies `parameters.mlflow_experiment_name` before calling `save()`.

## Quick Start

### Running Locally

```bash
export EVALHUB_MODE=local
export EVALHUB_JOB_SPEC_PATH=meta/job.json
# Point at a directory of agent trace JSON files
export EVALHUB_DATA_DIR=./my-traces

python main.py
```

### Running on Kubernetes

Submit a job through the eval-hub API using provider `ibm-clear` and benchmark `agentic-evaluation`.

**Traces from S3:**

1. Upload trace files to `s3://my-bucket/traces/`
2. Configure the job's `test_data_ref.s3` field
3. The adapter auto-discovers `*.json` files under `/test_data` inside the pod

**Traces from MLflow:**

1. Set `MLFLOW_TRACKING_URI` on the runtime
2. Set `parameters.mlflow_traces_experiment_name` (or `mlflow_traces_experiment_id`) on the job
3. Optionally filter with `mlflow_traces_filter`, `mlflow_traces_run_id`, or `mlflow_traces_max_results`

Job `experiment.name` (JobSpec `experiment_name`) is the preferred experiment for CLEAR **results**. If it is unset, CLEAR copies `parameters.mlflow_experiment_name` onto the JobSpec before `callbacks.mlflow.save()`, so a parameter-only job can still create an MLflow run. `parameters.mlflow_traces_experiment_name` is separate and controls where **input traces** are fetched. See the [MLflow guide](/guides/mlflow/#clear-traces-in-results-out).

## Pre-recorded data

Use the `agentic-evaluation` benchmark to score a saved agent trace. Put a CLEAR-compatible JSON trace, such as [this example](https://github.com/eval-hub/eval-hub-contrib/blob/main/adapters/clear/examples/input-traces/tr-236907d3019ea2a5f8e81baeb258753b.json), on your test data source. For a PVC, put the file at the root of the claim in the job's namespace.

The sample is organized around a `trace_id` and a list of `spans`. Each span records an operation's inputs, outputs, timing, and status. A `parent_span_id` links it to the enclosing operation. Use this span-based format for CLEAR.

Set `test_data_ref.type` to `pre_recorded_data` and `parameters.eval_model_name` to the judge's model ID. Use `provider: openai` and `inference_backend: endpoint` in the benchmark parameters for an OpenAI-compatible judge. To omit `model.url`, reference a model-auth Secret containing `judge_url` and `judge_api-key`. The judge still needs to be reachable from the evaluation pod. See [Using Custom Data](/guides/custom-data/#pre-recorded-data).

### Example request with a PVC

This request assumes the job's namespace contains the `clear-traces` PVC with a CLEAR JSON trace and the `clear-judge-auth` Secret with the judge URL and API key. See the [supported storage sources](/guides/custom-data/#pre-recorded-data) for other ways to provide the trace.

```json
{
  "name": "clear-pre-recorded-evaluation",
  "model": {
    "name": "my-judge-model",
    "auth": {
      "secret_ref": "clear-judge-auth"
    }
  },
  "benchmarks": [
    {
      "id": "agentic-evaluation",
      "provider_id": "ibm-clear",
      "test_data_ref": {
        "type": "pre_recorded_data",
        "pvc": {
          "claim_name": "clear-traces"
        }
      },
      "parameters": {
        "eval_model_name": "my-judge-model",
        "inference_backend": "endpoint",
        "provider": "openai"
      }
    }
  ]
}
```

## Model-auth Secret and judge routing

Use the shared [Secret setup](/guides/model-authentication/#scenario-4-multi-model-secrets);
model URLs and API keys do not belong in `parameters`.

- Select the judge with `eval_model_name` and `provider: openai`. Both `litellm`
  and `endpoint` backends use `judge_api-key` / `judge_url`.
- Legacy `endpoint_url`, `inference_url`, `judge_url`, and `judge_api_key`
  parameters are ignored. Connection overrides in `eval_model_params` are
  removed; generation options are retained.
- CLEAR sets the framework's `OPENAI_API_KEY` from Secret resolution. Native
  RITS/Watsonx authentication requires separate sidecar support.

See the shared [migration and image requirements](/guides/model-authentication/#migration-from-inline-connection-parameters).

## Configuration Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `data_dir` | string | Directory containing `*.json` trace files |
| `eval_model_name` | string | LLM judge model name (e.g. `openai/gpt-4o`) |
| `provider` | string | Use `openai` for Secret-backed OpenAI-compatible routing |
| `agent_framework` | string | Agent framework used to generate traces (e.g. `langgraph`) |
| `observability_framework` | string | Observability framework (e.g. `mlflow`) |
| `inference_backend` | string | `litellm` (default) or `endpoint` |
| `mlflow_traces_experiment_name` | string | MLflow experiment name to fetch input traces from |
| `mlflow_traces_experiment_id` | string | MLflow experiment id to fetch input traces from (alternative to name) |
| `mlflow_traces_filter` | string | Optional MLflow trace search filter |
| `mlflow_traces_run_id` | string | Optional run id filter for traces |
| `mlflow_traces_max_results` | int | Max traces to fetch (default `500`) |
| `mlflow_experiment_name` | string | Fallback result-upload experiment when JobSpec `experiment_name` is unset (CLEAR copies it onto the JobSpec before `callbacks.mlflow.save()`) |

## Provider Details

| Field | Value |
| --- | --- |
| Provider ID | `ibm-clear` |
| Benchmark ID | `agentic-evaluation` |

## Source

- **Adapter**: [eval-hub-contrib/adapters/clear](https://github.com/eval-hub/eval-hub-contrib/tree/main/adapters/clear)
- **Upstream**: [IBM/CLEAR](https://github.com/IBM/CLEAR)
