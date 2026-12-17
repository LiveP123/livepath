<div align="center">
  <img src="livepath_wordmark.png" alt="LivePath - Automated Career Intelligence" width="320" />
</div>

# LivePath — Automated Career Intelligence & Learning Roadmap

An end-to-end AI automation pipeline built with **n8n**, **Google Gemini**, a custom **RTL HTML/JS Web Interface**, **Greenhouse Public Job Board API**, **CSV Export**, and **Gmail (SMTP)**.

**LivePath** compares real-world software engineering and tech job requirements in Israel against a candidate's resume (`data/genericCV.md`), identifies missing technical skills ranked by market demand, designs portfolio-grade mini-projects tailored to existing experience, and delivers a styled RTL HTML report straight to the inbox.

## Architecture & Workflow

```text
┌─────────────────────────────┐      ┌──────────────────────────────────────────────┐
│   1. Scheduled Market Scan  │      │         2. On-Demand Web UI (index.html)     │
│  Schedule Trigger (Weekly)  │      │  Paste Job URL ──► POST /webhook/extract-job │
│  Greenhouse API (8 Cos.)    │      │  Fetch HTML ──► Strip Noise ──► Gemini Parse │
│  Filter & Normalize Jobs    │      │  Auto-Fill Form ──► POST /webhook/submit-job │
└──────────────┬──────────────┘      └──────────────────────┬───────────────────────┘
               │                                            │
               └─────────────────────┬──────────────────────┘
                                     ▼
                    ┌─────────────────────────────────┐
                    │  Merge & Bundle Job Payloads    │
                    └────────────────┬────────────────┘
                                     ▼
                    ┌─────────────────────────────────┐
                    │ Read Resume (data/genericCV.md) │
                    └────────────────┬────────────────┘
                                     ▼
                    ┌─────────────────────────────────┐
                    │  Gemini AI Skill-Gap Analysis   │
                    │ (Strict JSON Schema + Projects) │
                    └────────────────┬────────────────┘
                                     │
                 ┌───────────────────┴───────────────────┐
                 ▼                                       ▼
┌─────────────────────────────────┐     ┌─────────────────────────────────┐
│  skill_gaps.csv (Notion-ready)  │     │  Build BiDi-Safe HTML & Gmail   │
└─────────────────────────────────┘     └─────────────────────────────────┘
```

### n8n Node Flow (`LivePath - Place IL` — 22 Nodes)

```text
LivePath - Place IL
├── Branch 1: Automated Market Scan
│   └── Schedule Trigger (weekly, 09:00)
│       └── Target Companies (8 Greenhouse slugs)
│           └── Fetch Greenhouse Jobs
│               └── Filter & Normalize Jobs ──────────────────────► Merge (Input 1)
│
├── Branch 2: Web UI Job Submission
│   └── Receive Submitted Job (POST /webhook/submit-job)
│       └── Normalize Manual Job ─────────────────────────────────► Merge (Input 2)
│
├── Branch 3: Smart URL Extraction (standalone request/response)
│   └── Receive Job URL (POST /webhook/extract-job)
│       └── Fetch Job Page
│           └── Clean Page HTML (JSON-LD + meta + visible text)
│               └── Extract Job Details (Gemini)
│                   └── Parse Job JSON
│                       └── Return Job Details (back to index.html)
│
└── Shared Analysis, Export & Reporting Pipeline
    └── Merge
        └── Bundle Jobs
            └── Read/Write Files from Disk (data/genericCV.md)
                └── Extract from File
                    └── Analyze Skill Gaps (Gemini)
                        └── Parse Skill Gaps
                            └── Convert to File
                                └── Read/Write Files from Disk1 (skill_gaps.csv)
                                    └── Build HTML Report
                                        └── Send Skill Gap Report (Gmail SMTP)
```

### 1. Automated Market Ingestion (`Schedule Trigger` + Greenhouse API)
* Runs weekly (`triggerAtHour: 9`) across 8 benchmark Israeli tech companies via the public Greenhouse Job Board API (`https://boards-api.greenhouse.io/v1/boards/{slug}/jobs?content=true`): **AppsFlyer**, **Monday.com**, **Gong**, **Melio**, **Payoneer**, **Riskified**, **Redis**, and **JFrog**.
* **`Filter & Normalize Jobs`:** Filters for Israeli locations and target entry-level/engineering roles (`student`, `junior`, `intern`, `graduate`, `entry`, `associate`, `qa`, `quality`, `accessibility`, `a11y`, `automation`, `test`, and Hebrew equivalents), excludes irrelevant or senior roles, removes duplicates by job ID (or company + title), and strips HTML (truncated to 1,400 chars per description). If fewer than 5 roles match the target filter, it falls back to up to 25 normalized listings.

### 2. Interactive Web Frontend (`index.html`) & Dual Webhook Modes
* **Auto-Extract Mode (`POST /webhook/extract-job`):** Paste a job posting URL in the form. n8n fetches the page (`Fetch Job Page` with `retryOnFail`), preserves embedded `JobPosting` `application/ld+json` structured data and `meta description` / `og:description` before stripping scripts/styles (`Clean Page HTML`, capped at 12,000 chars), extracts `title`, `company`, `location`, and `description` via Gemini (`Extract Job Details`), and returns clean JSON (`Parse Job JSON` -> `Return Job Details`) to auto-fill the form in real time.
  * *Note:* Job boards rendered solely via client-side JavaScript (SPAs) may not include full descriptions in the initial HTML fetch; in those cases, use Manual Mode below.
* **Manual Fallback & Confirmed Submission (`POST /webhook/submit-job`):** Allows editing auto-filled details or pasting gated job descriptions directly from the form. `Normalize Manual Job` standardizes the payload before feeding it into the shared pipeline.

### 3. AI Skill Gap Analysis (`Analyze Skill Gaps`)
* Reads `data/genericCV.md` from disk (`Read/Write Files from Disk` -> `Extract from File`) and merges it with bundled job descriptions (`Bundle Jobs`).
* Uses **Google Gemini** (`models/gemini-3-flash-preview` via `@n8n/n8n-nodes-langchain.googleGemini`) to identify **3 to 5 high-impact missing or underdeveloped technical skills**, returning a strict JSON array containing:
  * `skill_name`, `market_frequency`, `priority_domain`, `sample_companies`
  * `gap_analysis` (concise Hebrew explanation addressed directly in second person)
  * `mini_project_title` and `mini_project_plan` (3 concrete portfolio steps building on the candidate's actual projects)
  * `official_doc_title` and `official_doc_url` (direct official documentation or quickstart links — never Google search links)
* Includes `Parse Skill Gaps` validation to strip Markdown fences and guard against malformed JSON.

### 4. CSV Export & Styled RTL HTML Email Report
* **`skill_gaps.csv`:** Converts structured skill-gap items to CSV (`Convert to File` -> `Read/Write Files from Disk1`), ready for spreadsheet analysis or optional import into a **Notion** database. *(Note: no direct Notion API node is included in `workflow.json`.)*
* **`Build HTML Report` & `Send Skill Gap Report`:** Generates a responsive RTL HTML email with BiDi spacing normalization (`&rlm;` handling for mixed Hebrew/English text), `escapeHtml` sanitization, `http` URL checks, embedded `LivePath` wordmark, portfolio mini-project callouts, and direct documentation buttons, delivered via Gmail SMTP.

## System Walkthrough & Screenshots

### 1. Architecture Overview (n8n)
![LivePath n8n workflow overview](screenshots/01-n8n-overview.png)

### 2. Automated Batch Scan (Schedule Trigger + Greenhouse API)
**In progress** (fetching 8 target companies and running `Analyze Skill Gaps`):
![Batch scan in progress](screenshots/02-n8n-batch-in-progress.png)

**Completed** (32 jobs processed -> 5 skill gaps identified -> email sent):
![Batch scan completed](screenshots/03-n8n-batch-success.png)

### 3. Single-Job Flow via Web UI (URL Extraction & Manual Submission)
**Empty input form (`index.html`):**
![Empty LivePath form](screenshots/04-ui-empty-form.png)

**Extracting job details from URL (Web UI & n8n `extract-job` branch):**
![Extracting job from URL in UI](screenshots/05-ui-extracting-url.png)
![n8n URL extraction completed](screenshots/06-n8n-url-extraction-success.png)

**Auto-filled job details ready for editing or submission:**
![Filled form after URL extraction](screenshots/07-ui-filled-form.png)

**Submitting for gap analysis (Web UI & n8n `submit-job` branch):**
![Gap analysis submitted confirmation](screenshots/08-ui-gap-analyzer-submitted.png)
![n8n manual job submission completed](screenshots/09-n8n-manual-submit-success.png)

### 4. Output — Personalized HTML Email Report
![LivePath HTML email report preview](screenshots/10-email-report.png)

## Repository Structure

```text
livepath/
├── workflow.json           # Sanitized n8n workflow (22 nodes, pinData cleared)
├── index.html              # Interactive RTL web interface (URL extractor + submit form)
├── livepath_wordmark.png   # Project wordmark used in UI, email reports, and README
├── skill_gaps.csv          # Sample CSV output generated by the pipeline
├── data/
│   └── genericCV.md        # Anonymized sample resume used by the workflow
├── screenshots/            # Ordered walkthrough screenshots (01–10)
├── .gitignore              # Blocks .env, local data/cv.md, archives, and raw videos
└── README.md               # Project documentation, architecture diagrams, and setup
```

*Kept locally and excluded via `.gitignore`:* `.env`, personal `data/cv.md`, local caches, ZIP archives, and raw video recordings.

## How to Run Locally

1. **Import the Workflow into n8n:**
   * Open your local n8n instance, choose **Import from File**, and select `workflow.json`.
2. **Configure Credentials:**
   * Assign your **Google Gemini (PaLM) API** credential to both `Analyze Skill Gaps` and `Extract Job Details` (two separate credentials can be used to distribute quota).
   * Assign your **SMTP** credential (e.g., Gmail App Password) to `Send Skill Gap Report`.
3. **Update Personal Settings in the Workflow:**
   * In `Send Skill Gap Report`, replace `your-email@example.com` in `fromEmail` and `toEmail` with your own address.
   * The workflow points to `data/genericCV.md` by default (anonymized sample included in the repo). To use your own resume, save it as `data/cv.md` (git-ignored) and update the path in `Read/Write Files from Disk` if needed. *(On self-hosted n8n 2.x, local file access is restricted unless configured via `N8N_RESTRICT_FILE_ACCESS_TO` or placed under `~/.n8n-files`.)*
   * Verify `LOGO_URL` in `Build HTML Report` points to `https://raw.githubusercontent.com/LiveP123/livepath/main/livepath_wordmark.png`.
4. **Activate & Run:**
   * Click **Save** and publish/activate the workflow so both webhook endpoints (`/webhook/extract-job` and `/webhook/submit-job`) and the weekly schedule are live.
   * Open `index.html` in your browser, paste a job URL (or enter details manually), and click to analyze.
   * Check your inbox for the formatted HTML report and inspect the generated `skill_gaps.csv`.

## Engineering & Security Notes

* **Privacy Sanitization:** The exported `workflow.json` contains empty `pinData`, no embedded API keys or passwords, placeholder email/file paths, and no personal resume content. Personal `cv.md` and `.env` files are excluded via `.gitignore`.
* **SSL Verification (`Fetch Job Page`):** If running behind a corporate or ISP SSL-inspecting proxy, `allowUnauthorizedCerts` may be needed locally; set it to `false` in standard production environments.
* **CORS (`allowedOrigins`):** Both webhooks default to `*` for local `index.html` testing; restrict this to your deployed frontend origin in production.
* **Model & Latency Tuning:** Both Gemini nodes use `models/gemini-3-flash-preview` with `retryOnFail` enabled and short retry intervals (`1000–2000 ms`). Keeping `Clean Page HTML` focused on `JobPosting` JSON-LD and `meta description` prevents unnecessary payload bloat.

---

**Built by Chaya V.** | [github.com/LiveP123/livepath](https://github.com/LiveP123/livepath)