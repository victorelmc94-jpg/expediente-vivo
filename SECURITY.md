# Security and privacy

All public fixtures and demo output are fully synthetic. Do not submit real personal, legal,
financial or client documents to this hackathon MVP.

The live processing service is designed for authenticated Cloud Run access and private temporary
Cloud Storage. The public judging deployment is a separate `DEMO_MODE=true` process that serves an
allowlisted precomputed snapshot. It constructs no model or storage client and rejects upload and
inference routes.

Credentials must be supplied only through Google Application Default Credentials or the Cloud Run
runtime identity. Never commit `.env`, ADC files, API keys, service-account keys, cookies or tokens.

`npm audit --omit=dev` currently reports 21 moderate, zero high and zero critical production
findings. The advisories propagate through Google ADK and Google Cloud Storage dependency branches.
The exposed read-only demo does not import those branches, does not accept arbitrary baggage headers
for telemetry propagation and does not call UUID APIs with caller-provided buffers. This is a
documented residual risk, not a claim that the packages are vulnerability-free.

The system is a prototype, not legal advice or a production document-processing service.
