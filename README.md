# GapHunter

**Finds the skills the market wants and I don't have yet.**

An n8n automation that reads real job postings in the Israeli tech market every week, maps which skills are in demand, compares them with my CV and my learning progress, and sends me one Telegram message with the 2–3 skills to learn next, each with evidence, a syllabus and a project idea.

Built for **AI Quest 1** of the [Place-IL](https://www.linkedin.com/company/place-il/) Playground program.

🎥 **Demo (88 s):** https://youtu.be/4keOKOO8IM8

![GapHunter workflow](docs/workflow-screenshot.png)

---

## How it works

```mermaid
flowchart LR
    A[Weekly schedule / manual] --> B[Fetch jobs<br/>Greenhouse API, 25 companies]
    B --> C[Filter<br/>Israel + junior roles]
    C --> D[Dedup<br/>skip analyzed jobs]
    D --> E[AI: extract skills<br/>Gemini + JSON schema]
    E --> F[Market map<br/>counted in code]
    F --> G[AI: gap analysis<br/>picks gaps by number]
    G --> H[(Airtable<br/>Postings · Skills · Learning Plan)]
    G --> I[Telegram digest]
```

| # | Stage | What happens |
|---|---|---|
| 1 | **Trigger** | Weekly schedule (or manual run for testing). |
| 2 | **Collect & filter** | Fetches ~4,000 postings from 25 companies' official Greenhouse job boards. Regex keeps only junior backend / full-stack / ML / DevOps roles **located in Israel** (~1%). Jobs already in Airtable are skipped, so each job is analyzed once. |
| 3 | **AI extraction** | Gemini extracts the technical skills of each job as JSON validated by a schema. One job at a time to respect rate limits; code normalizes the values. |
| 4 | **Market map** | Code (not AI) counts skills across **all** stored postings, merges aliases (`k8s` = Kubernetes) and saves the top 30 to Airtable. |
| 5 | **Gap analysis** | Code removes the skills in my CV and the skills I marked **Done**. One AI call picks 3 gaps **by number** from the candidate list and adds a reason, a 4-week syllabus and a project idea. |
| 6 | **Weekly digest** | One Telegram message: top skills, my gaps with **links to real postings as evidence**, this week's task, a project idea and my progress. |

## Design decisions

- **AI extracts and reasons; code counts and decides.** Counting, deduplication, name normalization and filtering are deterministic code, so every number in the digest is explainable and reproducible.
- **Select by number, not by name.** Asking the model to copy skill names failed: it merged and renamed them. The model now returns the *number* of a candidate, and code maps it back to the canonical name, so the AI can't invent or rename skills.
- **Validate structure, normalize values.** The JSON schema guarantees the structure. Unexpected values (e.g. a category `"platform"`) are normalized in code instead of failing the whole run.
- **A model per task.** High-volume extraction uses a Flash-Lite model (high rate limits); the single gap-analysis call uses a stronger Flash model. Each has a fallback.
- **The plan adapts.** A skill counts as learned only when it's marked **Done** (= syllabus studied **and** project built). The next run stops recommending it and suggests the next logical step.
- **The human owns the status.** n8n updates counts and plans but never writes the `status` columns in Airtable.

## Resilience

- Retries on every external call (Greenhouse, Gemini, Airtable, Telegram)
- Rate limiting (429) and fallback models for overloaded servers (503)
- Upserts (no duplicates) + dedup (each job analyzed once)
- Guards that fail loudly instead of silently producing nothing
- Save failures are reported in the digest
- A separate **error workflow** sends a Telegram alert with the failed node and error message

## Stack

| Tool | Role |
|---|---|
| **n8n** (self-hosted, Docker) | orchestration |
| **Google Gemini API** | skill extraction + gap analysis |
| **Airtable** | Postings, Skills (market map), Learning Plan |
| **Telegram Bot API** | weekly digest + error alerts |
| **Greenhouse Job Board API** | data source (`boards-api.greenhouse.io/v1/boards/{company}/jobs?content=true`), official API, no scraping |

## Setup

1. Run n8n:
   ```bash
   docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
2. Create the Airtable base: see [`docs/airtable-schema.md`](docs/airtable-schema.md).
3. In n8n, create credentials: **Airtable Personal Access Token**, **Google Gemini API**, **Telegram API** (bot token from @BotFather).
4. Import [`workflows/gaphunter-workflow.json`](workflows/gaphunter-workflow.json) and [`workflows/error-alert-workflow.json`](workflows/error-alert-workflow.json).
5. Connect the credentials to the Airtable, Gemini and Telegram nodes; replace `YOUR_CHAT_ID` in both Telegram nodes.
6. Edit the company list in **Companies**, and your CV in **Find Gaps** (`MY_SKILLS`) and the **Gap Analysis** prompt.
7. In the main workflow's **Settings**, set **Error Workflow** to the error-alert workflow. Run manually, then activate for the weekly schedule.

No secrets are stored in this repository: API keys live only in n8n credentials.

## Limitations & future work

- **Hosting:** runs on a local Docker instance; a scheduled run needs n8n running. Production would use a server or n8n Cloud.
- **Fallback provider:** the fallback model uses the same provider and key, so it shares quota and outages; a second provider would be more independent.
- **Sample bias:** companies with many openings can dominate the sample; a per-company cap would help.
- **No digest on empty weeks:** if there are no new postings, the run stops before the digest.
- **Ideas:** interactive Telegram buttons to update progress, "rising skills" trends once weeks of history exist, more job sources with official APIs, weighting required skills over nice-to-have.

## Lessons learned

- Look at the **raw input and output** before blaming the model: a broken prompt (a missing CV) looked like a model problem.
- **Invisible characters** (trailing spaces, tabs) in field names and mappings caused several bugs; reading the exported JSON found them.
- In n8n, **0 items is a silent stop, not an error**: guards and *Always Output Data* make failures visible.

---

*Author: Falih Samara · CS student, Tel Aviv University*
