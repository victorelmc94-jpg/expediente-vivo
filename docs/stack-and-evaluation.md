# Stack and evaluation

This public summary records the verified product contract without exposing project identifiers,
accounts, service identities, bucket names, private object URIs or raw Cloud logs.

## Mandatory Google stack

| Requirement | Expediente Vivo implementation | Gate |
|---|---|---:|
| Gemini 3.5 or newer | Gemini 3.7 Flash through Vertex AI | PASS |
| Google Agent Framework | Google ADK 2.0.0, one `ExpedienteAgent` | PASS |
| Google Cloud infrastructure | Cloud Run and private temporary Cloud Storage | PASS |

`npm run gate:stack` executes ten repository-level checks covering model configuration, Vertex AI,
ADK orchestration, typed output, ordering before deterministic gates, non-zero model usage evidence
and consistency across README, architecture and demo materials. Current result: **10/10 PASS**.

## Trust boundary

Gemini receives canonical page packets and proposes structured document analyses and assertions.
It performs semantic interpretation that deterministic code does not attempt to reproduce.

Deterministic code then validates document identity, page, exact fragment, character offsets,
document hash, fragment hash and page-text hash. Separate rules prevent allegation promotion,
wrong-party deadlines and matter mixing, preserve contradictions and route weak evidence to human
review. A model proposal cannot become a supported assertion without passing these gates.

## Evaluation results

| Gate | Result |
|---|---:|
| Local critical suite | 19/19 PASS |
| Read-only isolation suite | 6/6 PASS |
| Direct Vertex AI and private Cloud Storage stability | 5/5 PASS |
| Private Cloud Run primary dataset | 3/3 runs; 13/13 adversarial checks PASS |
| Independent robustness dataset | 3/3 runs; 15/15 checks PASS |
| Supported assertions with complete provenance | 100% |
| Critical errors | 0 |
| Invalid citations | 0 |

The primary public fixture contains ten synthetic PDFs split across two matters, including an exact
duplicate and a page without usable text. The independent fixture contains eleven separately written
synthetic PDFs with varied dates and amounts, cross-references, a renamed duplicate, a contradiction,
an allegation, a deadline for another party, an ambiguous date, degraded text and insufficient
evidence. Its ground truth was authored before model execution.

The public judging surface is a precomputed, read-only snapshot of the synthetic primary fixture.
The demonstration video separately shows a fresh authenticated execution of the live Cloud Run →
Google ADK → Gemini 3.7 Flash on Vertex AI → deterministic validation → dossier pipeline.
