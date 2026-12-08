# OncoBrief (Health-a-thon 2026)

Clinician-facing consultation-readiness tool for oncologists (Health-a-thon 2026, Cancer Care · NCG track, team TripleT). It gives a doctor a short, chronological, non-diagnostic brief of a patient's records before each consultation.

## Architecture
One central database per hospital, one backend, three apps (Patient, Staff, Doctor).
- Records are tagged by document type, date and time at upload (no AI sorting).
- AI (RAG) is used only to summarise a patient's stored records on request.
- Patient ID plus optional ABHA ID field. No Aadhaar data stored.

## Prototype status
`mvp/index.html` is a single-file clickable demo with fabricated data. It shows the patient symptom form, staff/lab upload, QR-style lookup, the three visit types (New, Follow-up, Hospital Transfer) and report search. The brief is rule-based; the LLM call is not wired in. Hospital-transfer history is simulated and stands in for ABDM exchange.

## Run
Open `mvp/index.html` in a browser.

## Planned stack (month build)
FastAPI + PostgreSQL, object storage for files, Tesseract OCR, embeddings + vector search for retrieval, one LLM API call for summarisation, React web app (html5-qrcode for scanning).

## Round 2

The team took OncoBrief into Round 2 as a full application: patient, doctor/nurse and staff apps around one consented patient folder, with check-ins in English, Hindi and Marathi, source-linked briefs, a consultation scribe, triage and scheduling, and a strict rule that **AI suggests, the treating doctor signs anything clinical**. Stack: FastAPI backend, React (Vite) PWA frontends, local OCR, Docker, CI.

- Round 2 feature plan (23 pages): [`docs/round2_feature_plan.pdf`](docs/round2_feature_plan.pdf)
- Full Round 2 implementation (team repository): [SachinBudania781/oncobrief](https://github.com/SachinBudania781/oncobrief)

## Repo layout
```
mvp/index.html                        Round 1 single-file clickable prototype
docs/supporting_doc.md                Round 1 solution write-up
docs/round2_feature_plan.pdf          Round 2 feature plan
```

## Scope
Not diagnosis, treatment advice, risk scoring or data interpretation. A human clinician reads the brief and decides.
