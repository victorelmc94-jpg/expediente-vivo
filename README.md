# Expediente Vivo

> Turn a messy folder into a living case file — matters, timeline, amounts and safe next steps, with every supported claim traced to its exact source.

**All Things Agentic Hackathon · The Taskmaster**
**Project started:** August 25, 2026
**Status:** backend MVP frozen; private Cloud Run deployment validated; isolated read-only judging
demo publicly validated under a separate least-privilege runtime.

**All public demo data is fully synthetic.**

![Expediente Vivo architecture](docs/assets/architecture.svg)

## The problem

Important document folders rarely arrive as a clean case file. Contracts, claims, orders, notes,
duplicates and unreadable scans become mixed together. Reconstructing which document belongs to
which matter, what happened, which amount has which legal/documentary role, and what remains
pending is slow and error-prone.

The dangerous shortcut is to ask a chatbot for a summary. A fluent summary can silently merge
matters, turn a party allegation into an accepted fact, assign a deadline to the wrong person or
invent certainty where the evidence is incomplete.

## What Expediente Vivo does

The user supplies a batch of PDFs once. `ExpedienteAgent` then completes a multi-step workflow:

1. inventories PDFs and extracts text per page;
2. hashes documents and removes exact duplicates;
3. uses Gemini to propose typed, structured assertions;
4. separates documents into distinct matters;
5. validates every supported assertion against deterministic provenance and semantic rules;
6. reconstructs timeline, amount ledger, state, missing evidence and a safe proposed next step;
7. persists a `dossier.json` and run report in private temporary storage;
8. renders a judge-readable case view with selectable source traces.

This is not a chat loop. The central value is autonomous transformation of an unstructured batch
into a verifiable, actionable data structure.

## Product safeguards

- Documentary facts, party allegations and agent inferences remain different types.
- Claims and alleged debts cannot become recognized facts.
- Every deadline has an explicit target party.
- Conflicting documentary states remain `UNRESOLVED`.
- Weak or missing text produces `NEEDS_HUMAN_REVIEW`, never invented content.
- Every supported assertion requires document ID and SHA-256, page, exact fragment, offsets,
  fragment SHA-256 and page-text SHA-256.
- No external action is executed; next steps remain transparent proposals.
- The UI does not expose hidden reasoning or chain-of-thought.

Expediente Vivo reconstructs supplied evidence. It does not provide legal advice or decide legal
truth.

## Architecture

One private Cloud Run service contains the web UI, API, the single Google ADK agent, PDF intake,
deterministic validation and dossier assembly. The agent calls Gemini 3.7 Flash through Vertex AI.
Inputs and run artifacts are stored in a private Cloud Storage bucket with a one-day lifecycle.

Gemini is a required runtime stage, not an ornamental reference. ADK sends Gemini the canonical
document packets with page number, text quality and exact normalized page text. Gemini interprets
the prose and returns typed document analyses plus candidate assertions. Only after that model
call do deterministic gates verify source location and hashes, enforce allegation/deadline/matter
semantics, and assemble the dossier.

The judging surface is intentionally separate from that live runtime. With `DEMO_MODE=true`, the
process loads only a verified synthetic snapshot packaged in the image. It exposes no upload or
inference route, constructs no ADK/Vertex/GCS client and has no cloud-data permissions. The UI
labels the result as precomputed and links only to the ten allowlisted synthetic PDFs packaged
with the image. The private service remains the sole proof of the real Gemini pipeline and is what
the final video must record.

The editable diagram is available as
[`docs/assets/architecture.svg`](docs/assets/architecture.svg), with a PNG export at
[`docs/assets/architecture.png`](docs/assets/architecture.png).

The public stack and evaluation summary is available in
[`docs/stack-and-evaluation.md`](docs/stack-and-evaluation.md).
The mandatory Gemini boundary is audited in
[`docs/gemini-stack-compliance.md`](docs/gemini-stack-compliance.md), and the final live-run
storyboard is preserved in [`docs/demo-script.md`](docs/demo-script.md).

## Mandatory stack proof

| Requirement | Concrete implementation | Runtime evidence |
|---|---|---|
| Gemini 3.5+ | Gemini 3.7 Flash | `model=gemini-3.7-flash`; non-zero ADK input/output token metadata |
| Google Agent Framework | Google ADK 2.0.0, one `LlmAgent` called `ExpedienteAgent` | `extractor_mode=vertex-adk`; ADK `runEphemeral` model events |
| Google Cloud infrastructure | Authenticated Cloud Run plus private temporary Cloud Storage | Correlated Cloud Logging run IDs and `gs://…/runs/<run-id>/` artifacts |
| Gemini API or Vertex AI | ADK `Gemini({vertexai: true, location: 'eu'})` | Vertex-backed model events and runtime IAM `roles/aiplatform.user` |

### Model versus deterministic code

**Gemini 3.7 Flash through Vertex AI:** interprets varied document prose; identifies document
types, dates, parties, procedure/contract references and relationships; maps meaning to a closed
vocabulary; proposes typed assertions with source fragments.

**Deterministic code:** verifies document/page/fragment/offset/hash provenance; rejects unsupported
or non-canonical proposals; prevents allegation promotion and wrong-party deadlines; blocks matter
mixing; preserves contradictions and routes insufficient/degraded evidence to human review.

The model does not directly publish a verified fact or final dossier. The deterministic layer does
not replace Gemini's semantic interpretation.

## Stack

| Layer | Technology |
|---|---|
| Agent framework | Google Agent Development Kit, `@google/adk` 2.0.0 |
| Model | Gemini 3.7 Flash through Vertex AI |
| Model SDK | `@google/genai` |
| Runtime | Node.js 24, JavaScript/ES modules |
| PDF extraction | `pdfjs-dist`, page-preserving text extraction |
| Deterministic gates | In-repo provenance and semantic validation |
| Compute | One authenticated Cloud Run service, `min=0`, `max=1` |
| Artifact storage | Private Cloud Storage, uniform access, public access prevention |
| Build/image | Cloud Build and Artifact Registry |
| UI | Dependency-free HTML, CSS and browser JavaScript |

## Repository map

```text
src/agent/                 ExpedienteAgent and controlled local extractor
src/pdf/                   page-preserving PDF ingestion
src/provenance/            deterministic evidence validation
src/matters/               grouping and dossier reconstruction
src/pipeline/              end-to-end orchestration
src/storage/               local and private GCS artifact stores
src/public/                bilingual judge-facing UI
fixtures/golden/           primary synthetic evaluation set
fixtures/demo-readonly/    verified synthetic snapshot for the isolated judging view
fixtures/robustness-v2/    independent synthetic robustness set + pre-model ground truth
test/critical/             safety and vertical-slice tests
test/demo/                 read-only route and isolation tests
docs/                      validation evidence and submission materials
```

## Local spin-up

### Prerequisites

- Node.js 24.x
- npm 11.x or compatible

### Reproducible setup

```bash
git clone https://github.com/victorelmc94-jpg/expediente-vivo.git
cd expediente-vivo
npm ci --cache .npm-cache
npm test
npm run gate:stack
npm start
```

Open `http://127.0.0.1:8080`. Select **Reconstruct this case** to run the bundled synthetic
folder. Local mode replaces only the remote model call with a deterministic extractor; PDF
ingestion, deduplication, grouping, validation, reconstruction, persistence contract and UI are
the same code paths. Local mode is a reproducible contract-test baseline; it is not evidence of the
mandatory Gemini runtime and must not be presented as the final live demo.

Expected local test result: **19/19 PASS**.

To inspect the isolated judging view locally without any model or storage access:

```powershell
$env:DEMO_MODE='true'
npm start
```

Open `http://127.0.0.1:8080`. `npm run test:demo` verifies that upload/inference routes are
blocked, only allowlisted synthetic PDFs are readable and no extractor or artifact store exists.

## Vertex AI configuration

Never commit credentials. Copy variable names from `.env.example` and provide values outside the
repository:

```text
GOOGLE_CLOUD_PROJECT=<project-id>
GOOGLE_CLOUD_LOCATION=eu
EXPEDIENTE_STORAGE_BUCKET=<private-bucket-name>
EXPEDIENTE_MODEL=gemini-3.7-flash
EXPEDIENTE_EXTRACTOR=vertex
PORT=8080
```

For local cloud validation, authenticate with Application Default Credentials:

```bash
gcloud auth application-default login
npm run demo:run:vertex
```

No API key or service-account key file is required or supported by the documented deployment.

## Private Google Cloud deployment

The commands below describe the reproducible private deployment. They do **not** enable anonymous
access.

```bash
export PROJECT_ID=<project-id>
export REGION=europe-west1
export BUCKET=<globally-unique-private-bucket-name>
export RUNTIME_SA=expediente-vivo-runtime@$PROJECT_ID.iam.gserviceaccount.com
export IMAGE=$REGION-docker.pkg.dev/$PROJECT_ID/expediente-vivo/app:latest

gcloud services enable \
  aiplatform.googleapis.com storage.googleapis.com run.googleapis.com \
  artifactregistry.googleapis.com cloudbuild.googleapis.com logging.googleapis.com \
  --project "$PROJECT_ID"

gcloud storage buckets create "gs://$BUCKET" \
  --project "$PROJECT_ID" --location EU \
  --uniform-bucket-level-access --public-access-prevention
gcloud storage buckets update "gs://$BUCKET" --lifecycle-file config/gcs-lifecycle.json

gcloud iam service-accounts create expediente-vivo-runtime --project "$PROJECT_ID"
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member "serviceAccount:$RUNTIME_SA" --role roles/aiplatform.user
gcloud storage buckets add-iam-policy-binding "gs://$BUCKET" \
  --member "serviceAccount:$RUNTIME_SA" --role roles/storage.objectCreator

gcloud artifacts repositories create expediente-vivo \
  --project "$PROJECT_ID" --repository-format docker --location "$REGION"
gcloud builds submit --project "$PROJECT_ID" --config cloudbuild.yaml \
  --substitutions "_IMAGE=$IMAGE" .

gcloud run deploy expediente-vivo-private \
  --project "$PROJECT_ID" --region "$REGION" --image "$IMAGE" \
  --service-account "$RUNTIME_SA" --no-allow-unauthenticated \
  --min-instances 0 --max-instances 1 --concurrency 1 \
  --cpu 1 --memory 1Gi --timeout 300 --no-cpu-boost \
  --set-env-vars "GOOGLE_CLOUD_PROJECT=$PROJECT_ID,GOOGLE_CLOUD_LOCATION=eu,EXPEDIENTE_STORAGE_BUCKET=$BUCKET,EXPEDIENTE_MODEL=gemini-3.7-flash,EXPEDIENTE_EXTRACTOR=vertex"
```

Grant `roles/run.invoker` only to named tester identities. Do not add `allUsers` or
`allAuthenticatedUsers` unless a separate, explicitly authorized public-demo decision has been
made.

## Synthetic data

No personal or client data is included.

- `fixtures/golden/`: ten PDFs, two matters, one exact duplicate and one page without a usable
  text layer.
- `fixtures/robustness-v2/`: eleven independently written PDFs with natural variation,
  multipage documents, mixed date/money formats, a renamed duplicate, a contradiction, missing
  evidence and a degraded page.
- `fixtures/robustness-v2/ground-truth.json` was authored before model execution.

Regenerate the primary fixture with `npm run demo:generate`. The independent robustness fixture
is intentionally retained as evaluated evidence rather than regenerated during judging.

## Evaluation evidence

| Gate | Result |
|---|---:|
| Local safety/vertical-slice suite | 19/19 PASS |
| Direct Vertex AI + GCS stability | 5/5 PASS |
| Private Cloud Run, primary dataset | 3/3 and 13/13 PASS |
| Private Cloud Run, independent dataset | 3/3 and 15/15 PASS |
| Critical errors | 0 |
| Supported assertions with complete provenance | 100% |
| High/critical production dependency advisories | 0 / 0 |

The public evaluation summary intentionally omits private Cloud identifiers, logs and object URIs:
[`docs/stack-and-evaluation.md`](docs/stack-and-evaluation.md).

## Security and privacy

- The live processing Cloud Run service remains authenticated and private; only the separate
  synthetic read-only judging service accepts anonymous requests.
- Runtime IAM is limited to Vertex AI use and object creation in one bucket.
- Cloud Storage uses uniform bucket access and enforced public-access prevention.
- Temporary objects are deleted after one day.
- The container runs as the unprivileged `node` user.
- Inputs are limited to 12 PDFs, 20 MiB and 80 pages; PDF extension and magic bytes are checked.
- Secrets, local ADC state, `.env`, artifacts, caches and local tooling are Git-ignored.
- `npm audit --omit=dev`: 21 moderate, 0 high, 0 critical. The previous high
  `GHSA-xcpc-8h2w-3j85` is resolved by the locked `adm-zip` 0.6.0 override.
- No `npm audit fix --force` was used.

The dependency branches are required by ADK and Cloud Storage. Neither affected operation—
OpenTelemetry baggage propagation or UUID caller-provided buffer writes—is reachable from the
allowlisted read-only HTTP surface. The packages remain in the common image, so the residual risk
and controlled public IAM boundary remain documented in [`SECURITY.md`](SECURITY.md).

## Known limitations

- This is a hackathon MVP validated on synthetic data, not a production legal system.
- There is no OCR service. Low-quality or missing text is escalated for human review.
- It detects exact byte duplicates, not near-duplicate documents.
- It does not execute external legal or administrative actions.
- It does not authenticate end users inside the application. The real pipeline retains Cloud Run
  IAM; the judging service is a separate public, synthetic-only, precomputed read-only surface.
- Average validated runtime for 11 PDFs is about 35 seconds.
- Generalization is demonstrated across two synthetic datasets, not real-world client files.

## Third-party and prior-work disclosure

- All application code, product logic, tests, synthetic datasets and submission materials in this
  repository were created for this project beginning August 25, 2026.
- Runtime libraries are third-party open-source packages declared and locked in `package.json` and
  `package-lock.json`: Google ADK, Google Gen AI SDK, Google Cloud Storage client and `pdfjs-dist`.
- `adm-zip` is a transitive ADK dependency pinned through an npm override.
- Synthetic PDF generation uses ReportLab in the development environment; ReportLab is not part
  of the deployed Node.js runtime.
- Deployment uses Google Cloud SDK, Cloud Build and Artifact Registry.
- OpenAI Codex assisted implementation, review and documentation. The repository contains the
  resulting source, deterministic checks and reproducible evidence.
- No proprietary dataset, pre-existing product backend or copied application template is used.
- Gemini 3.7 Flash is invoked at runtime through Vertex AI by Google ADK; it performs semantic
  document interpretation and structured proposal generation. The local deterministic extractor
  is test-only. The separate read-only synthetic judging page explicitly identifies its dossier
  as precomputed and is never represented as a live model execution.

## Public project links

- **Try the synthetic read-only judging demo:**
  https://expediente-vivo-judging-demo-t652hf57ja-ew.a.run.app/
- **Source repository:** https://github.com/victorelmc94-jpg/expediente-vivo
- **Demo video:** https://youtu.be/ToSr4nLRPmY
- **Architecture:** [`docs/assets/architecture.png`](docs/assets/architecture.png)

The judging URL is a verified precomputed snapshot. It performs no uploads, inference or private
storage access. The public video demonstrates the separate real Cloud Run → Google ADK → Gemini
3.7 Flash on Vertex AI → deterministic validation pipeline.
