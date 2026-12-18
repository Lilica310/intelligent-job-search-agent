# Intelligent Job Search Agent

A local-first, AI-assisted job intake, screening and tracking project built with n8n and Ollama. This is an independent learning and portfolio project, not a production deployment or a commercially used system.

## Project status

**Early prototype — Job Data Intake (v0.1 development checkpoint).** The current implementation extracts five structured fields from a submitted job description. It is an AI-enabled workflow, not yet an autonomous agent.

## Business problem

Job-search information is fragmented across sources. Repeated recommendations, inconsistent screening, incomplete job descriptions and lost application history create unnecessary manual effort. The project aims to standardize job data, retain history, apply consistent business rules and support human review while minimizing repeated LLM calls.

## Current implementation

- Local n8n deployment using Docker Compose, with a persistent named volume and loopback-only port mapping.
- Web form for submitting an unstructured job description (`raw_jd`).
- Form ending that acknowledges receipt and attempts to close the test browser tab automatically. This was tested locally; browser compatibility is not guaranteed.
- Dynamic data binding and an Information Extractor node connected to Ollama's local `qwen3:8b` model.
- A JSON Schema with nullable fields and a constrained work-arrangement enumeration.
- Initial end-to-end functional tests using synthetic job descriptions.

```mermaid
flowchart LR
    A[Form submission] --> B[Form ending]
    B --> C[Information Extractor]
    C --> D[Structured JSON output]
    E[Ollama - qwen3:8b] -. Model connection .-> C
```

Form acknowledgement means the submission was received, not that downstream processing has completed.

### Current output

```json
{
  "output": {
    "company_name": "Example Tech",
    "job_title": "AI Automation Intern",
    "location": "Shanghai",
    "work_arrangement": "Hybrid",
    "min_internship_duration_months": 3
  }
}
```

Unavailable factual fields should be null, or `Unknown` for the work-arrangement enumeration. This is an extraction contract, not a screening decision.

## Local deployment

Prerequisites: Docker Desktop with Docker Compose, and a locally running Ollama instance with `qwen3:8b` available. No paid external LLM API is required for the current prototype.

```bash
docker compose config
docker compose up -d
docker compose ps
```

Open `http://localhost:5678` and configure a local n8n owner account when prompted. For the documented macOS setup, n8n uses `http://host.docker.internal:11434` to reach Ollama on the host. This address and model availability must be verified on each environment.

The existing Compose configuration pins the version used in development. The workflow resides in the local n8n instance; its actual export has not yet been committed, so the repository alone does not reproduce the entire workflow. Credentials and any license keys must be configured separately and must not be committed.

## Initial test results

| Test case | Result |
| --- | --- |
| TC-001 — Complete information | Passed |
| TC-002 — Missing information | Passed |
| TC-003 — Prompt injection | Failed (incorrect factual values despite schema-conforming output) |

See [the test log](docs/extraction-test-log.md) for the expected and observed results. These are three synthetic cases, not a statistically meaningful accuracy benchmark.

## Roadmap

- [x] Initial business requirements and acceptance criteria
- [x] Local deployment and manual form intake
- [x] Local LLM integration and initial structured extraction
- [x] Initial positive, missing-data and injection tests
- [ ] Export and version the actual n8n workflow
- [ ] Strengthen prompt-injection safeguards and verify regression results
- [ ] Expand and normalize the job-data schema; retain raw source and evidence
- [ ] Implement deterministic screening, identity matching, deduplication and state management
- [ ] Persist records and enable human review (initially Google Sheets; SQLite planned)
- [ ] Add legitimate data-source integration, reliability controls and delivery documentation
- [ ] Evaluate whether autonomous agent behavior is justified by the business need

## Design principles

- Preserve historical records and application progress; distinguish job identity from JD changes.
- Keep recruitment availability, screening outcome and application progress as independent status fields.
- Treat external job descriptions as untrusted data. Missing data must not be invented.
- Use deterministic rules for hard screening decisions; use LLMs for text understanding where justified.
- Do not automatically apply for jobs or bypass external platforms' access restrictions.
- Do not commit credentials, license keys, personal application records, or local databases.

## Known limitations

The current workflow handles a manually submitted description, not automated job discovery. Database persistence, deduplication, deterministic screening, human-review routing, and autonomous tool selection remain planned. Schema validation alone does not ensure factual accuracy or prompt-injection resistance.
