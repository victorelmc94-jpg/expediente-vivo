# Third-party and prior-work disclosure

All application code, deterministic rules, tests, synthetic datasets and submission materials were
created for Expediente Vivo beginning August 25, 2026.

Runtime dependencies are declared and locked in `package.json` and `package-lock.json`:

- Google Agent Development Kit (`@google/adk`)
- Google Gen AI SDK (`@google/genai`)
- Google Cloud Storage client (`@google-cloud/storage`)
- Mozilla PDF.js (`pdfjs-dist`)
- `adm-zip`, used transitively by Google ADK and pinned through an npm override

ReportLab was used only to generate synthetic PDFs and is not part of the deployed Node.js runtime.
Google Cloud SDK, Cloud Build and Artifact Registry support deployment. OpenAI Codex assisted with
implementation, review and documentation.

No proprietary dataset, pre-existing product backend or copied application template is included.
No open-source license is granted for this repository unless the owner later adds one explicitly;
third-party components remain governed by their respective licenses.
