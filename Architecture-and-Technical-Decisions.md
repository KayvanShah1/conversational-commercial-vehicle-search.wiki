# Architecture and technical decisions

This page explains the system boundaries, why they exist, and which interfaces would change in production. The design deliberately uses one bounded agent; “components” describe responsibilities, not a chain of model calls.

## Design goals

1. Preserve explicit user constraints across natural multi-turn conversation.
2. Prevent generated SQL, arbitrary database access, and invented vehicle facts.
3. Keep every recommendation inspectable in data.
4. Support voice without hiding transcripts, state, latency, or failure boundaries.
5. Remain small enough to explain, operate, and extend confidently.

## Runtime architecture

```mermaid
flowchart TB
    subgraph Client["Streamlit client"]
        INPUT["Text or microphone input"]
        CARDS["Conversation, result cards and metrics"]
        AUDIO["Browser audio playback"]
    end

    subgraph Voice["Voice boundary"]
        STT["Groq Whisper STT"]
        TTS["Groq Orpheus TTS"]
    end

    subgraph Runtime["VehicleSearchSession"]
        AGENT["One Vivi agent"]
        TOOLS["Three typed catalog tools"]
        STATE["ConversationState + SQLiteSession"]
        VALIDATE["Grounded response validator"]
        ROUTES["Bounded key/model fallback"]
    end

    subgraph Catalog["Application-owned catalog path"]
        SEARCH["Parameterized filters"]
        RANK["Deterministic ranking"]
        DB[("MotherDuck vehicles")]
    end

    INPUT -->|audio| STT --> AGENT
    INPUT -->|text| AGENT
    AGENT <--> STATE
    AGENT --> TOOLS
    AGENT <--> ROUTES
    TOOLS --> SEARCH --> DB
    DB --> RANK --> TOOLS
    TOOLS --> VALIDATE --> CARDS
    VALIDATE --> TTS --> AUDIO
```

## Seven identifiable components

| Component | Current implementation | Production seam |
| --- | --- | --- |
| Voice interface | Streamlit microphone and text composer | Streaming web or mobile client |
| Speech to text | File-based Groq Whisper request | Streaming STT with confidence and endpointing |
| Understanding | One Agents SDK agent with typed tools | Capacity-backed model behind the same schemas |
| Catalog and search | Parameterized MotherDuck queries and deterministic ranking | Indexed search service with bounded connections |
| Response and TTS | Grounded composer, validator, and batched WAV synthesis | Streaming response/TTS gateway |
| Conversation state | Typed state plus SDK SQLite session | Redis or another concurrent state store |
| Evaluation | JSON case suites, reports, and structured timings | Pinned CI evaluations and production telemetry |

## Code organization

The source tree follows capability and failure boundaries rather than adding framework layers:

| Package | Owns |
| --- | --- |
| `agent/` | Agent definition and instructions |
| `models/` | Shared typed state, tool arguments, results, and telemetry |
| `tools/` | Model-facing validation and the three catalog operations |
| `search/` | Parameterized queries, hard-filter checks, ranking, and result retrieval |
| `response/` | Deterministic composition and grounded natural-response validation |
| `runner/` | Session lifecycle, turn orchestration, retries, traces, and usage accounting |
| `voice/` | STT, TTS, audio batching, and provider-specific failures |

Each package exports a small stable surface from `__init__.py`. There is no generic repository or service layer because search is the catalog's only consumer. Typed function registries are used where presentation behavior varies; one-use wrapper classes are avoided.

## Decision 1: typed tools and deterministic SQL

**Chosen:** the model selects an operation and supplies typed arguments. Application code constructs parameterized SQL, applies every hard filter, ranks valid rows, and checks each returned record against the active constraints.

**Rejected:** generated SQL or a general-purpose database tool.

Budgets, fuel types, locations, body types, payloads, and GVW limits are hard constraints. They must be testable independently of model prose. The chosen boundary also prevents arbitrary schema exploration, modification, and data extraction.

The trade-off is explicit: adding a new hard filter requires a schema and query change. That is preferable to allowing a language model to invent a filter or silently reinterpret one.

## Decision 2: one bounded agent

**Chosen:** one Vivi agent chooses among search, detail lookup, and catalog-options tools.

**Rejected:** separate intent, slot, selector, response, and critic agents.

Three domain operations do not justify serial model calls or additional hand-off state. Deterministic code already provides the “critic” behavior where correctness matters: filter validation, result validation, numeric grounding, and a bounded tool-repair count.

## Decision 3: model reasoning at two seams

The model reasons at two controlled points:

1. infer the user's intent and typed slot update;
2. optionally phrase a comparison or detail answer over tool-returned records.

It does not own SQL construction, state merging, ranking, hard-filter enforcement, catalog values, or numeric validation.

Ordinary search results use deterministic composition and stop after the tool. Detail and comparison turns may use one post-tool language pass so the answer sounds natural. A candidate response is accepted only when its required facts remain present and ordered and every number is grounded. Otherwise the deterministic fallback is returned.

If a no-tool response names one of the current result labels, the runner rejects that ungrounded attempt and retries once with the details tool required. General side questions stay tool-free, while a specific listing cannot bypass the catalog boundary. Usage includes both attempts.

GPT-OSS may report reasoning tokens without an explicit reasoning-effort setting. A larger global reasoning budget is not assumed to improve this system: it adds latency and tokens and can increase tool-call variability. It is justified only for a measured failure class, such as grounded multi-record explanation, when evaluation gains outweigh the latency and schema-error cost.

## Decision 4: cascaded voice pipeline

**Chosen:** recorded audio → STT → text agent/search → TTS → complete WAV.

**Rejected:** an opaque speech-to-speech model.

The cascade exposes the transcript, typed filters, returned records, tool call, latency, token usage, and response validation. It costs more latency than a realtime speech-to-speech system but is considerably easier to test and defend.

The interface is replaceable: streaming STT can still produce text for the same agent session, while streaming TTS can consume the same grounded response.

## Decision 5: scoped MotherDuck connections

Each catalog operation opens one read-only connection, reuses it for all SQL in that operation, and closes it through the shared context manager.

A process-global DuckDB connection was rejected because Streamlit sessions can execute concurrently and should not share an unbounded mutable connection. Passing a connection through agent state would also couple language orchestration to database lifecycle.

At higher traffic, this boundary becomes a bounded connection pool or a small read service. The typed tool and search-result interfaces need not change.

## Ranking

Search first applies all active hard filters. Ranking can only order records inside that valid candidate set.

The default ranking signals are:

| Signal | Base weight |
| --- | ---: |
| Purpose fit | 30% |
| Papers verified | 15% |
| Budget proximity | 15% |
| Fewer kilometres driven | 15% |
| Condition | 15% |
| Newer year | 10% |

Signals that are not meaningful for the current request are zeroed and the remaining weights are normalized. The UI displays the resulting `RankingBreakdown` per listing so the ordering can be defended from data rather than generated explanation.

## Model and provider fallback

The runtime starts a turn on the last successful route. Retryable failures make one bounded pass through the configured Groq keys and models. STT and TTS independently retain the last successful key for their model and rotate on rate-limit failures.

This is a demo-availability mechanism, not a substitute for capacity planning. If all routes fail, Vivi returns a recoverable error and does not manufacture a search result.

## What changes first at production scale

At 100,000 conversations per month, the first bottleneck is external model capacity and long-tail latency, not a 1,000-row SQL query.

Priority order:

1. purchase defined-capacity model routes and add provider circuit-breaker telemetry;
2. stream STT and TTS;
3. move SQLite conversation history to a concurrent store with retention limits;
4. use a bounded catalog connection pool or read service and cache low-cardinality options;
5. run pinned-model evaluation in CI and maintain separate canary cases for provider changes.

## Interview defence

### If STT hears “S” instead of “Ace”

The transcript enters the same typed intent/slot path. If “S” becomes a model constraint, exact filtering returns no matches rather than silently substituting Ace. A production enhancement would add catalog-aware normalization with confidence and confirmation between STT and tool execution.

### Why these three ranked first

The answer is the numeric ranking table in the UI: each listing exposes its purpose, verification, budget, kilometres-driven, condition, year, and total scores. The prose is not the evidence.

### Which component is replaced first

Replace free-provider routing with a capacity-backed model gateway. It already implements the Agents SDK model interface, so search, ranking, response validation, and UI contracts remain unchanged.

### Where to recover the first 200 ms

Warm or pool catalog connections to remove repeated remote setup from common turns. For detail questions that do not benefit from natural rephrasing, a requested-field composer can also avoid the optional post-tool language call.
