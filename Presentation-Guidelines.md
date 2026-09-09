# Vivi Interview Presentation Guide

The presentation follows a **10-slide main story with 4 appendix slides**.

The central message is:

> Show that Vivi works, then explain why its results can be trusted.

Presentation files:

- [PowerPoint deck](C:/Users/Kayvan/Projects/Take Home Assignments/conversational-commercial-vehicle-search/output/pptx/vivi-vehicle-search-presentation-final.pptx)
- [PDF version](C:/Users/Kayvan/Projects/Take Home Assignments/conversational-commercial-vehicle-search/output/pdf/vivi-vehicle-search-presentation-final.pdf)

## Recommended Interview Flow

| Slide | Purpose | Approximate time |
| --- | --- | --- |
| 1. Vivi | Introduce the product and its core engineering boundary | 30 seconds |
| 2. Live demo | Demonstrate search, correction, memory and failure handling | 3–4 minutes |
| 3. Architecture | Explain the seven responsibilities within the application | 1 minute |
| 4. Search correctness | Show filtering before ranking and parameterized SQL | 1 minute |
| 5. Grounding boundary | Explain what the model owns versus application code | 1 minute |
| 6. Conversation state | Show how each turn modifies only the requested state | 1 minute |
| 7. Evaluation | Present measured accuracy and the retained failure | 1 minute |
| 8. Voice latency | Explain the measured 5.32-second voice loop | 1 minute |
| 9. Technical decisions | Defend the significant design trade-offs | 1–2 minutes |
| 10. Production scale | Explain what would change or break first at scale | 1 minute |
| 11–14. Appendix | Use only when relevant questions arise | Q&A |

The complete presentation should take approximately **11–13 minutes**, leaving enough time for discussion.

## Opening

Start with the product and its trust boundary:

> Vivi is a voice-first search assistant for used commercial vehicles. The model understands what the buyer means, while the application owns the filters, SQL, ranking and vehicle facts. I’ll show it working first, then explain why the results can be trusted.

Avoid beginning with the repository structure, architecture or technology stack.

## Live Demo

Run the following four turns in one continuous conversation.

### 1. Initial Search

> Chhota truck chahiye, 5 lakh ke andar, city delivery ke liye.

This demonstrates:

- Hinglish understanding
- Purpose inference
- Budget extraction
- Catalog search

### 2. Correction

> Nahi, diesel nahi, CNG.

Explain that Vivi changes only the fuel preference. The budget, purpose and remaining search state stay intact.

This demonstrates:

- Context-aware correction
- Selective state updates
- Multi-turn conversation memory

### 3. Follow-up Question

> Second one ka payload aur GVW kya hai?

This demonstrates:

- Reference resolution
- Conversation memory
- Returning only the requested fields
- Reusing the existing result set without repeating the search

### 4. Deliberate Zero-Result Search

> Actually, show only CNG tankers under ₹1 lakh in Kolkata.

This demonstrates:

- Strict constraint enforcement
- Clear no-result handling
- A valid relaxation suggestion
- Preservation of the previous valid result context

The order is important. The follow-up question must occur before the zero-result search so that “second one” refers to the visible result set.

## Technical Narrative

Slides 3–6 should form one connected argument:

```text
Model understands the user’s intent
                ↓
       Typed tool arguments
                ↓
Application-controlled state and filters
                ↓
       Parameterized SQL query
                ↓
 Ranking of eligible vehicles only
                ↓
        Grounded final response
```

The most important principle to communicate is:

> Ranking can change the order of valid vehicles, but it cannot allow a vehicle that violates a hard constraint.

### Ownership Boundaries

- The model selects a typed tool and extracts the requested changes.
- Python owns conversation-state transitions.
- Application code constructs parameterized SQL.
- Filtering happens before ranking.
- Ranking operates only on eligible vehicles.
- Vehicle IDs and numerical facts are validated against catalog data.
- If generated wording changes a catalog fact, the deterministic response takes precedence.

This is the distinction between **prompt-only grounding** and **deterministic grounding**. The prompt guides the model, but application code ultimately enforces correctness.

## Evaluation

Lead with the measured result:

> The live evaluation passed 51 of 52 cases, achieving 98.1% accuracy.

Then discuss the retained failure:

> The failed voice case resolved Bangalore while the catalog expected Bengaluru. Exact filtering returned no result, which was safer than silently returning a vehicle from the wrong city.

Discussing the failure makes the reported result more credible and demonstrates awareness of system limitations.

### What the Evaluation Measures

The evaluation checks executed behaviour rather than sentence similarity:

- Selected tool
- Extracted arguments
- Conversation-state transitions
- Returned vehicle IDs
- Grounded catalog facts
- Latency
- Token usage
- Estimated cost

The figures in the presentation are from the recorded evaluation dated **6 September 2026**. Present them as evidence from that run rather than claiming they represent a new evaluation after every subsequent UI change.

## Technical Decisions to Defend

Be prepared for questions such as:

- Why use one agent instead of a planner with multiple specialist agents?
- Why use typed tools instead of allowing the model to generate SQL?
- Why use SQL filtering instead of embeddings or vector search?
- Why use STT → text agent → TTS instead of speech-to-speech?
- Why use SQLite-backed session state for the assignment?
- What would need to change at production scale?
- Why preserve the previous valid results after a failed search?
- How are synthetic listings kept believable?
- How do you prevent hallucinated prices or specifications?

Use the following structure when answering:

1. State the decision.
2. Explain why it fits this assignment.
3. Acknowledge its trade-off.
4. Describe the production replacement or extension.

## Known Budget-Conversion Issue

The discovered lakh-conversion issue conflicts with Slide 4’s claim:

> ₹5 lakh means ₹5 lakh.

The planned demo phrase, “5 lakh ke andar,” works correctly. However, a phrase such as:

> My budget is 10 lakh rupees.

may currently be interpreted as ₹1 crore.

The recommended solution is to extract the amount and Indian currency unit separately, then perform deterministic conversion in application code.

For example:

```text
amount = 10
unit = lakh
normalized budget = 10 × 100,000 = ₹10,00,000
```

This should be fixed before the interview if possible. Otherwise, present it honestly as a newly discovered language-normalization edge case and soften the absolute claim on Slide 4.

## Rehearsal Plan

Complete three rehearsals before the interview.

### 1. Normal Run

Deliver the complete **11–13 minute** presentation with the full demo.

### 2. Compressed Run

Cover the same narrative in **7–8 minutes** in case the interviewer limits presentation time.

### 3. Interrupted Run

Ask someone to interrupt with technical questions during the demo. Practise answering briefly and then returning to the presentation.

## Material to Keep Open

Before the call, have the following ready:

- Presentation deck
- Localhost application
- [Technical decisions](C:/Users/Kayvan/Projects/Take Home Assignments/conversational-commercial-vehicle-search/docs/TECHNICAL_DECISIONS.md)
- [Evaluation report](C:/Users/Kayvan/Projects/Take Home Assignments/conversational-commercial-vehicle-search/docs/EVALUATION.md)
- [Data-generation explanation](C:/Users/Kayvan/Projects/Take Home Assignments/conversational-commercial-vehicle-search/docs/DATA_GENERATION.md)
- One backup screenshot of a successful demo

Do not memorize every sentence. Memorize the purpose of each slide and the transition connecting it to the next one.

## Closing

End with the relationship between assignment scope, engineering discipline and production readiness:

> The assignment called for a believable voice-search system rather than a complete production platform. I kept the live path small, measured the important correctness boundaries and left clear replacement points for production scale.


Aim for **16–18 minutes**, leaving a little buffer inside the 20-minute presentation.

## Slide 1 — Vivi

**Time: 45 seconds**

> Hi Vikas, thanks for taking the time today. I’m Kayvan Shah. My background is in data engineering and applied AI, particularly reliable data and agent workflows.
>
> For this assignment, I built Vivi, a voice-first assistant for searching used commercial vehicles. A buyer can describe their requirement naturally in English or Hinglish, and Vivi converts it into a grounded shortlist.
>
> The main design principle is that the model understands the buyer, while application code controls the filters, SQL, ranking and vehicle facts.
>
> I’ll start with the live product and then explain the engineering decisions behind it.

**Transition:**

> Let me begin with the conversation rather than the architecture.

---

## Slide 2 — Live demo

**Time: 4 minutes**

Start by explaining what you will demonstrate:

> I’ll run four turns in one session. Together, they demonstrate a normal search, a correction, a follow-up using conversation state and a deliberate zero-result case.

Switch to the application.

### Turn 1

Say:

> Chhota truck chahiye, 5 lakh ke andar, city delivery ke liye.

After the result appears:

> Vivi has converted the natural Hinglish request into structured constraints. “Chhota” represents the light size class, five lakh becomes the maximum budget, and city delivery becomes the intended purpose.
>
> The cards come from catalog records. The price, kilometres driven, payload, GVW and verification status are not generated from model memory.

### Turn 2

Say:

> Nahi, diesel nahi, CNG.

After the result appears:

> This is a refinement rather than a fresh search. Vivi changes only the fuel preference to CNG and preserves the existing budget, size and purpose.

### Turn 3

Say:

> Second one ka payload aur GVW kya hai?

After the answer:

> Here, “second one” resolves to the second saved listing ID. Vivi uses the details tool and returns only payload and GVW instead of repeating every vehicle field.

### Turn 4

Say:

> Actually, show only CNG tankers under ₹1 lakh in Kolkata.

After the zero-result response:

> This request deliberately produces no exact match. Vivi reports that plainly instead of returning a vehicle that violates one of the constraints. It can suggest a relaxation that the catalog confirms would produce a result, but it does not apply that relaxation without the user’s approval.
>
> The previous valid result IDs remain available, so a failed search does not erase useful conversation context.

**Transition:**

> Now that the complete flow is visible, I’ll show how those responsibilities are separated internally.

---

## Slide 3 — Architecture

**Time: 1 minute 30 seconds**

> The system has seven identifiable components, but they remain responsibility boundaries inside one process rather than seven independent services.
>
> The voice interface captures audio and displays the conversation. Speech-to-text converts the recording into an inspectable transcript. One bounded agent interprets that transcript and selects a typed tool.
>
> The catalog layer applies deterministic filters and ranking. The response layer constructs grounded text, and TTS converts the final response into audio.
>
> Conversation state retains active constraints and previous result references. The evaluation layer observes the same live path and records behaviour, latency, tokens and cost.
>
> I kept these boundaries explicit so each component has a clear production replacement. For example, Streamlit can become a product client, SQLite state can move to Redis, and repeated catalog connections can move behind a pooled read service.

**Transition:**

> The most important boundary is between language understanding and search correctness.

---

## Slide 4 — Search correctness

**Time: 1 minute 30 seconds**

> The model does not generate SQL. It selects the search tool and supplies typed arguments such as budget, fuel, city and payload.
>
> Application code converts those arguments into parameterized SQL. Every hard constraint is applied before ranking, and every returned row is checked against the active filters again before display.
>
> Ranking can change the order of eligible vehicles. It cannot allow a vehicle that exceeds the budget or violates another hard constraint.
>
> Purpose fit carries the largest ranking weight at 30%. Verification, budget proximity, fewer kilometres driven and condition carry 15% each, while year carries 10%. If a signal is not relevant to the request, its weight becomes zero and the remaining weights are normalized.
>
> The numerical score breakdown remains visible in the UI, so I can explain why a vehicle ranked first using data rather than generated prose.

### If you disclose the budget issue

> Final testing exposed one weakness before the search boundary. Some natural budget phrases are converted incorrectly by the model even though SQL correctly enforces the resulting number. I would fix that by extracting amount and unit separately and performing the conversion deterministically in Python.

**Transition:**

> Search correctness protects eligibility. The next boundary protects the facts stated in the answer.

---

## Slide 5 — Grounding boundary

**Time: 1 minute 30 seconds**

> The model reasons at two narrow points. First, it selects one typed tool and extracts the requested arguments. Second, it may phrase a detail or comparison answer more naturally.
>
> Everything between those points remains application-controlled. That includes SQL construction, hard filters, ranking, state transitions, vehicle identifiers and numerical facts.
>
> Prompt-only grounding would simply tell the model not to hallucinate. That reduces errors but cannot enforce the instruction.
>
> Vivi instead builds deterministic facts and a fallback directly from catalog records. If the model rephrases a detail answer, the application checks that the required vehicles and numbers remain correct. If anything changes or disappears, Vivi discards the generated version and returns the deterministic fallback.
>
> This protects known catalog facts. It does not prove that subjective buying advice is always optimal.

**Transition:**

> That same application-owned approach is also used for conversation state.

---

## Slide 6 — Conversation state

**Time: 1 minute 30 seconds**

> Vivi separates conversational history from authoritative domain state.
>
> The domain state contains active filters, changed fields, the last returned result IDs, all shown IDs, the selected vehicle and the turn number.
>
> On the first turn, Vivi establishes the budget, size and intended purpose. The second turn patches only fuel. The third turn resolves the second saved result and requests two fields from that record.
>
> The final turn produces no results, but it does not overwrite the last valid result IDs. This means the user can still ask about an earlier vehicle after an unsuccessful search.
>
> The Agents SDK stores message history in SQLite by session ID. The current Streamlit interface keeps visible cards and audio in the active browser session. A production implementation would add durable user identity, state reconstruction and retention controls.

**Transition:**

> I evaluated these behaviours through the real agent and search path rather than testing only isolated prompt outputs.

---

## Slide 7 — Evaluation

**Time: 1 minute 30 seconds**

> The documented live evaluation contains 52 cases across three suites.
>
> The core conversation suite passed 28 of 28 cases. Vehicle variants passed 18 of 18. The recorded voice pipeline passed 5 of 6. Combined, that is 51 of 52 cases, or 98.1%.
>
> The evaluator does not require one exact response sentence. It checks the executed action, tool arguments, active filters, state changes, result IDs, zero-result behaviour and factual grounding.
>
> I retained the failed voice case. The spoken request expected Bengaluru, but the transcript and extraction produced Bangalore. Exact filtering returned no result.
>
> I did not weaken the expectation or replace the failed case with a successful rerun. The failure shows where catalog-aware entity normalization would be required.
>
> These figures belong to the recorded 6 September run. They should not be presented as automatically covering issues discovered afterward, including the natural budget-phrasing case.

**Transition:**

> The same evaluation also records where time and cost are spent in the voice loop.

---

## Slide 8 — Voice latency

**Time: 1 minute 15 seconds**

> The measured server-side voice loop averaged 5.32 seconds from completed recording receipt to complete WAV availability.
>
> TTS was the largest mean stage at 2.65 seconds. Understanding averaged approximately 1.06 seconds, and the catalog stage averaged 1.36 seconds.
>
> The catalog mean was affected by a five-second cold connection on the first request. Later catalog operations completed much faster.
>
> The first latency improvement would be warming or pooling catalog connections. The larger user-experience improvement would be streaming STT and TTS so the user does not wait for the complete audio file.
>
> The current measurement excludes browser recording, upload before server receipt and playback. It is a repeatable server-side proxy, not speech-stop-to-first-audio latency.

**Transition:**

> Those measurements influenced the architecture decisions rather than being added only for reporting.

---

## Slide 9 — Technical decisions

**Time: 2 minutes**

> I’ll highlight four decisions and the alternatives I rejected.

### Search

> I chose typed tools with application-owned parameterized SQL instead of model-generated SQL. This requires explicit schema and query changes when adding a filter, but constraints remain visible, secure and testable.

### Agent topology

> I chose one bounded agent instead of a planner, specialists and a critic. There are only three domain operations, so multiple agents would add latency, tokens and routing disagreement without adding meaningful capability.

### Voice

> I chose a cascaded STT, text-agent and TTS pipeline instead of an opaque speech-to-speech model. The cascade is slower, but the transcript, filters, catalog records and stage latency remain inspectable.

### Database lifecycle

> I chose scoped read-only MotherDuck connections instead of sharing one process-global connection. The ownership model is safer across Streamlit sessions, although repeated setup creates cold-start overhead. Production should replace that with a bounded pool or read service.

Finish the slide with:

> These choices optimise for assignment correctness and explainability. They are not claims that the same implementation should be deployed unchanged at production scale.

**Transition:**

> That leads to the final question: what would fail first when usage increases?

---

## Slide 10 — Scale

**Time: 1 minute 30 seconds**

> At 100,000 conversations per month, provider capacity and long-tail latency would fail before searching a 1,000-row catalog.
>
> My first change would be capacity-backed model routes with circuit breakers and route-level telemetry. Free-key rotation improves demo resilience, but it does not guarantee production capacity.
>
> Second, I would stream speech to improve perceived latency.
>
> Third, I would move session state from SQLite to a concurrent store with retention controls.
>
> Fourth, I would pool catalog connections or place search behind a dedicated read service.
>
> Finally, I would pin model versions in CI and run provider changes through a separate canary evaluation set.
>
> The current architecture makes these replacements local because the model, tools, state and catalog already communicate through explicit interfaces.

### Closing sentence

> The assignment asked for a believable voice-search system rather than a finished production platform. I kept the live path small, made its correctness boundaries visible and measured where it succeeds and where it still fails. I’m happy to go deeper into any component or trade-off.

## Three corrections to remember

Before presenting, avoid repeating these outdated or overbroad slide phrases:

1. Say **“fewer kilometres driven”**, not “lower mileage.” The catalog has odometer readings, not fuel-efficiency mileage.
2. Say the first query sets **size, budget and purpose**, not that “small truck” always sets the mini-truck category.
3. Do not claim every lakh phrase is already guaranteed. The model currently mishandles phrases such as “my budget is 10 lakh rupees.”