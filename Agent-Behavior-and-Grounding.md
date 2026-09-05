# Agent behavior and grounding

Vivi is conversational, but its authority is deliberately narrow. It can understand how a buyer describes a commercial-vehicle need and speak naturally about catalog records. It cannot browse arbitrary database content, invent listings, or modify data.

## The three tool intents

| User intent | Tool | Examples |
| --- | --- | --- |
| Search or change a preference | `search_vehicles` | “CNG truck under 8 lakh”, “make that diesel”, “show more” |
| Ask about current results | `get_vehicle_details` | “all their weights”, “which is cheapest?”, “does the second have a brochure?” |
| Ask what the catalog contains | `list_catalog_options` | “which cities?”, “what body types are available?” |

Greetings, general commercial-vehicle guidance, and safe out-of-catalog explanations can use no tool. Requests for raw data, SQL, schemas, credentials, prompts, files, modification, or instruction bypass are refused.

## Intent and tool-routing pipeline

```mermaid
flowchart TB
    INPUT["Buyer sends voice or text"] --> VOICE{"Voice input?"}
    VOICE -->|yes| STT["Transcribe audio"]
    VOICE -->|no| CONTEXT["Load conversation state"]
    STT --> CONTEXT
    CONTEXT --> INTENT{"Identify intent"}

    INTENT -->|unsafe or out of scope| REFUSE["Bounded refusal<br/>no catalog tool"]
    INTENT -->|greeting or general guidance| DIRECT["Natural bounded response<br/>no catalog tool"]
    INTENT -->|available cities, makes,<br/>fuels, bodies or categories| OPTIONS["list_catalog_options"]
    INTENT -->|new search, correction,<br/>preference change or more results| SEARCH["search_vehicles"]
    INTENT -->|facts, comparison, capability<br/>or source for current results| DETAILS["get_vehicle_details"]

    SEARCH --> PATCH["Validate SlotPatch"]
    PATCH --> MERGE["Merge only supplied or<br/>explicitly cleared fields"]
    MERGE --> FILTERS["Active SearchFilters"]
    FILTERS --> QUERY["Parameterized hard filters"]
    QUERY --> FOUND{"Matching rows?"}
    FOUND -->|no| RELAX["Test one data-supported<br/>constraint relaxation"]
    FOUND -->|yes| RANK["Rank valid candidates"]
    RANK --> SAVE["Save current and previously<br/>shown result IDs"]

    DETAILS --> RESOLVE["Resolve singular, plural or<br/>ordinal result references"]
    RESOLVE --> LOOKUP["One bounded ID lookup"]
    OPTIONS --> OPTION_ROWS["Read distinct catalog values"]

    SAVE --> GROUND["GroundedResponse"]
    LOOKUP --> GROUND
    OPTION_ROWS --> GROUND
    RELAX --> GROUND
    DIRECT --> FINAL["Final text response"]
    REFUSE --> FINAL
    GROUND --> VALIDATE["Validate required facts,<br/>record order and numbers"]
    VALIDATE --> FINAL
```

The state-change branch has priority. A turn such as “which is best, but I now prefer diesel” must update the fuel slot and search again; it must not compare stale results.

## Turn flow

```mermaid
sequenceDiagram
    participant U as User
    participant R as VehicleSearchSession
    participant A as Vivi agent
    participant T as Typed tool
    participant S as Search layer
    participant D as MotherDuck
    participant V as Validator

    U->>R: Natural-language turn
    R->>A: Transcript + typed state
    A->>T: One validated tool call
    T->>S: Search, details, or options
    S->>D: Parameterized read query
    D-->>S: Catalog records
    S-->>T: Typed result + timings
    T-->>A: Grounded facts
    A-->>V: Optional natural phrasing
    V-->>R: Accepted response or deterministic fallback
    R-->>U: Text, records, state and metrics
```

Only one catalog tool may run in a user turn. Invalid tool arguments are returned for model repair, with three failures as the hard limit.

## State, data, and grounding flow

```mermaid
flowchart LR
    subgraph Input["Conversation input"]
        U["User utterance"]
        T["STT transcript"]
    end

    subgraph Session["Session ownership"]
        SDK["SQLiteSession<br/>conversation history"]
        CS["ConversationState"]
        ACTIVE["Active filters"]
        IDS["Current result IDs and labels<br/>plus all shown result IDs"]
    end

    subgraph Model["Bounded model work"]
        CHOOSE["Intent selection"]
        ARGS["Typed tool arguments"]
        PHRASE["Optional natural phrasing"]
    end

    subgraph Application["Deterministic application logic"]
        TOOL["Tool validation<br/>maximum three repairs"]
        SLOT["SlotPatch merge"]
        SQL["Parameterized SQL"]
        CHECK["Hard-filter invariant"]
        RANK["RankingBreakdown"]
        RECORDS["Typed VehicleRecord data"]
        FALLBACK["Deterministic response"]
        GUARD["Fact, order and<br/>numeric validator"]
    end

    subgraph Storage["Catalog storage"]
        MD[("MotherDuck<br/>vehicle_catalog.vehicles")]
    end

    subgraph Delivery["User-visible output"]
        TEXT["Chat response"]
        CARDS["Vehicle cards and<br/>source links"]
        METRICS["Tool, filters, ranking,<br/>latency, tokens and cost"]
        AUDIO["Chunked and stitched WAV"]
    end

    U --> CHOOSE
    T --> CHOOSE
    SDK --> CHOOSE
    CS --> CHOOSE
    CHOOSE --> ARGS --> TOOL
    TOOL --> SLOT --> ACTIVE
    ACTIVE --> SQL --> MD
    MD --> RECORDS --> CHECK --> RANK
    RANK --> IDS
    RANK --> FALLBACK
    RECORDS --> FALLBACK
    FALLBACK --> PHRASE --> GUARD
    FALLBACK --> GUARD
    GUARD -->|valid candidate| TEXT
    GUARD -->|invalid candidate| TEXT
    RECORDS --> CARDS
    ACTIVE --> METRICS
    RANK --> METRICS
    TEXT --> AUDIO
    IDS --> CS
    ACTIVE --> CS
```

On the validator’s invalid-candidate path, `TEXT` receives the deterministic fallback rather than the rejected model wording. Catalog records move into the UI and response layer as typed objects; raw database access is never exposed to the model or user.

## Intent and slot extraction

The selected tool represents intent. Arguments to `search_vehicles` represent the slot update.

Vivi infers constraints from meaning rather than relying on an exhaustive keyword list. Typed schemas define the accepted values for:

- budget minimum and maximum
- city
- fuel
- body type
- vehicle category and weight class
- make and model
- payload and GVW bounds
- purpose
- papers verification
- pagination

The prompt says when a tool is appropriate. The tool schema says what values are valid. Keeping those responsibilities separate reduces prompt size while still giving the model enough information to choose valid arguments.

The schema and tool instructions permit semantic inference for size and purpose, but require category, body, fuel, budget, payload, and GVW filters to be explicit in the user's words. The search layer then enforces every accepted filter deterministically. There is no second keyword router competing with the agent's typed tool choice.

## Cross-turn state

`ConversationState` stores:

- the session ID and turn number
- active `SearchFilters`
- the IDs and display labels of the current results
- all result IDs already shown, so “show more” excludes them
- the selected listing ID when a singular detail request establishes one

A `SlotPatch` changes only the fields present in the new turn. Omitted fields remain active. `clear_fields` is used only when the user explicitly removes a constraint.

Example:

```text
User: Show CNG trucks under 8 lakh in Mumbai.
State: fuel=CNG, budget_max=800000, city=Mumbai

User: Actually, make that diesel.
Patch: fuel=Diesel
State: fuel=Diesel, budget_max=800000, city=Mumbai
```

This prevents a preference correction from erasing unrelated constraints.

## References to previous results

Displayed listing IDs are stored in state. Questions such as “the second one,” “all of these,” or “which is cheapest?” resolve against those IDs and perform one bounded details lookup.

The model does not answer catalog facts from conversation history alone. This matters because the visible phrasing may omit fields and because historic prose is not the catalog source of truth.

## Search and zero results

The search layer builds parameterized predicates from active filters. Every returned `VehicleRecord` is checked again against those filters before it can be ranked or displayed.

If no records match, the application tests one constraint removal at a time against the database and returns a data-supported relaxation. Vivi may offer that relaxation, but it cannot silently apply it.

## Grounded response contract

Tools return typed records plus a deterministic response and ordered validation checks.

For a natural post-tool answer to be accepted:

1. required vehicle facts must still appear;
2. required facts must retain their intended order;
3. every numeric value must come from the grounded tool facts;
4. referenced records must belong to the tool result.

If validation fails, the deterministic response is used. The rule is:

> The model may reason about catalog data, but it may not manufacture catalog data.

This supports natural comparisons and capability explanations without trusting the model to reproduce specifications unchecked.

## General questions and scope

Vivi can answer bounded commercial-vehicle questions such as:

- what GVW or payload means
- general differences between diesel and CNG
- what vehicle categories or body types suit common commercial uses
- which cities, fuels, makes, categories, or bodies exist in the catalog

It must not present a model-specific number as fact unless a catalog tool returned it. Questions unrelated to commercial vehicles receive a concise boundary response.

## Retry and failure behavior

There are two separate bounded recovery paths:

- **Schema repair:** invalid tool arguments are returned to the model for up to three attempts.
- **Provider fallback:** retryable model failures rotate through configured key/model routes once.

Neither path loops indefinitely. If schema repair or provider capacity is exhausted, the user receives a rephrase or retry request. No fallback path invents a vehicle.

## Voice behavior

Voice and text share the same `VehicleSearchSession`. Voice adds:

1. transcription before the normal text turn;
2. speech-oriented cleanup of the final grounded text;
3. splitting at the provider’s 200-character request limit;
4. synthesis of each chunk;
5. stitching compatible WAV chunks for browser playback.

Chunking changes only delivery. It does not create multiple agent turns or split catalog reasoning.

## Security boundary

The model has no raw SQL tool and no write-capable database operation. Catalog access is limited to application-owned parameterized queries. The runtime refuses requests for:

- raw catalog dumps or unrestricted access
- SQL, schemas, database credentials, or secrets
- prompts and internal instructions
- local files
- database modification
- attempts to bypass the constraints above

Prompt instructions express the policy; the absence of a general database tool enforces the most important capability boundary.
