# Resume Tailor

A self-hosted job-search workbench: a FastAPI web app and a browser extension that collect job postings, rank them against my real experience, and turn a posting into a one-page, tailored resume in Word or PDF without inventing anything.

![Home page with a Continue card, three counts, next steps and today's searches](screenshots/01-home.png)
*Home: the resume in progress, counts of jobs found, saved and applied, what to do next and today's saved searches (names replaced).*

## Overview

Job hunting means two jobs at once: finding postings worth applying to, and rewriting the resume for each one. I built Resume Tailor to handle both in one place. Postings come in from Indeed through a browser extension (or by pasting), land in a shared job index, and are scored against an "experience bank" of my roles and resume bullets. When a job is worth it, the app drafts a resume from the bank, writes the prompts for whatever LLM chat I already use, and checks every reply against the bank so the final resume contains no made-up numbers or tools.

The finished resume is measured to fit one page and can be printed in any of 38 templates and 18 color sets. The [Outputs](#outputs) section shows real files made by the app.

The app never calls an LLM itself. It writes the prompt, I copy it into a chat, paste the reply back, and the app validates it. Each profile has its own experience bank, saved jobs and resumes; the job index is shared by every profile.

The people, employers and postings in the resume pictures and sample files are made up. Pictures of the job search use replaced names.

This repository holds the documentation, pictures and sample files. The source code is not included.

## Architecture

```mermaid
flowchart LR
  ext["Browser extension (Indeed)<br/>or paste"] --> idx[("Shared job index<br/>SQLite FTS5")]
  bank[("Experience bank<br/>roles + resume bullets")] --> score
  idx --> score["Score each job<br/>against the bank"]
  score --> draft["Draft resume<br/>+ write the prompts"]
  draft -->|"copy a prompt"| llm["LLM (your own chat)"]
  llm -->|"paste the reply"| validate["Validate against the bank<br/>no invented numbers or tools"]
  validate --> final["Tailored one-page resume"]
  draft --> final
  final --> look["Template and colors"]
  look --> files["Word, PDF, plain text"]
  final --> ats["ATS check and Guru"]
```

*The app never calls an LLM itself: it writes the prompt and validates the reply, so the final resume only contains things that are actually in my experience bank.*

## Walkthrough

The app has four pages in the top bar: Home, Saved jobs, Find jobs and Resumes. This walkthrough follows one job from search to download; the less central parts are folded and open with a click. The browser extension and the profile menu sit at the top right. Each row has one main button, and rarely used actions are plain text links.

### Home

Home is the picture at the top of this page. The Continue card reopens the resume I was last working on. The three counts link to the jobs the extension found, the jobs I saved and the ones I applied to. "Next up" lists what needs attention ("Tailor a resume for 6 saved jobs"), and each of today's searches has one Open button that opens every job board for that search.

### Building a job search

![Search form with job titles on the left and a preview of the job-board searches on the right](screenshots/02-search-builder.png)
*A saved search: titles, must-have and excluded words, location and age on the left; a preview of the search for each job board on the right (names replaced).*

Searches live under Find jobs. I type the titles I would take, the words a good posting must have and the ones that rule it out. As I type, the app writes the matching search for Google Jobs, Indeed, LinkedIn and company hiring sites (Greenhouse, Lever, Workday and others). A search can be saved and re-run with one click, or expanded by an LLM prompt that suggests more titles from my experience bank.

### Jobs found

![Jobs found list with fit scores, pay labels, filter reasons and Save and Hide buttons](screenshots/03-jobs-found.png)
*Jobs found: every Indeed job the extension saw while I browsed, best fit first, with pay, language and distance labels (names replaced).*

While I browse Indeed, the extension records every job I open. "Jobs found" ranks them by fit with my experience bank, tags pay above or below my floor (using the top of the posted range), marks jobs that want Spanish, and explains why a job is filtered out (for example "189 mi from the city, limit 30 mi"). Save moves a job to Saved jobs and Hide dismisses it.

### Every job collected

![Job list with filters on the left and fit-ranked postings on the right](screenshots/04-job-index.png)
*Every job collected, sorted by best fit, with filters for posting age, area, pay, language, role family, industry and source (names replaced).*

Every posting the app has collected, from every profile and source, sits in one full-text-searchable index. Filters narrow it by age, area (near me, remote in my region, anywhere), pay floor, Spanish, role family and industry, and each card shows a fit score from 0 to 100. A job can be saved or hidden from here.

### A job posting and its fit

![Job posting detail with pay, facts and fit with the experience bank](screenshots/05-job-posting.png)
*A posting: the full description, extracted facts (pay against my floor, role family, sources, times seen) and the skills from my bank that the posting asks for (names replaced).*

The detail page pulls facts out of the posting: posted pay compared with my floor, role family, whether Spanish is wanted, how often and from where it was seen. The fit panel lists the skills I can prove from my bank and the tools the posting mentions that my bank does not cover yet. "Tailor resume" starts a resume for the job.

### Checking fit against my own work

![Match a job page showing keyword coverage from the bank and the work library](screenshots/06-fit-check.png)
*Fit check: how many of the posting's keywords my bank covers (51%), how many my uploaded work documents can prove (100%), and which keywords to turn into new bullets (names replaced).*

"Match a job" compares a saved posting with both the experience bank and the work library. It shows which keywords are already in the bank and which ones my documents prove but the bank does not mention yet. Below that it lists the passages that make the strongest case, ready to be turned into new bullets.

### Saved jobs

![Saved jobs with stage counts, a list of jobs and results on the right](screenshots/07-saved-jobs.png)
*Saved jobs: counts by stage (To apply, Applied, Interview, Offer, Rejected), each job with its stage and one main button, and application results on the right (sample data).*

Saved jobs tracks each job from "To apply" to an answer; changing the stage records the date. The stage counts also work as a filter. Each job has one main button: "Tailor resume" when it has no resume yet, "Open resume" when it does. The "What's working" panel counts applications, interviews and offers, and compares results by the kind of resume that was sent. "Add a job yourself" takes a link or a pasted posting, with a duplicate check.

### From posting to tailored resume

![New resume form with a job posting pasted in and the strategy options](screenshots/08-new-resume.png)
*Starting a resume: the posting text, company and title, the strategy, and how to start (sample data).*

"Tailor resume" on a saved job, or "New resume", starts a resume for that posting. The app works out whether the job is tech, business or marketing and adjusts its guidance to match. A second strategy targets non-tech roles: it leads with the job's own words and presents technical skills as hours saved.

Every resume then has three steps: Draft, Polish and Download.

![Draft step with a one-page resume, the page fit, the next action and the posting's vocabulary](screenshots/15-final-draft.png)
*Step 1, Draft: the page exactly as it prints, made by the app with no LLM, next to the page fit, the next action and the posting's vocabulary (sample data).*

The app picks the best-matching bullets from the experience bank and fills one page right away. Every line is word for word from the bank, so the draft can be sent as it is. The vocabulary card shows which of the posting's words are on the resume, which are in the bank but not shown, and which are missing. Missing words are left out on purpose, so I can see the real gaps.

The page fit is measured, not guessed. The app lays the resume out and picks the roomiest size that still fits one page, then checks the page count of the Word file too.

### Polishing the draft

![Polish step with a prompt to copy on the left and a box for the reply on the right](screenshots/16-polish-prompt.png)
*Step 2, Polish (optional): copy the prompt into any LLM chat, then paste the reply into the box beside it (sample data).*

The Polish prompt holds the posting, the whole experience bank and the current draft, and starts with the rules the reply has to follow. I paste it into an LLM chat and paste the reply back on the same screen. The app checks the reply against the bank and blocks the download if it finds invented numbers or tools. I can polish again until the checklist is clear, or skip this step.

Small fixes do not need another LLM round. Each edit is saved as a new version and checked again. The same step can pin a bullet so it is always used, or ban one.

### Download

![Download step with the page, a checklist, the template and the download buttons](screenshots/17-after-polish.png)
*Step 3, Download: the page after a polish round, the checklist, the template in use and the Word, PDF and plain text downloads (sample data).*

The checklist covers accuracy, page fit, readability, natural wording, specifics and ATS friendliness. A reply that runs over can be trimmed to one page with a button. Downloading keeps that version as final, so Saved jobs can show which resumes get interviews.

### Templates and colors

![Template picker with color swatches and previews](screenshots/19-template-picker.png)
*The template picker: 18 color sets at the top, then every style drawn with the actual resume (sample data).*

Every preview is the real resume, not a stock picture. Marketing jobs start with a visual template and other jobs with a plain, centered one. Changing the template never changes the words.

![Bold and visual templates in the picker](screenshots/20-bold-templates.png)
*The "Bold and visual" group, with a note on the jobs each style suits (sample data).*

All 38 styles keep the resume as one column of real text, with decorations drawn as shapes behind it, so an applicant tracking system can still read it. Email, LinkedIn and GitHub are clickable links. The [Outputs](#outputs) section shows every style.

### My resumes

![My resumes list with one card for a job](screenshots/22-my-resumes.png)
*My resumes: one card per job, with its status, match score and the kept PDF (sample data).*

Each job keeps one resume, and every downloaded version is kept as final. Open continues the work; Download, "Change look" and Delete are text links on the card.

### ATS check

![ATS check report with a score of 87 and seven categories](screenshots/23-ats-check.png)
*ATS check: the file is read the way an applicant tracking system reads it, then scored against the posting (sample data).*

The check works on resumes made by the app and on uploaded files. It scores seven areas: whether the file can be parsed, sections and dates, keywords, job title, field quality, knock-out requirements and readability. What counts as strong depends on the job: the app matches the posting to an O*NET occupation and uses that field's tasks and measures.

![Keyword table comparing the posting with the resume](screenshots/24-ats-keywords.png)
*Keyword match: each skill the posting asks for, how often it appears, and whether it is on the resume, only in the skills list, or in the bank but not shown (sample data).*

### Guru

![Guru analysis for a security engineer resume](screenshots/25-guru.png)
*Guru: what to include and what to leave off for one posting, worked out by the app from the experience bank (sample data).*

The Guru scores every bullet in the bank against the posting and suggests what to bring in, drop or trim. A suggestion can be applied with one click. An optional prompt asks an LLM for a second opinion, and that reply is checked too.

<details>
<summary><b>More tools on a resume</b>: checks, grading, swaps, history and a learning pack</summary>

The "More tools" menu beside the three steps holds the rest:

| Tool | What it does |
|---|---|
| Score and checks | The match score and every rule the resume was tested against, with what it found. |
| ATS check | The applicant tracking system report shown above. |
| Grade (second opinion) | Asks an LLM to grade the resume against the posting, with a prompt to copy and a reply to paste back. |
| Swaps and tools | Suggests bank bullets that would score better than the ones on the page. |
| Work library evidence | Passages from my uploaded work documents that match this posting. |
| Guru advice | The include and leave-off analysis shown above. |
| History | Every version of the resume for that job. |
| Full rewrite by an LLM | A full rewrite round, using pinned and banned bullets and my notes. |
| Learning pack for this job | Skills to prove or learn for the role, an industry primer and starter projects. |

</details>

### The whole workflow

![How it works panel listing the eight steps from experience bank to tracking](screenshots/how-it-works.png)
*The app's own summary of the workflow on the Home page, from filling the experience bank to tracking the answer (names replaced).*

### Experience bank

![Experience bank with a role and its tagged bullets](screenshots/09-experience-bank.png)
*Experience bank: roles and projects with numbered, tagged bullets; this is the only material the LLM is allowed to use (sample data).*

The bank sits under Resumes and holds roles, projects, skills, certifications and education. Each bullet has an ID (B-001, B-002, ...) and tags, which drive fit scoring and keyword matching. Adding a bullet, a role or a project is one button each.

Bullets are never overwritten. Every edit saves a new version, so I can see how a bullet's wording changed over time.

<details>
<summary><b>Work library</b>: upload old work and search it for resume material</summary>

![Work library with upload area and library statistics](screenshots/11-work-library.png)
*Work library: upload reports, slides, write-ups and spreadsheets; scanned pages are read with OCR (names replaced).*

"Find bullets in old work" on the experience bank opens the work library. It stores documents from past work and coursework (PDF, Word, PowerPoint, Excel, text, web pages and images). Every page is read, scans included, and split into passages. Files stay on the server; nothing is sent anywhere unless I copy a prompt myself.

![Library search results for firewall with filters and highlighted passages](screenshots/12-library-search.png)
*Searching the library: synonyms are added automatically ("firewall" also finds pfSense and OPNsense), with filters by file type, year and document (names replaced).*

The search language supports phrases, OR, exclusion, prefixes, fuzzy matching, NEAR, and field filters such as `type:`, `after:` and `role:`. Selected passages can be sent to "Find bullets", which asks an LLM for new bullets and checks each suggested quote and number against the source document.

</details>

<details>
<summary><b>Finding roles I had not considered</b>: role ideas from an LLM, as cards</summary>

![Find roles results with role cards, fit scores and the manual work to automate](screenshots/13-find-roles.png)
*Find roles: an LLM reply, parsed into role cards with a fit score, my edge and the manual work I would inherit (names replaced).*

"Get role ideas" under Find jobs builds a prompt from my experience bank that asks for non-tech roles where technical skills are a hidden advantage. The reply becomes role cards with ready-made job-board searches and a Learning pack option (skills required with proof or gaps, tools, an industry primer and starter projects).

</details>

### Browser extension

![The extension's popup, badges on search results and a panel on a job posting](screenshots/29-extension-in-use.png)
*The extension in use, shown on a mock-up of a job search page: badges on each result, the toolbar popup and the panel on the open posting (sample data).*

On a job search page the extension marks each result as In Jobs, Applied, Seen or Deleted and adds a fit percentage. The panel on an open posting shows the fit, pay and other labels, and saves the job with its full description in one click.

![Browser extension page with download and install steps](screenshots/14-extension-setup.png)
*Extension setup: download for Firefox or Chrome/Edge, install, connect with a per-profile token, then use it daily (names replaced).*

The Extension link at the top right of the app opens the setup page. It walks through installing the extension, creating a token for the current profile, and connecting over the tailnet. Tokens are listed by device and can be revoked.

<details>
<summary><b>Profiles and colors</b>: several people on one install, and four color themes</summary>

![Profile menu open, with three profiles, four color swatches and links](screenshots/27-profile-menu.png)
*The profile menu: switch profile, pick a color theme, and reach profile editing, job filters, connections and backups (sample data).*

One installation can serve several people, each with separate experience, saved jobs and resumes. The menu at the top right switches between them and holds the settings that are rarely needed.

![Saved jobs in the light Daylight theme](screenshots/28-light-theme.png)
*The same Saved jobs page in Daylight, the light theme (sample data).*

There are four color themes: Executive (navy and blue, the default), Graphite, Evening and Daylight. The page sits in front of a drawn office: a window over a city skyline, a desk, and a monitor that shows a small copy of the page I am on. The skyline's windows light up after dark, and the scene stays still for anyone whose system asks for reduced motion.

</details>

## Outputs

These are real files exported by the app for two made-up people.

| Sample | Template | Files |
|---|---|---|
| Digital marketing resume, after a polish round | Visual, Teal & coral | [Word](reports/Sample_Marketing_Resume.docx), [PDF](reports/Sample_Marketing_Resume.pdf) |
| Security engineer resume, first draft | Network, Graphite & blue | [Word](reports/Sample_Security_Resume.docx), [PDF](reports/Sample_Security_Resume.pdf) |

![Sample marketing resume with a teal header](reports/pages/sample-marketing-resume.png)
*A marketing resume in the Visual template, the default for marketing jobs (sample data).*

![Sample security engineer resume with a dark network header](reports/pages/sample-security-resume.png)
*A security engineer resume in the Network template (sample data).*

The Word and PDF versions share the same sizes, line heights and margins, so they look alike. A plain text version is also available for forms that need pasted text.

### All 38 templates

![Eighteen bold and visual templates](reports/pages/templates-bold.png)
*Bold and visual: 18 styles with illustrated headers and page shapes (sample data).*

![Eleven simple and marketing templates](reports/pages/templates-simple-marketing.png)
*Simple and Marketing: 11 styles, from a plain page for strict application forms to color headers (sample data).*

![Nine Silicon Valley tech templates](reports/pages/templates-tech.png)
*Silicon Valley tech: 9 styles for tech and digital marketing jobs (sample data).*

![One template in all eighteen color sets](reports/pages/template-colors.png)
*The Wave style in all 18 color sets. Every style works in every set (sample data).*

About half of the styles are modeled on published designs and rebuilt from scratch, with no code or artwork copied:

| Modeled on | Styles |
|---|---|
| Kickresume | Wave, Peaks, Bookmark, Blocks, Orbit, Bubble, Leaf |
| Novorésumé | Banner, Social, Frame, Duo, Corner, Contour |
| Venngage | Canvas, Card, Arch |
| RenderCV | Ivy (its Harvard format), Byline |
| Awesome-CV | Highlight |
| Jake's Resume | Engineer |

The other 18 are original designs.

## How it works

- **Application:** a FastAPI app served by uvicorn, with server-rendered templates. It runs as the unprivileged `resumetailor` user under the systemd unit `resume-tailor.service`, which applies database migrations (`alembic upgrade head`) before every start.
- **Hardening:** the unit uses NoNewPrivileges, ProtectSystem=strict, PrivateTmp and a single writable path (`/var/lib/resume-tailor`), and binds port 80 through CAP_NET_BIND_SERVICE instead of running as root.
- **Data:** SQLite with FTS5 full-text indexes for the job index and the work library. Uploaded documents are parsed locally, with Tesseract OCR (English and Spanish) and poppler-utils for scanned PDFs.
- **Resume layout:** one layout definition drives both files: WeasyPrint draws the PDF and python-docx builds the Word file. LibreOffice opens the Word file on the server to count its pages.
- **Occupation data:** the ATS check and Guru use the O*NET 31.0 Database by the U.S. Department of Labor, Employment and Training Administration (CC BY 4.0).
- **Tests:** about 640 automated tests, including generated resumes that try the one-page, nothing-invented and Word-matches-PDF rules in every template.
- **Backups:** `resume-tailor-backup.timer` runs a nightly backup script with a randomized delay, under the same sandboxing as the app.
- **Remote access:** `tailscale serve` provides tailnet-only HTTPS in front of the app. The extension's host permissions are limited to Indeed and my own server, and it authenticates with a revocable per-profile token.
- **LLM use:** the app writes prompts and validates replies; it never calls an LLM API itself.
- **Hosting:** Debian 13 LXC 115 (unprivileged, 2 vCPU, 2 GB RAM, 16 GB disk) on Proxmox node Brazilnode2.

## Tech stack

Python 3.13, FastAPI, Uvicorn, SQLAlchemy and Alembic, SQLite (FTS5), Jinja2 templates with HTMX and plain CSS and JavaScript (no front-end framework), WeasyPrint, python-docx, LibreOffice, Firefox and Chrome/Edge WebExtension (JavaScript), Tesseract OCR, poppler-utils, systemd (service and timer), Tailscale Serve, Debian 13 LXC on Proxmox VE.
