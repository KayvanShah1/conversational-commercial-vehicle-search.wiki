# Evaluation and observability

The evaluation design tests expected behavior rather than exact assistant wording. Each utterance runs through the real agent and MotherDuck search path, and structured outputs are checked independently of the final prose.

## Why behavior-based evaluation

An exact-string test would punish useful natural rephrasing and encourage canned responses. A prompt-only review would miss incorrect filters, stale result references, or invented numbers.

Vivi therefore records and evaluates both:

- **behavior:** action, slot changes, active filters, result IDs, records, and grounding;
- **presentation:** required concepts, forbidden language, and a natural final response.

## Case structure

Cases are JSON records with a user utterance plus explicit expectations. Depending on the scenario, an expectation can cover:

| Check | Purpose |
| --- | --- |
| Action | Verify search, details, catalog options, or direct response |
| Active filters | Verify the complete post-turn state |
| Changed slots | Verify corrections do not clear unrelated preferences |
| Result presence | Distinguish matching and zero-result behavior |
| Result preservation/exclusion | Verify cross-turn references and pagination |
| Detail count | Verify singular and plural lookup |
| Required concepts | Accept natural synonyms while checking meaning |
| Forbidden text | Detect unsafe or misleading language |
| Grounded facts | Detect changed IDs, attributes, and numeric values |

## Suites

### Core conversation suite

The core cases cover greeting, intent, slot extraction, search, corrections, preference changes, no-result behavior, catalog options, previous-result follow-ups, and unsafe requests.

### Vehicle breadth suite

The breadth cases cover every weight class and body type, all supported categories, diesel and CNG, payload conversion, budgets, pagination, more options, all-result weight lookup, complete details, and general commercial-vehicle questions.

### Voice pipeline suite

The voice cases pair each WAV with a reference utterance, expected action, and expected filters. They run through STT, the same stateful agent and MotherDuck checks, grounded response construction, and TTS. The report separates transcription exact match, WER, and CER from downstream behavior because a harmless transcription difference can still produce the correct action and filters. It also reports filter precision, recall, and F1 plus mean, p50, and p95 stage latency.

## Current results

Case counts, complete-run pass rates, timings, token use, and estimated cost change with the versioned evaluation datasets and implementation. The repository's [evaluation report](https://github.com/KayvanShah1/conversational-commercial-vehicle-search/blob/main/docs/EVALUATION.md) is therefore the single source of truth for current results.

A useful historical lesson remains: one earlier checker rejected a correct grounded response that said a vehicle was “listed in Delhi” because that phrase was missing from its accepted location vocabulary. The tool action, filters, result IDs, and catalog facts were correct. That was classified as a language-check failure and the checker vocabulary was broadened. Historical runs are not combined or rewritten to manufacture a perfect score.

## Report lifecycle

```mermaid
flowchart LR
    CASES["JSON cases"] --> HARNESS["Evaluation harness"]
    HARNESS --> AGENT["Real agent path"]
    AGENT --> CHECKS["Behavior and grounding checks"]
    CHECKS --> JSON["Timestamped JSON"]
    CHECKS --> MD["Timestamped Markdown"]
    JSON --> REVIEW["Machine inspection"]
    MD --> REVIEW["Human review"]
```

Scoring logic remains under `evals/`, with case files grouped under `evals/datasets/`. Generated evidence belongs under `data/evaluation/`. Default filenames contain the dataset name and a shared UTC timestamp so one execution’s JSON and Markdown artifacts remain identifiable.

## Per-turn observability

`TurnMetrics` separates:

- STT
- model understanding/tool selection
- catalog search or lookup
- optional validated grounded-response rephrasing
- TTS
- total server-side turn time
- recording-received-to-audio-ready proxy

`TurnUsage` records:

- LLM requests
- input tokens
- cached-input tokens
- output tokens
- reasoning tokens
- total tokens
- input audio duration
- synthesized character count
- provider/model route
- estimated USD and INR list cost

The same structured values feed logs, the Streamlit sidebar, and evaluation artifacts. This avoids competing timing implementations.

## OpenAI Agents SDK traces

Tracing is optional observability. Groq still performs model inference; `OPENAI__API_KEY` is used only to export Agents SDK traces when `AGENT_RUNTIME__TRACING_ENABLED=true`.

The trace shape depends on the entry point:

| Entry point | Trace shape in the OpenAI dashboard |
| --- | --- |
| Streamlit app or direct `VehicleSearchSession` use | One `vehicle_search_turn` trace per turn. Every turn in the same conversation uses the same `group_id` (the session ID), so the dashboard can filter and group the conversation instead of leaving unrelated spans scattered across the project. |
| `analysis/agent_smoke_test.py` | One outer `vehicle_search_chat` trace contains the smoke conversation, with turn-level runner and tool spans nested beneath it. The script flushes pending traces before exit. |

Each turn also attaches the turn number and provider as trace metadata. Set `AGENT_RUNTIME__TRACE_INCLUDE_SENSITIVE_DATA=false` for normal use; enabling it may export user input, model output, and tool data. Trace export introduces a small asynchronous network and serialization cost, but it does not add an inference call. Traces appear in the OpenAI dashboard under **Logs → Traces** for the project associated with the configured key.

Tracing requires both the opt-in flag and an OpenAI project key. Settings validation fails early when tracing is enabled without the key, while ordinary Groq-only use needs neither.

## Voice latency boundary

The required voice metric is speech end to first audio back. Streamlit’s built-in audio chat input does not emit a browser speech-stop timestamp to Python; it uploads a completed recording. Groq TTS returns a complete WAV rather than streaming bytes.

The implemented `recording_received_to_audio_ready_ms` therefore measures:

```text
server receives completed recording
→ STT
→ agent and catalog
→ complete synthesized WAV generated
```

It excludes browser recording/upload time, rendering, and playback, and is not first streamed byte. Exact measurement requires a custom client event plus streaming audio transport. The UI and evaluation report label this boundary as `Recording received → audio ready`.

## Cost interpretation

Costs are equivalent public-list-price estimates for the successful model and voice routes. They support route comparison and rough capacity planning, but they are not invoices.

The estimate excludes:

- free-tier discounts or zero-cost usage
- database and hosting costs
- negotiated pricing
- retry overhead outside recorded usage
- production support and observability

The USD/INR conversion assumption is explicit in code and repository documentation so the result is reproducible.

## Failure classification

Evaluation failures should be separated into:

1. **behavior failures:** wrong action, filter, state update, or result;
2. **grounding failures:** invented or changed catalog facts;
3. **language-check failures:** correct behavior expressed outside accepted vocabulary;
4. **provider failures:** timeout, HTTP 429, or exhausted route capacity;
5. **environment failures:** credentials, database state, browser permission, or network.

Only the first two indicate incorrect agent logic. The report retains all categories so availability problems cannot be silently counted as passes and wording mismatches cannot be mistaken for fabricated data.

## Running evaluations responsibly

Live suites consume provider quota and query the configured catalog. Run the core suite first, use focused case selection while diagnosing, and run the breadth suite when a complete submission result is required. Never combine passing cases from separate partial attempts into one claimed run.

Voice evaluation must use audio the operator is authorized to send to the configured STT provider.
