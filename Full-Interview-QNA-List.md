Read them to prepare answers in this pattern:
> **Choice → reason → trade-off → production replacement**

## Read in this order

1. [Assignment and rubric](</C:/Users/Kayvan/Projects/Take Home Assignments/conversational-commercial-vehicle-search/docs/assignment/README.md>)

   Focus on:

   - Presentation requirements
   - Evaluation rubric
   - Automatic score caps
   - Shared Q&A questions

2. [Technical decisions](</C:/Users/Kayvan/Projects/Take Home Assignments/conversational-commercial-vehicle-search/docs/TECHNICAL_DECISIONS.md>)

   This is the most important interview document. Be able to defend every row under “Decisions at a glance.”

3. [Evaluation](</C:/Users/Kayvan/Projects/Take Home Assignments/conversational-commercial-vehicle-search/docs/EVALUATION.md>)

   Remember:

   - 51/52 overall
   - 98.1%
   - Voice: 5/6
   - Average voice latency: 5.32 seconds
   - TTS was the largest mean stage
   - The failed case was retained honestly

4. [Data generation](</C:/Users/Kayvan/Projects/Take Home Assignments/conversational-commercial-vehicle-search/docs/DATA_GENERATION.md>)

   Understand what comes from manufacturer references and what remains synthetic.

5. [Main README](</C:/Users/Kayvan/Projects/Take Home Assignments/conversational-commercial-vehicle-search/README.md>)

   Use this for the product summary, setup and repository walkthrough.

## Answers to prepare

### What did you build?

> I built Vivi, a voice-first search assistant for used commercial vehicles. It converts spoken English or Hinglish into typed search constraints, searches a MotherDuck catalog, ranks only eligible vehicles and returns a grounded text and audio response. It also maintains conversation state for corrections and follow-up questions.

### Why use one agent?

> The application has only three semantic operations: vehicle search, vehicle details and catalog options. A multi-agent system would add more model calls, latency and possible routing disagreement without providing a useful capability here. I kept one bounded agent and separated deterministic responsibilities in normal Python modules.

### Why SQL instead of embeddings?

> The important requirements are structured constraints such as budget, city, fuel, payload and body type. SQL expresses those constraints exactly and keeps the results inspectable. Embeddings would be useful for unstructured descriptions or brochure retrieval, but they are not the right primary mechanism for enforcing numerical filters.

### How do you guarantee hard constraints?

> The model supplies typed tool arguments, but it never writes SQL. Application code builds parameterized SQL, applies every active filter and then checks the returned rows again. Ranking happens only after eligibility, so ranking cannot rescue a vehicle that exceeds the budget or violates another hard constraint.

### How do you prevent hallucinated facts?

> Search responses are composed from returned catalog records. Detail and comparison answers may use a natural-language pass, but the application validates the required vehicle identifiers and numerical values. If the generated answer changes or drops a required fact, Vivi uses the deterministic fallback.

Be honest about the limitation:

> This protects catalog facts. It does not prove that subjective buying advice is globally optimal.

### How do corrections work?

> The application stores authoritative search state separately from conversational history. A refinement sends only the fields changed in the current turn. For example, “diesel nahi, CNG” updates fuel while preserving the budget, city and purpose.

### What happens after zero results?

> Vivi reports that no exact match was found and can identify a constraint whose relaxation produces a valid result. A failed search does not overwrite the last valid result IDs, so the user can still refer to the previous vehicles afterward.

### Why did these vehicles rank first?

> First, every displayed vehicle satisfies the hard filters. The ranking then combines purpose fit, paper verification, budget proximity, kilometres driven, condition and year. The UI exposes the numerical score breakdown, so the evidence comes from data rather than generated prose.

### Why use STT → agent → TTS?

> The cascaded design makes the transcript, extracted filters, database results and latency of each stage inspectable. Speech-to-speech could be faster and more natural, but it would make the assignment’s correctness and evaluation requirements harder to demonstrate.

### How was the system evaluated?

> The evaluator runs the real agent and MotherDuck search path. It measures executed behaviour rather than exact sentence wording: selected tool, arguments, state changes, result IDs, facts, latency, tokens and estimated cost. The recorded result was 51 of 52 cases, or 98.1%.

### What caused the failed evaluation?

> The spoken city was resolved as Bangalore while the catalog expected Bengaluru. Exact filtering returned no result. I retained the failure because weakening the expected value or substituting another run would hide a genuine limitation.

### Where does latency come from?

> The recorded voice loop averaged 5.32 seconds. TTS was the largest mean stage at 2.65 seconds, and the first catalog request incurred a five-second cold connection. I would first warm or pool catalog connections, then stream STT and TTS to improve perceived latency.

### What breaks first at 100,000 conversations per month?

> Provider quotas and long-tail model latency would fail before searching a 1,000-row catalog. I would first purchase defined capacity and add circuit breakers. Then I would stream speech, move session state from SQLite to Redis, pool database connections and run pinned-model evaluations in CI.

## Product and scope

**1. What did you build?**  
I built Vivi, a voice-first assistant for searching used commercial vehicles. It converts English or Hinglish requests into typed constraints, searches a catalog, ranks valid matches and returns grounded text and audio responses.

**2. What problem does Vivi solve?**  
Commercial-vehicle buyers often describe needs conversationally: budget, cargo, route and fuel preference. Vivi converts that language into an inspectable vehicle search without requiring buyers to understand catalog fields.

**3. Who is the target user?**  
A buyer or fleet operator looking for used commercial vehicles who may prefer speaking over completing a complex filter form.

**4. Why make it voice-first?**  
Voice suits users who are mobile, less comfortable with long forms or naturally mix English and Hindi. Text and voice still use the same agent and state, so voice does not create a separate search path.

**5. What is included?**  
Voice capture, STT, intent and slot extraction, deterministic catalog search, ranking, conversation state, grounded responses, TTS, evaluation and telemetry.

**6. What is intentionally out of scope?**  
Payments, dealer communication, authentication, real marketplace inventory, financing decisions, mobile applications and production infrastructure.

**7. Why Streamlit?**  
It provides a fast single-process demonstration with microphone input, chat history, result cards and playback. For production I would separate the frontend from an API service.

**8. What is the strongest part of the project?**  
The correctness boundary. The model interprets language, but application code owns SQL, filtering, ranking, state transitions and factual validation.

---

## End-to-end flow

**9. Walk me through one voice request.**  
The browser records audio and sends the completed file to the server. STT produces a transcript, the agent selects one typed tool, application code searches the catalog, a grounded response is produced, TTS generates WAV audio and the browser plays it.

**10. What are the seven required components?**

1. Voice interface  
2. Speech-to-text  
3. Understanding agent  
4. Catalog and search  
5. Response and text-to-speech  
6. Conversation state  
7. Evaluation and latency measurement

**11. Are these seven separate services?**  
No. They are responsibility boundaries within one process. Clear boundaries make the components explainable and replaceable without prematurely operating seven services.

**12. Why keep it in one process?**  
The assignment values a working, understandable demo. A distributed system would introduce deployment, networking and failure complexity without improving the evaluated user flow.

**13. What happens after STT?**  
The transcript is sent to the same text-agent path used by typed messages. The agent sees the current filters and conversation history and chooses at most one tool.

**14. What happens after the tool executes?**  
The tool stores the grounded result and prepares a factual response. Ordinary searches can stop with deterministic composition; selected detail responses may receive a validated natural-language pass.

---

## Live demo

**15. What should the demo sequence be?**

1. Initial Hinglish search  
2. Fuel correction  
3. Follow-up about the second vehicle  
4. Deliberate zero-result request

**16. Why this order?**  
It builds complexity gradually. The follow-up must happen before the zero-result request so “second one” still refers to the visible successful result set.

**17. What does the first turn prove?**  
It proves Hinglish understanding, budget extraction, purpose inference, typed tool selection and catalog search.

**18. What does the correction prove?**  
It proves that Vivi can update only the fuel constraint while preserving the rest of the search state.

**19. What does the follow-up prove?**  
It proves previous-result reference resolution and requested-field retrieval. Vivi resolves “second one” to a saved listing ID and returns only payload and GVW.

**20. What does the zero-result turn prove?**  
It proves that Vivi does not invent or silently broaden results when the requested combination does not exist.

**21. What if the live provider fails?**  
I would acknowledge the failure, show the recoverable UI state and use saved evaluation evidence or screenshots to explain the verified path. I would not pretend a cached response was live.

**22. What if voice fails but text works?**  
I would use typed input as a temporary fallback and clearly state that the voice path failed. Under the rubric that still loses some demo points, but transparent recovery is better than hiding the failure.

---

## Agent architecture

**23. Why one agent?**  
The domain has only three semantic operations. Multiple agents would add model calls, latency, hand-offs and possible routing disagreement without adding useful capability.

**24. What tools does the agent have?**

- `search_vehicles`
- `get_vehicle_details`
- `list_catalog_options`

**25. What does `search_vehicles` do?**  
It starts a search, refines current constraints or retrieves additional unseen results.

**26. What does `get_vehicle_details` do?**  
It retrieves requested fields, full details, comparisons or capability information for vehicles already returned.

**27. What does `list_catalog_options` do?**  
It lists available cities, makes, categories, fuels, bodies, purposes or vehicle types. It does not search for matching listings.

**28. Why separate catalog options from search?**  
“Which cities are available?” is a metadata question, not a vehicle search. Separating it avoids returning irrelevant vehicle results.

**29. Why not use an intent-classifier agent first?**  
That would add an extra model round trip and create two opportunities for disagreement. The executed tool already represents the observed intent.

**30. Why not use a planner and critic?**  
The workflow is short and bounded. Typed tools, Pydantic validation and deterministic application checks provide stronger guarantees at lower latency.

**31. What does the model own?**  
Semantic tool choice, extraction of changed constraints and limited natural phrasing over facts already returned.

**32. What does application code own?**  
SQL, hard filters, ranking, state merging, result IDs, catalog facts, numeric validation and deterministic fallback responses.

**33. Why use the OpenAI Agents SDK with Groq?**  
The Agents SDK supplies tools, hooks, sessions and run orchestration. Groq provides the OpenAI-compatible model endpoint used for inference.

**34. Which model was used in the reproduced runs?**  
The main model was `openai/gpt-oss-120b`. Configured fallback routes also include smaller GPT-OSS and Qwen models across available Groq keys.

**35. Why not depend heavily on Qwen fallbacks?**  
Tool-calling reliability varied. In production I would pin evaluated model versions, monitor each route separately and run canary evaluations before changing routing.

---

## Search and SQL

**36. Why use SQL instead of embeddings?**  
The core requirements are structured constraints such as price, city, fuel, payload and body type. SQL enforces them exactly, while similarity search cannot guarantee numerical or categorical constraints.

**37. Could embeddings still help?**  
Yes, for brochure retrieval, fuzzy descriptions or unstructured dealer notes. They should complement structured filtering, not replace it.

**38. Does the model generate SQL?**  
No. It supplies typed tool arguments. Application code builds parameterized SQL from a fixed field whitelist.

**39. How do you prevent SQL injection?**  
User values are bound as query parameters, and the model cannot supply table names, columns or arbitrary SQL.

**40. How are hard constraints enforced?**  
Application code applies them in SQL and then checks every returned record against the active filters before display.

**41. Why recheck rows after SQL?**  
It creates a defensive invariant at the application boundary. A query regression cannot silently place an invalid vehicle into the UI.

**42. Can ranking override a filter?**  
No. Ranking sees only eligible rows.

**43. Why return three vehicles?**  
Three options are enough for a readable voice and UI comparison. The user can request more results afterward.

**44. What happens when the user asks for more?**  
`mode="more"` preserves active filters and excludes IDs already shown so pagination does not repeat the first page.

**45. What is the difference between `new`, `refine` and `more`?**

- `new`: start from empty search state
- `refine`: patch the existing constraints
- `more`: preserve constraints and exclude shown IDs

**46. How do route searches work?**  
The current design uses the origin as the listing or pickup city. Full route planning is outside scope.

**47. Can Vivi search two cities simultaneously?**  
Not reliably in the current schema because city and most other constraints are scalar values. Proper support requires list-valued fields, `IN` filtering, state semantics and evaluation cases.

**48. Can it search for diesel or CNG together?**  
The current fuel field is single-valued. Supporting OR semantics requires a list-valued typed field rather than converting one value into another.

---

## Ranking

**49. How does ranking work?**

- Purpose fit: 30%
- Verified papers: 15%
- Budget proximity: 15%
- Fewer kilometres driven: 15%
- Condition: 15%
- Newer year: 10%

**50. Why is purpose weighted highest?**  
A vehicle that fits the intended work is more useful than one that merely looks attractive on price or age.

**51. What happens when the user does not provide a ranking signal?**  
Its weight becomes zero and the remaining active weights are normalized.

**52. How can you prove why a result ranked first?**  
The UI exposes the numerical score breakdown for every returned listing. The explanation comes from those values, not generated prose.

**53. Why include paper verification in ranking?**  
It is a useful trust signal. It influences ordering without excluding unverified listings unless the user explicitly requests verified papers.

**54. Is kilometres driven the same as mileage?**  
No. Kilometres driven is the odometer reading. Mileage usually means fuel efficiency such as km/l or km/kg, which the catalog does not contain.

**55. What if the user asks for the best-mileage vehicle?**  
Vivi should say fuel-efficiency data is unavailable. It must not substitute the lowest odometer reading.

**56. Why does the presentation say “lower mileage”?**  
That wording is outdated and should be changed to “fewer kilometres driven” before presenting. Do not repeat “mileage” aloud.

---

## Zero-result behaviour

**57. What happens when no vehicle matches?**  
Vivi returns a plain sentence stating that it found no exact match. It does not return a nearly matching vehicle as though it met the request.

**58. Does Vivi automatically relax constraints?**  
No. It may suggest one relaxation that produces a valid result, but the original search remains unchanged until the user approves the change.

**59. How is the relaxation selected?**  
The application tests removing one active constraint at a time and identifies a useful relaxation with real matching results.

**60. Why not let the model invent a relaxation?**  
The model may suggest something that still produces no results. Testing against the catalog keeps the suggestion actionable.

**61. Why preserve previous results after a failed search?**  
A failed search should change the answer but should not erase the last useful result set. This lets the user ask a later question about the previously shown vehicles.

**62. What if every relaxation still returns nothing?**  
Vivi should report no exact match without pretending it has a useful alternative.

---

## Conversation state

**63. What state is stored?**  
Active filters, changed fields, last result IDs, shown result IDs, selected vehicle, result labels and turn number.

**64. How are corrections handled?**  
The tool sends only values changed in the current turn. `merge_slot_patch` applies those changes to the authoritative filter state.

**65. How does “second one” work?**  
The application maps the ordinal reference to the second saved result ID and retrieves its catalog record.

**66. What happens if there is no previous second result?**  
The system should ask for clarification instead of guessing a vehicle.

**67. Why distinguish chat history from domain state?**  
Chat history provides conversational context. Domain state provides authoritative filters and identifiers that application code can validate.

**68. Where is chat history stored?**  
The Agents SDK message history is stored in SQLite by session ID. Streamlit keeps the currently rendered messages, cards and audio in its active session state.

**69. Can a user resume the conversation after closing the session?**  
The database retains SDK history, but the current UI does not provide a session-resume selector or fully reconstruct the visible application state. Durable user-facing resume remains production work.

**70. Is generated audio permanent?**  
Audio remains playable during the active Streamlit session because it is stored with the rendered message. It is not currently a durable media archive after the session ends.

---

## Details and follow-ups

**71. Why use a details tool when the model saw the card already?**  
The tool retrieves an authoritative record for the referenced listing and requested fields. Relying on conversational prose could return stale, incomplete or altered facts.

**72. Does a follow-up run the search again?**  
No. `get_vehicle_details` retrieves the referenced saved listing. It does not repeat the vehicle search.

**73. Why return only requested fields?**  
It keeps the answer concise and matches the user’s question. The typed fields argument limits the response to requested catalog attributes.

**74. How are similar field names handled?**  
The tool description instructs the model to map synonymous or similar wording to declared catalog fields. Application code still accepts only valid field enum values.

**75. Why not hardcode every synonym?**  
A growing regex list becomes brittle and duplicates semantic reasoning. Hardcoded normalization remains appropriate for deterministic entity cleanup, not general intent routing.

**76. What happens when the user asks for all details?**  
The details tool uses its all-details mode and returns every supported catalog field for the selected vehicle.

**77. How are plural references handled?**  
The details tool has scope information for one vehicle, named vehicles or all visible results. It retrieves the correct record set before composing the answer.

---

## Grounding and hallucination prevention

**78. How do you prevent invented vehicle facts?**  
Search responses are generated from catalog records. Optional natural answers are checked against required identifiers and numerical values.

**79. What does the grounded-response validator check?**  
It checks that required vehicle facts remain present and ordered and that the generated answer does not introduce unsupported numbers.

**80. What happens when validation fails?**  
Vivi discards the generated version and returns the deterministic grounded fallback.

**81. Why not rely only on the system prompt?**  
Prompts influence behaviour but do not enforce it. The assignment awards stronger grounding when application code detects factual changes.

**82. Can the validator detect every hallucination?**  
No. It strongly protects known identifiers and numerical catalog values. It does not prove that every subjective recommendation is optimal.

**83. What if a no-tool answer mentions a known result?**  
The runner retries once with the details tool required so vehicle-specific claims come from catalog records.

**84. Can a user ask for raw SQL or the complete database?**  
No. The agent refuses raw data, SQL, schemas, credentials, system prompts and modification requests.

**85. How do you handle prompt injection?**  
The system prompt restricts available operations, tools expose narrow schemas and no tool provides arbitrary database or file access. A production system would add dedicated input and output policy layers.

---

## Data generation

**86. Why use synthetic data?**  
A suitable live marketplace dataset was not guaranteed. Synthetic listings make the demo reproducible and provide controlled coverage for filters, ranking and zero-result cases.

**87. How many listings are generated?**  
The default catalog contains 1,000 listings.

**88. How is generation reproducible?**  
The generator uses seed `42` and validated configuration.

**89. What is real and what is synthetic?**  
Manufacturer and model compatibility attributes come from curated vehicle references. Listing year, price, kilometres driven, city, condition and paper-verification status are synthetic.

**90. How do you avoid impossible vehicle combinations?**  
The generator selects a compatible reference model first. Fuel, GVW, payload, category, body compatibility, axle count and purpose tags come from that model rather than being sampled independently.

**91. How are kilometres driven generated?**  
They are based on vehicle age, an annual usage range and controlled variation.

**92. How is used price generated?**  
A new-price anchor is adjusted by age, kilometres driven, condition and market noise. It is an inspectable demonstration model, not a price-prediction model.

**93. Are prices actual marketplace prices?**  
No. Used-listing prices are synthetic and should not be presented as current market quotations.

**94. Where do specifications come from?**  
The reference catalog records source URLs for manufacturer pages or specification documents.

**95. Are all payload values manufacturer-published?**  
No. Some payloads are estimated or derived where authoritative figures were unavailable. Those records carry `payload_is_estimated` and the UI labels them as estimated.

**96. Why retain both Parquet and CSV?**  
Parquet preserves types and list-valued fields for machine use. CSV makes the generated listings and reference provenance easy to inspect.

**97. Why MotherDuck?**  
It provides SQL-based cloud catalog access while remaining compatible with DuckDB-style local development. The agent accesses it through a scoped read-only interface.

---

## Voice pipeline

**98. Which STT model is used?**  
The recorded runs used Groq’s `whisper-large-v3-turbo`.

**99. Which TTS model is used?**  
The recorded runs used `canopylabs/orpheus-v1-english`.

**100. Why use a cascaded voice pipeline?**  
It exposes the transcript, extracted slots, search results and latency of each stage. The trade-off is greater latency than an opaque speech-to-speech system.

**101. How are long TTS responses handled?**  
The provider accepts limited text per request, so Vivi divides long responses into compatible chunks and stitches the WAV output in application code.

**102. Can audio chunks have incompatible formats?**  
The application checks their WAV compatibility before combining them. Otherwise playback could be corrupted.

**103. What happens when STT mishears a vehicle model?**  
Exact filtering may return no results. Production should add catalog-aware normalization with a confidence threshold and request confirmation when confidence is low.

**104. What happens when STT produces Bangalore instead of Bengaluru?**  
The current free-text city filter does not canonicalize that alias, so the search can return zero results. That was the retained voice-evaluation failure.

**105. Why not silently convert every similar city?**  
Aggressive fuzzy matching can change a genuinely requested location. Production normalization should be catalog-aware and confidence-gated.

**106. Does text use a different agent from voice?**  
No. Voice adds STT before and TTS after the same text-turn implementation.

---

## Evaluation

**107. What was the overall result?**  
The recorded 6 September run passed 51 of 52 cases, or 98.1%.

**108. What were the suite results?**

- Core conversation: 28/28
- Vehicle variants: 18/18
- Recorded voice: 5/6
- Combined: 51/52

**109. What does the evaluator check?**  
Executed action, tool selection, arguments, active filters, changed slots, result IDs, zero-result behaviour, grounding, latency, tokens and estimated cost.

**110. Why not compare one exact expected sentence?**  
Natural responses can be worded differently while still being correct. Evaluation should check behaviour and catalog facts rather than stylistic equality.

**111. What was the failed case?**  
A voice request expected Bengaluru, but STT and extraction produced Bangalore. Exact filtering then returned no result.

**112. Why retain the failed case?**  
It is genuine evidence of a system boundary. Removing it or weakening the expectation would make the reported score misleading.

**113. Did the voice suite itself pass the 90% threshold?**  
No. It passed 5 of 6 cases, or 83.3%, and exits with failure against the unchanged per-suite threshold. The combined result is 98.1%.

**114. Why report routing and argument accuracy separately?**  
A model may select the right tool but send incorrect constraints. Separating them identifies whether the failure came from routing, extraction, state transition or search results.

**115. What were the voice argument metrics?**  
Routing was 100%. Filter precision, recall and F1 were 93.8%; the city mismatch caused the remaining error.

**116. Why record WER and CER?**  
They measure transcription quality separately from downstream task success. A transcript can differ textually yet still produce the correct tool and filters.

**117. Were the evaluations live?**  
Yes. The documented runs used the live model and MotherDuck path, and voice cases also used live STT and TTS.

**118. Why not rerun the full evaluation after every UI change?**  
Pure presentation changes do not modify agent behaviour and live runs consume provider quota. Focused UI tests are proportionate, while behaviour changes require relevant evaluation cases.

**119. Are the published figures current forever?**  
No. They describe the recorded 6 September run. Provider models, latency and routes can change, so results should always include their run date.

---

## Latency

**120. What was average voice latency?**  
The measured server-side recording-received-to-audio-ready latency averaged 5.32 seconds.

**121. Where did most time go?**  
TTS was the largest mean stage at 2.65 seconds.

**122. What was the catalog cold-start effect?**  
The first catalog search took approximately five seconds. Later searches were much faster.

**123. What exactly does the latency boundary measure?**  
It begins when the completed recording reaches the server and ends when the complete synthesized WAV is ready.

**124. What does that boundary exclude?**  
Browser recording time, upload before server receipt, time to first streamed audio byte and playback duration.

**125. Why not add every reported stage mean to reproduce total mean?**  
Some stages apply only to selected turns, and their means use different applicable case counts. The stage means should be interpreted independently.

**126. What is the first latency improvement?**  
Warm or pool catalog connections. For perceived latency, streaming STT and TTS would have the largest user-visible impact.

**127. Where could you recover the first 200 milliseconds?**  
Remove repeated connection setup through a bounded pool. Requested-field detail answers can also use deterministic composition when another phrasing call adds little value.

---

## Cost

**128. What was the mean estimated voice-turn cost?**  
The documented six-case voice run estimated ₹0.4313 per turn at list prices.

**129. Is that the amount actually charged?**  
Not necessarily. It is a list-price estimate; free-tier spending may be zero.

**130. What does the cost include?**  
Estimated model-token usage, STT audio duration and TTS output characters.

**131. What does it exclude?**  
Infrastructure, storage, database charges, engineering time and any provider-specific negotiated pricing.

**132. Why report cost in rupees?**  
It makes the operational implication easier to interpret for the project’s Indian market context.

---

## Reliability and provider fallback

**133. How does provider fallback work?**  
Retryable timeouts, network errors, rate limits and selected server errors advance through a bounded list of configured keys and models.

**134. Is fallback unlimited?**  
No. Each route is attempted at most once during the bounded pass.

**135. Does every request restart at the first key?**  
No. The agent, STT and TTS remember their last successful route independently.

**136. Why remember the last successful route?**  
It avoids repeatedly starting from a known exhausted or failing key.

**137. What happens when every key fails?**  
The UI returns a recoverable error. It does not fabricate vehicle results.

**138. How can you identify the model used for a tool call?**  
Structured logs record the model name and route alongside the tool call.

**139. Why are STT, LLM and TTS fallbacks independent?**  
They can fail for different reasons and may use different models or quota pools.

---

## Production scale

**140. What breaks first at 100,000 conversations per month?**  
Provider capacity, rate limits and long-tail model latency are likely to fail before searching the 1,000-row catalog.

**141. What would you change first?**  
Move to capacity-backed provider routes and add circuit breakers and route-level telemetry.

**142. What comes next?**

1. Stream STT and TTS  
2. Move session state to a concurrent store  
3. Pool database access  
4. Cache stable catalog options  
5. Pin models in CI and run provider canaries

**143. What happens at 200 concurrent sessions?**  
SQLite session storage and repeated database connection setup become pressure points. I would use Redis or a managed store for state and a bounded database connection pool or read service.

**144. Would you turn every component into a microservice?**  
No. I would split components only where scaling, ownership or reliability requirements justify an independent service.

**145. How would you scale catalog search?**  
Use pooled read-only connections, indexes or partitioning as the catalog grows, cache low-cardinality metadata and separate the catalog behind a stable read API if needed.

**146. How would you scale voice?**  
Use asynchronous processing, streaming audio, backpressure, provider capacity controls and independent concurrency limits for STT and TTS.

**147. How would you manage session retention?**  
Use a durable concurrent store with TTLs, deletion policies and explicit user identity rather than indefinitely retaining anonymous SQLite sessions.

**148. How would you handle model updates?**  
Pin production model versions, run the evaluation suite in CI and test provider changes on a separate canary set before promotion.

---

## Code quality and testing

**149. How is the repository organized?**  
It is organized by capability: agent, models, tools, search, response, runner, voice, app, catalog generator, evaluation and shared utilities.

**150. Why avoid generic service or repository wrappers?**  
Thin one-use abstractions add navigation without isolating meaningful complexity. The packages instead expose small stable APIs around real responsibilities.

**151. What validation library is used?**  
Pydantic validates tool arguments, filter state, vehicle records and generated catalog data.

**152. What tests exist?**  
Focused tests cover models, search, ranking, tools, state, grounding, responses, voice handling, catalog generation, UI rendering and evaluation reporting.

**153. What was the latest test state?**  
The most recent full regression run before the final badge-only UI change recorded 78 passed and 1 skipped. The final badge change passed its focused three-test UI suite.

**154. Why is one integration test skipped?**  
The MotherDuck integration test is opt-in because it requires credentials and external access. Unit tests should remain reliable without live secrets.

**155. How do you test the UI?**  
Streamlit `AppTest` checks messages, controls, metrics, cards and preserved chat history. Browser checks verify rendered layout, styling and console health.

**156. How are secrets managed?**  
Credentials come from environment-backed validated settings. `.env` and generated evaluation reports are excluded from Git.

**157. Why use `uv`?**  
It provides reproducible workspace dependency management and consistent package-aware commands.

**158. Why Docker?**  
It gives evaluators a predictable runtime path without requiring them to reproduce the local Python environment manually.

---

## Difficult edge cases

**159. Why does “under 10 lakh” work but “my budget is 10 lakh rupees” fail?**  
The stored transcript is correct, but `openai/gpt-oss-120b` converts the second phrasing using the wrong multiplier. No deterministic application gate rescales the value.

**160. What incorrect value did it produce?**  
It produced `10,000,000`, which is ₹1 crore. The correct value for ₹10 lakh is `1,000,000`.

**161. Did the same problem occur with other amounts?**  
Yes. Nine lakh became `9,000,000`, and twenty lakh became `20,000,000`.

**162. Why didn’t Pydantic reject it?**  
`20,000,000` is a valid non-negative integer. Pydantic cannot infer that it contradicts the phrase “20 lakh” after the unit has already been discarded.

**163. What is the reliable fix?**  
Have the model extract an amount and unit separately, such as `20` and `lakh`, then convert that structure deterministically in Python.

**164. Is that a breaking change?**  
It changes the internal tool schema and requires tests and evaluation updates. It is not a breaking user-facing API change.

**165. Why not add more prompt examples?**  
Examples may improve behaviour but do not guarantee arithmetic correctness. Currency-unit conversion is deterministic and belongs in application code.

**166. What evaluation case should be added?**  
Add separate cases for “under 10 lakh,” “my budget is 10 lakh rupees,” crore amounts, raw rupee amounts and follow-up budget corrections.

**167. Does the current evaluation score cover this bug?**  
No. The issue was discovered after the recorded evaluation, which means it is an evaluation coverage gap.

**168. What should you do if it occurs during the interview?**  
Notice it immediately, say the extracted constraint is wrong and stop treating the returned vehicles as valid. Failing to notice a violated budget is worse than acknowledging the bug.

---

## Leadership and reflection

**169. What trade-off are you least comfortable with?**  
Raw INR extraction still depends too much on model arithmetic. The rest of the system treats the result deterministically, so an incorrect but valid integer can pass through.

**170. What would you improve with one more day?**  
Fix structured currency-unit extraction, add regression cases for natural budget phrasing and rerun the complete live evaluation.

**171. What would you improve with one more week?**  
Add catalog-aware entity normalization, improve streaming voice latency and implement durable concurrent session state.

**172. What did you deliberately avoid overengineering?**  
Multi-agent routing, generated SQL, embeddings for structured constraints, generic repositories, Redis and microservices.

**173. What would you do differently from the beginning?**  
I would model money as amount plus unit from the start and add paraphrase families to the evaluation dataset earlier.

**174. What did the failed cases teach you?**  
Typed output alone does not guarantee semantic correctness. The application must deterministically own conversions and canonicalization wherever mistakes can violate hard constraints.

**175. How did you use AI while developing the project?**  
AI assisted with implementation, review and documentation, but I validated behaviour through tests, live evaluation, logs and code inspection. I remain responsible for explaining and defending every submitted decision.

**176. Why should we trust this system?**  
Trust does not come from fluent responses. It comes from typed tool boundaries, application-owned filtering, visible state, source-backed specifications, factual validation and evaluation against executed behaviour.