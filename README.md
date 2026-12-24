# Job Tracker & AI News

> **Automated Rust Job Agent + Installable PWA Dashboard**  
> Finds relevant jobs 4× a day using AI web search & RSS, scores them against your profile, drafts cover letters, and tracks AI news — all hosted free on GitHub Pages.

[![GitHub Pages](https://img.shields.io/badge/Dashboard-GitHub%20Pages-blue?style=flat-square&logo=github)](https://sairushi-gadakh.github.io/job-finder/)
[![Built with Rust](https://img.shields.io/badge/Agent-Rust-orange?style=flat-square&logo=rust)](agent/Cargo.toml)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey?style=flat-square)](LICENSE)

---

## How It Works

```text
GitHub Actions (4× daily)
   ├── 1. Search jobs (Groq Web Search + Google Alerts RSS)
   ├── 2. Deduplicate, filter by skill & age (≤ 10 days)
   ├── 3. Score matches & draft cover letters (Groq AI)
   ├── 4. Fetch & summarize AI News (Google News RSS)
   └── 5. Publish jobs.json + Dashboard to GitHub Pages
```

You stay in full control — the agent **never** logs into job boards or applies on your behalf.

---

## Quick Setup (5 Minutes)

1. **Get a free Groq API key** at [console.groq.com](https://console.groq.com) → **API Keys** → **Create API Key**.
2. **Add the secret** in your repo: **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `GROQ_API_KEY`
3. **Enable GitHub Pages**: **Settings → Pages → Source: GitHub Actions** *(repo must be Public)*.
4. **Customize your profile**:
   - Edit `profile.json` (skills, search queries, locations, exclusions).
   - Replace `site/resume/Resume.pdf` with your own resume *(keep phone/address out since it's public)*.
5. **Run it**: **Actions → Job Agent → Run workflow**.
6. **Open your dashboard**: `https://sairushi-gadakh.github.io/job-finder/` and click **Install app** (PWA).

---

## Key Features

| Feature | What it does |
|---|---|
| **Smart Job Search** | Rotates through your `searches` in `profile.json` + free **Google Alerts RSS** feeds. |
| **AI Scoring & Letters** | Scores each job against your skills and drafts a tailored cover letter (for scores 60+). |
| **Recruiter Email Detection** | Extracts recruiter emails when listed in hiring posts so you can apply in one click. |
| **One-Click Email + Resume** | Opens your email app with the cover letter pre-filled and `Resume.pdf` attached. |
| **AI News Briefing** | Collects AI news by country & company from Google News RSS with a 5-point AI summary. |
| **Offline PWA** | Installable on mobile & desktop; tracks *Applied, Interview, Offer, Rejected* locally. Mark closed jobs *Not applicable* to hide them from every other tab. |

---

## Project Structure

| Path | Purpose |
|---|---|
| `profile.json` | Your skills, search queries, locations, exclusions, and news topics |
| `agent/src/main.rs` | Rust agent: job search, deduplication, scoring, cover letters |
| `agent/src/news.rs` | Rust module: Google News RSS + AI briefing |
| `site/index.html` | Dashboard UI (Jobs tracker, charts, cover letters, AI News) |
| `site/resume/Resume.pdf` | Public resume attached to email applications |
| `.github/workflows/job-agent.yml` | Runs at 8 AM, 12 PM, 4 PM & 8 PM IST (with catch-up checks) & deploys to Pages |

---

## Customization & Tips

<details>
<summary><strong>1. Schedule (4× Daily IST)</strong></summary>

The agent is scheduled for **8 AM, 12 PM, 4 PM and 8 PM IST**. GitHub cron jobs can be delayed or skipped, so catch-up checks follow about every 15 minutes and run only if the current slot hasn't run yet:

| Slot | IST Window |
|---|---|
| 0 | 8:00 AM – 11:59 AM |
| 1 | 12:00 PM – 3:59 PM |
| 2 | 4:00 PM – 7:59 PM |
| 3 | 8:00 PM – 3:59 AM |

</details>

<details>
<summary><strong>2. Adding Free Google Alerts (Recommended)</strong></summary>

LinkedIn hides most job pages from search engines. To get more LinkedIn jobs without using AI tokens:
1. Go to [google.com/alerts](https://www.google.com/alerts) and enter a query (e.g. `site:linkedin.com/jobs ".NET" lead Hyderabad`).
2. Click **Show options** → **Deliver to: RSS feed** → **Create alert**.
3. Copy the RSS link and paste it into `profile.json` → `"alert_feeds"`.

</details>

<details>
<summary><strong>3. Privacy & Data Storage</strong></summary>

- **Database:** `jobs.json` on GitHub Pages stores jobs, run logs, and AI news (auto-pruned after 10 days for jobs, 7 days for news).
- **Tracker Statuses:** *Applied / Interview / Offer* statuses are saved in your browser's `localStorage`. Use **Backup / Restore** in the dashboard to sync across devices.
- **Public Repo:** Everything in `profile.json`, `jobs.json`, and `site/resume/Resume.pdf` is public. Keep phone numbers and home addresses out of these files.

</details>

---

© 2026 Sairushi Gadakh · [CC BY-NC 4.0](LICENSE) · [Project Purpose & Use](docs/project-purpose-and-use.md)
