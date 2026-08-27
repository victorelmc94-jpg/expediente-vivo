# Final demo script

The public read-only judging page is not the proof run. The final video uses a fresh authenticated
Cloud Run execution and never presents the precomputed judging snapshot as live inference.

## 3:14 storyboard

- 0:00–0:10 — Start the synthetic PDF run from the private UI.
- 0:10–0:40 — Show the uninterrupted Cloud Run → ADK → Gemini 3.7 Flash on Vertex AI →
  deterministic validation flow.
- 0:40–0:57 — Show PASS, the fresh run ID and the main metrics.
- 0:57–1:21 — Open the first matter: state, amounts and timeline.
- 1:21–1:43 — Show `PARTY_ALLEGATION` and explain that a claim is not promoted to a fact or
  recognized debt.
- 1:43–2:02 — Show the deadline and its correct target party.
- 2:02–2:25 — Follow one assertion to document, page, exact fragment, offsets and hashes.
- 2:25–2:42 — Show uncertainty, human review and the separate second matter.
- 2:42–2:50 — In Cloud Logging, filter `vertical_slice_completed` by the same run ID.
- 2:50–3:02 — Show that run's `run_report.json`: model, extractor mode,
  `model_events[].usage_metadata`, token counts and PASS.
- 3:02–3:14 — Close on the architecture: ADK → Gemini/Vertex → deterministic gates → dossier.

The UI, Cloud Logging filter and report must display the same run ID. Project, account, bucket,
service-account and internal URI details remain cropped. All visible documents are synthetic.
