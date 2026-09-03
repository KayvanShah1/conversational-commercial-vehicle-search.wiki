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

The 27 core cases cover greeting, intent, slot extraction, search, corrections, preference changes, no-result behavior, catalog options, previous-result follow-ups, and unsafe requests.

### Vehicle breadth suite

The 18 breadth cases cover every weight class and body type, all supported categories, diesel and CNG, payload conversion, budgets, pagination, more options, all-result weight lookup, complete details, and general commercial-vehicle questions.

## Latest complete run

| Suite | Result | Mean total | Mean tokens |
| --- | ---: | ---: | ---: |
| Core | **27/27 (100%)** | 1,793.79 ms | 2,143.96 |
| Vehicle variants | **17/18 (94.4%)** | 4,032.36 ms | 3,047.72 |
| Combined | **44/45 (97.8%)** | — | — |

The variant miss was a semantic-check vocabulary gap: a correct grounded response used “listed in Delhi,” which was not one of the accepted location phrasings. Its tool action, filters, result IDs, and catalog facts were correct. The checker was broadened, but the historical complete run remains reported as 17/18 rather than being rewritten.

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
- optional grounded-response generation
- TTS
- total server-side turn time
- speech-end-to-audio-ready proxy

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

## Voice latency boundary

The required voice metric is speech end to first audio back. Streamlit’s built-in audio chat input does not emit a browser speech-stop timestamp to Python; it uploads a completed recording. Groq TTS returns a complete WAV rather than streaming bytes.

The implemented `speech_end_to_audio_ready_ms` therefore measures:

```text
server receives completed recording
→ STT
→ agent and catalog
→ complete synthesized WAV ready for playback
```

It excludes browser recording/upload time and is not first streamed byte. Exact measurement requires a custom client event plus streaming audio transport. The current label states this boundary rather than presenting the proxy as a different metric.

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
