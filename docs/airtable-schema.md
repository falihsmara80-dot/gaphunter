# Airtable schema

Base: **Job Market Radar**, 3 tables. Field names must match **exactly** (watch for trailing spaces).

## Postings: one row per analyzed job

| Field | Type | Notes |
|---|---|---|
| `job_id` | Single line text | primary field; Greenhouse job id, used for dedup and upsert |
| `title` | Single line text | |
| `company` | Single line text | Greenhouse board name |
| `url` | URL | link to the posting |
| `location` | Single line text | |
| `seniority` | Single select | `junior`, `mid`, `senior`, `unknown` |
| `skills` | Long text | readable list |
| `skills_json` | Long text | full JSON (name, category, level), read by the aggregation |
| `analyzed_at` | Date (with time) | |

## Skills: the market map (top 30)

| Field | Type | Notes |
|---|---|---|
| `skill` | Single line text | primary field; upsert key |
| `category` | Single select | `language`, `framework`, `tool`, `cloud`, `database`, `concept` |
| `job_count` | Number | postings that mention the skill |
| `required_count` | Number | postings that require it |
| `share_pct` | Number | % of analyzed postings |
| `jobs` | Long text | posting titles |
| `status` | Single select | `To learn`, `In progress`, `Done`, `Already have`; **manual only, never written by n8n** |

## Learning Plan: the gaps and my progress

| Field | Type | Notes |
|---|---|---|
| `skill` | Single line text | primary field; upsert key |
| `priority` | Number | 1–3 |
| `why` | Long text | reason, with demand numbers |
| `syllabus` | Long text | 4 weekly steps |
| `project` | Long text | portfolio project idea |
| `generated_at` | Date (with time) | |
| `status` | Single select | `To start`, `In progress`, `Done`; **manual only**. `Done` = syllabus studied **and** project built; the next run treats it as a learned skill |
