# Devpost submission draft

This repository copy is a public-safe draft. Replace the two marked URL placeholders only after
the source repository and final video have been published and anonymously verified.

## Project name

**Expediente Vivo**

## Tagline

**From messy PDFs to a living case file—every supported claim traced to its source.**

## Track

**The Taskmaster**

## Inspiration and problem

Administrative, financial and legal document folders rarely arrive in chronological order or
belong to one matter. Contracts, demands, orders, notes, duplicates and unreadable scans get mixed
together. A fluent summary can silently merge matters, promote an allegation to fact, assign a
deadline to the wrong person or hide missing evidence.

## What it does

Expediente Vivo autonomously reconstructs a folder of PDFs into separate, actionable case files.
It extracts text by page, detects exact duplicates, proposes typed assertions, reconstructs
timelines and amount ledgers, preserves uncertainty and produces a safe next action. Every
supported assertion remains inspectable down to document, page, exact fragment, offsets and
SHA-256 hashes. It reconstructs supplied evidence; it does not provide legal advice.

## How we built it

A single authenticated Cloud Run service hosts the UI, API and one `ExpedienteAgent`. Google ADK
sends canonical document/page packets to Gemini 3.7 Flash through Vertex AI. Gemini interprets
the prose and returns schema-constrained document analyses and candidate assertions. Deterministic
gates then validate provenance and block unsupported assertions, allegation promotion,
wrong-party deadlines, matter mixing and false certainty. Verified results become `dossier.json`
and temporary private Cloud Storage artifacts.

The public judging URL is a separate, clearly labelled read-only surface. It exposes only a
verified precomputed synthetic dossier, has no upload or inference route and has no access to the
private pipeline or storage.

## Why it is agentic

From one high-level instruction, the agent carries out inventory, page extraction, deduplication,
classification, matter separation, structured proposal generation, provenance validation,
semantic safety checks, dossier assembly and artifact persistence. The output is an actionable,
reusable data structure rather than a chat response.

## Built with

- Google Agent Development Kit (`@google/adk` 2.0.0)
- Gemini 3.7 Flash through Vertex AI
- Google Cloud Run and private Cloud Storage
- Google Gen AI SDK, Node.js 24 and `pdfjs-dist`
- Dependency-free HTML, CSS and browser JavaScript

## Mandatory Google stack proof

| Requirement | Implementation | Proof |
|---|---|---|
| Gemini 3.5+ | Gemini 3.7 Flash | Fresh deployed run report with non-zero ADK input/output usage |
| Google Agent Framework | Google ADK 2.0.0, one `ExpedienteAgent` | `LlmAgent` + `InMemoryRunner.runEphemeral`, `extractor_mode=vertex-adk` |
| Google Cloud | Cloud Run and private Cloud Storage | Same run ID in UI, Cloud Logging and the run report |
| Vertex AI | ADK `Gemini` adapter with `vertexai: true` | Model events, non-zero token metadata and completed Cloud Run event |

## Evaluation

- Local safety and vertical-slice suite: 19/19 PASS.
- Direct Vertex AI plus private Cloud Storage: 5/5 stable runs.
- Private Cloud Run primary set: 3/3 runs and 13/13 adversarial checks PASS.
- Independent robustness set: 3/3 runs and 15/15 checks PASS.
- Zero critical errors and 100% complete provenance for supported assertions.

All public demo data is fully synthetic. The independent set varies language, date and money
formats, cross-references, multipage documents, duplicates, contradictions, allegations,
wrong-party deadlines, ambiguous dates, degraded extraction and insufficient evidence.

## Challenges and learnings

The hardest problem was not summary generation but the boundary between a model proposal and a
supported assertion. Exact-source verification exposed subtle issues in offsets, normalization,
duplicates and cross-document references. The independent synthetic dataset prevented a polished
golden path from being mistaken for reliability.

## Limitations

- Synthetic evaluation only; not a production legal system.
- No OCR service; unreliable text becomes human review.
- Exact byte duplicates only.
- No external action execution or legal advice.
- The live pipeline remains protected by Cloud Run IAM; the public judging page is synthetic,
  precomputed and read-only.

## Third-party and prior-work disclosure

All application code, deterministic rules, tests, synthetic datasets and submission materials
were created for this project beginning August 25, 2026. Third-party libraries are declared and
locked in `package.json` and `package-lock.json`. OpenAI Codex assisted implementation, review and
documentation. No proprietary dataset, pre-existing product backend or copied application
template is used. The local deterministic extractor is test-only and is not the proof execution.

## Links

- **Try it:** https://expediente-vivo-judging-demo-t652hf57ja-ew.a.run.app/
- **Source:** https://github.com/victorelmc94-jpg/expediente-vivo
- **Demo video:** https://youtu.be/ToSr4nLRPmY
- **Architecture:** `docs/assets/architecture.png`
