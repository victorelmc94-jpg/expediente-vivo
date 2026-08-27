# Mandatory Google stack compliance

## Verdict

**GEMINI REQUIREMENT CLEARLY SATISFIED**

Expediente Vivo uses Gemini 3.7 Flash as a required runtime stage through Vertex AI, orchestrated
by one Google ADK `LlmAgent`. Cloud Run hosts the workflow and private Cloud Storage holds
temporary inputs and artifacts.

## Integration boundary

1. `src/agent/expediente-agent.js` creates the ADK agent and a Vertex-backed Gemini adapter with
   `model: 'gemini-3.7-flash'` and `vertexai: true`.
2. Gemini receives canonical page packets: document ID, page number, text-quality flag and exact
   normalized page text.
3. Gemini interprets varied prose, document type, dates, parties, references and relationships.
4. Its schema-constrained result contains document analyses and typed candidate assertions with
   exact source fragments.
5. `src/pipeline/run-vertical-slice.js` sends those candidates through deterministic provenance
   and semantic gates before dossier assembly.
6. ADK's `InMemoryRunner.runEphemeral` performs the model execution and records usage metadata.
7. Deployed reports identify `extractor_mode=vertex-adk`, `model=gemini-3.7-flash` and non-zero
   prompt/output usage.

## Responsibility split

Gemini proposes semantic structure and relationships. Deterministic code validates document,
page, fragment, offsets and hashes; prevents allegation promotion, wrong-party deadlines and
matter mixing; preserves contradictions; and degrades insufficient evidence to human review.

Run `npm run gate:stack` to execute the ten repository checks covering this boundary.
