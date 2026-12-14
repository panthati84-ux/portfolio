# Clarity | Clinical prior authorization assistant

[Open the interactive demo](https://panthati84-ux.github.io/portfolio/clinical-review/)

Clarity shows how a reviewer can trace a draft recommendation back to a clinical note. The examples use fictional records and a fictional payer checklist. Never enter real patient information.

## Try a review

1. Open PA-10482. Select **Prior imaging** to see why the report is missing.
2. Open **NS-72148** and choose a requirement to highlight the matching passage.
3. Choose **Complete review**, save a request for information and check the case queue.
4. Compare PA-10483, which has evidence for all four items. Refresh to reset.

## Run locally

Open index.html directly in a modern browser. Alternatively, run `python -m http.server 8000` in this directory and visit http://localhost:8000. No keys, dependencies or build step are required.

## Implementation

HTML, CSS and JavaScript run entirely in the browser. Three fixtures provide prewritten note sections, masked placeholders and codes. The first three criteria have fixed evidence. A simple check for an attached report drives the fourth criterion and draft. Section indexes link checklist items to text spans. Notes and review outcomes live in memory only.

## Proposed AI backend

| Stage | Planned implementation | Validation |
| --- | --- | --- |
| Intake | FastAPI and Azure Document Intelligence would retain PDF page and bounding box references. Presidio would flag identifiers before model access. | Block uncertain redactions and test with seeded identifiers. |
| Retrieval | Filter by payer, version and procedure code. Fuse BM25 and dense vector rankings in Qdrant. | Measure recall against labeled policy sections and near-match codes. |
| Verification | LangGraph would check each criterion against quoted spans, retry retrieval once and escalate unresolved evidence. | Reject unsupported citations and test negated findings. |
| Review | Map verified spans to PDF coordinates and require human sign-off. | Track overrides and audit access. Use RAGAS on synthetic evaluation sets. |

These backend stages are design proposals. The demo uses no OCR, language model, automated redaction or real payer integrations. It has no clinical validation or HIPAA compliance certification. No time savings or accuracy improvements have been measured.
