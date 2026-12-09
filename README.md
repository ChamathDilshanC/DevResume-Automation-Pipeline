<div align="center">

<img src="https://github.com/ChamathDilshanC/resume-core/blob/main/assets/logo-wordmark.png" alt="DevResume" width="360" />

### Event-driven Software Engineering resume pipeline — zero manual backend code, zero self-hosted infrastructure.

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-orchestration-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Puppeteer](https://img.shields.io/badge/Puppeteer-PDF_render-40B5A4?style=for-the-badge&logo=puppeteer&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-admin_dashboard-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![AI](https://img.shields.io/badge/AI-bullet_generation-8A2BE2?style=for-the-badge&logo=openai&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-CV_bot-5865F2?style=for-the-badge&logo=discord&logoColor=white)

</div>

---

## 🤖 New: get your CV from Discord

> **Type `/cv` in Discord and the bot replies with your latest resume PDF.**
> Add a role, a company or a job post, and it tailors a one-off CV for that
> application. Your saved resume isn't changed, nothing is committed, and no
> server runs between requests.

<p align="center">
  <img src="docs/assets/discord-cv-bot-preview.svg" alt="Discord CV bot: /cv returns the PDF; right-click a job post, then Apps → Generate tailored CV" width="100%" />
</p>

| What you do in Discord | What you get back (in about 2–3 minutes) |
|---|---|
| `/cv` | Your **general-purpose CV** for any job: no headline, no company and no closing declaration. Your saved role isn't used. |
| `/cv role:Associate Software Engineer` | That headline, with a generic declaration ("…serve in your esteemed organization") |
| `/cv role:Associate Software Engineer company:Acme` | That headline, with a declaration naming the company |
| `/cv … declaration:Show` or `declaration:Hide` | The declaration shown or hidden, whatever the role |
| `/cv use_saved:true` | A blank role or company is filled from the ones saved in resume-admin |
| `/cv … job_description:<paste the post>` | The projects and bullets most relevant to that post are picked from your saved resume (nothing is invented) |
| `/cv … template:Apex (ATS)` · `private:true` | Any of the six templates for this CV only · a reply only you can see |
| Right-click a job post → **Apps → Generate tailored CV** | Gemini reads the role and company from the post, then a CV tailored to it |

### The full flow

```mermaid
flowchart TB
    U(["👤 You in Discord<br/>/cv or Apps → Generate tailored CV"])

    subgraph DISCORD["Discord"]
        I["Signed interaction<br/>(Ed25519)"]
        R["Bot reply<br/>thinking… → queued → generating → ✅ PDF"]
    end

    subgraph ADMIN["resume-admin · Vercel"]
        V{"Signature valid?<br/>Owner allowlisted?"}
        D["Reply 'thinking…'<br/>in under 3 s"]
        X["after(): Gemini extracts<br/>role + company from a job post"]
        S["Seal the request<br/>AES-256-GCM"]
    end

    subgraph CORE["resume-core · GitHub Actions (public)"]
        W["generate-discord-resume.yml<br/>open + validate the request"]
        G["generate-pdf.js<br/>role · company · job post · template"]
    end

    DATA[("resume-data<br/>private")]

    U --> I --> V
    V -- "no" --> N["401 / 'owner only'"]
    V -- "yes" --> D --> R
    D --> X --> S -->|"workflow_dispatch<br/>(ciphertext only)"| W
    DATA -->|checkout| G
    W --> G -->|"PATCH reply + resume.pdf"| R

    style DISCORD fill:#eef0ff,stroke:#5865f2,color:#111827
    style ADMIN fill:#f5f5f5,stroke:#111827,color:#111827
    style CORE fill:#eff6ff,stroke:#1d4ed8,color:#111827
    style DATA fill:#fef2f2,stroke:#dc2626,color:#111827
    style N fill:#fff7ed,stroke:#ea580c,color:#111827
```

### Step by step

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant Discord
    participant Admin as resume-admin<br/>/api/discord/interactions
    participant Gemini
    participant Actions as resume-core<br/>GitHub Actions
    participant Data as resume-data (private)

    You->>Discord: /cv role company job_description
    Discord->>Admin: POST interaction (Ed25519-signed)
    Admin->>Admin: verify signature, allowlisted user?
    Admin-->>Discord: type 5 "thinking…" (under 3 s)
    opt Apps → Generate tailored CV
        Admin->>Gemini: job post text (treated as data)
        Gemini-->>Admin: { role, company }
    end
    Admin->>Discord: edit reply "Queued your CV for …"
    Admin->>Actions: workflow_dispatch(request_id, sealed payload)
    Actions->>Data: checkout resume.json
    Actions->>Discord: edit reply "Generating…"
    Actions->>Actions: open + validate payload, generate-pdf.js
    Actions->>Discord: edit reply "✅ ready" + resume.pdf
    Discord-->>You: the PDF, in the same message
```

### Why it's built this way

- **No server to run.** Discord calls a Vercel route only when you use a command. Discord needs an answer within 3 seconds, so the route replies first and does the slow work in `after()`.
- **Private data in a public repo.** resume-core and its Actions logs are public, so the request goes to the workflow sealed with AES-256-GCM. The Discord token, role, company and job post never appear in clear text. The PDF goes straight back to Discord and is never uploaded as a public artifact.
- **Only you can use it.** Each request must carry Discord's Ed25519 signature and come from a user in `DISCORD_ALLOWED_USER_IDS`. If no IDs are set, nobody can use the bot.
- **Nothing is invented.** Tailoring only picks and orders content you've already saved. Without a role, the CV is general-purpose: no headline and no closing declaration, unless you turn the declaration on.
- **Failures show up in Discord.** If a run fails, the reply changes to the error and a link to the run, so it doesn't stay on "thinking…".

Setup (Discord application, Vercel variables, one Actions secret, command
registration) is in
[`resume-admin/docs/discord-cv-bot.md`](https://github.com/ChamathDilshanC/resume-admin/blob/main/docs/discord-cv-bot.md).

## What this is

Push code to a tracked project repo, or submit a work-experience Issue Form
— a resume PDF updates itself, automatically, within minutes. No backend
server, no database, no self-hosted cron job. Every moving part is either a
GitHub Actions workflow or a stateless Next.js app.

This repository is the **parent project**: architecture/design docs, plus
the git submodules that do the actual work.

| Submodule | Role |
|---|---|
| [`resume-core`](https://github.com/ChamathDilshanC/resume-core) | Handlebars/CSS template, Puppeteer PDF renderer, and the GitHub Actions workflows that tie it all together |
| [`resume-admin`](https://github.com/ChamathDilshanC/resume-admin) | A private, single-login Next.js dashboard for editing every section of `resume.json` without touching git by hand |
| [`devresume-api`](https://github.com/ChamathDilshanC/devresume-api) | A Rust/Axum backend for **DevResume AI** — an in-development, multi-user successor (resume generation, ATS scoring, portfolio building, hybrid search); built independently of, and not yet wired into, the automated flow below |

The actual `resume.json` — contact details, reference phone numbers — lives
in a third repo, [`resume-data`](https://github.com/ChamathDilshanC/resume-data),
kept **private** and deliberately *not* wired in as a submodule here (this
repo is public; a private submodule would break `git clone --recurse-submodules`
for anyone without access to it). `resume-core`'s workflows and the
`resume-admin` dashboard both reach it directly over the GitHub API.

## How it flows

```mermaid
flowchart TD
    A["Tracked project repo<br/>push to main"] -->|repository_dispatch| E
    B["GitHub Issue Form<br/>new work experience"] -->|issues: opened| E
    C["resume-admin dashboard<br/>GitHub OAuth login"] -->|Octokit commit| DATA
    C -->|workflow_dispatch| F
    DC["Discord /cv<br/>CV bot"] -->|"sealed workflow_dispatch<br/>(via resume-admin)"| F

    subgraph CORE["resume-core — GitHub Actions"]
        E["Fetch repo details,<br/>languages, submodules"] --> AI["AI step:<br/>generate ATS bullet points"]
        AI --> M["Merge into resume.json"]
        M --> F["Puppeteer renders resume.pdf"]
    end

    M -->|push| DATA[("resume-data<br/>(private)")]
    F --> G["Upload resume.pdf to Google Drive"]
    G --> W["Send resume.pdf via WhatsApp"]
    W --> H(["Always-current resume.pdf"])
    F -.->|"one-off tailored PDF<br/>straight back to Discord"| DC

    style DATA fill:#fef2f2,stroke:#dc2626,color:#111827

    style CORE fill:#eff6ff,stroke:#1d4ed8,color:#111827
    style H fill:#dcfce7,stroke:#16a34a,color:#111827
    style DC fill:#eef0ff,stroke:#5865f2,color:#111827
```

## Screenshots

### Automation in action

The complete DevResume experience — from the automated pipeline to the final
resume delivery on mobile:

<p align="center">
  <img src="References/Screenshots/devresume-automation-pipeline.png" alt="DevResume Automation Pipeline mobile delivery preview" width="100%" />
</p>

<p align="center">
  <sub><b>DevResume Automation Pipeline</b> — an updated resume delivered automatically through email and WhatsApp.</sub>
</p>

<table>
<tr>
<td width="50%"><img src="References/Screenshots/github-actions-workflow.png" alt="Successful GitHub Actions resume regeneration workflow" /><br/><sub><b>Automated workflow</b> — generate, upload, email, and WhatsApp delivery jobs</sub></td>
<td width="50%"><img src="References/Screenshots/mobile-notification-preview.png" alt="Mobile notification showing an updated resume" /><br/><sub><b>Instant notification</b> — know as soon as the resume is regenerated</sub></td>
</tr>
<tr>
<td width="50%"><img src="References/Screenshots/resume-delivery-email.png" alt="Resume regeneration email with PDF attachments" /><br/><sub><b>Email delivery</b> — the latest PDF attached and ready to share</sub></td>
<td width="50%"><img src="References/Screenshots/resume-delivery-whatsapp.png" alt="Resume PDF delivered through WhatsApp" /><br/><sub><b>WhatsApp delivery</b> — receive the updated PDF on mobile</sub></td>
</tr>
</table>

### Resume admin dashboard

The `resume-admin` dashboard — full-width card editor, GitHub-import with AI-drafted bullets, click-through detail views:

<table>
<tr>
<td width="50%"><img src="https://github.com/ChamathDilshanC/resume-admin/blob/main/.github/screenshots/basics.png" alt="Basics tab" /><br/><sub><b>Basics</b></sub></td>
<td width="50%"><img src="https://github.com/ChamathDilshanC/resume-admin/blob/main/.github/screenshots/projects.png" alt="Projects tab" /><br/><sub><b>Projects</b></sub></td>
</tr>
<tr>
<td width="50%"><img src="https://github.com/ChamathDilshanC/resume-admin/blob/main/.github/screenshots/import-from-github.png" alt="Import from GitHub dialog" /><br/><sub><b>Add project → Import from GitHub</b></sub></td>
<td width="50%"><img src="https://github.com/ChamathDilshanC/resume-admin/blob/main/.github/screenshots/skills.png" alt="Skills tab" /><br/><sub><b>Skills</b></sub></td>
</tr>
<tr>
<td width="50%"><img src="https://github.com/ChamathDilshanC/resume-admin/blob/main/.github/screenshots/templates.png" alt="Templates tab" /><br/><sub><b>Templates</b> — live PDF previews, switch layout in one click</sub></td>
<td width="50%"><img src="https://github.com/ChamathDilshanC/resume-admin/blob/main/.github/screenshots/project-drive.png" alt="Project Drive gallery" /><br/><sub><b>Project Drive</b> — every project's Google Drive folder, live</sub></td>
</tr>
</table>

More in [`resume-admin`'s README](https://github.com/ChamathDilshanC/resume-admin#screenshots).

### Auto-save and GitHub import

Edits are committed automatically a couple of seconds after the last change, **Save** and **Regenerate PDF** are separate buttons, and importing a repository reads its README files to pre-fill the evidence form:

<p align="center">
  <img src="References/Screenshots/admin-basics-autosave.png" alt="Admin dashboard header with Auto-save, Save and Regenerate PDF" width="100%" />
</p>

<table>
<tr>
<td width="50%"><img src="References/Screenshots/import-autofill-progress.png" alt="Import from GitHub with a live auto-fill progress bar" /><br/><sub><b>Auto-fill from repo</b> — reads the repository and submodule READMEs with live progress</sub></td>
<td width="50%"><img src="References/Screenshots/import-generating-draft.png" alt="Generating the project draft" /><br/><sub><b>Generate draft</b> — drafts the description and highlights from the README evidence</sub></td>
</tr>
<tr>
<td width="50%"><img src="References/Screenshots/import-review-generated-project.png" alt="Review generated project with README sources" /><br/><sub><b>Review</b> — sources listed, highlights editable before adding</sub></td>
<td width="50%"><img src="References/Screenshots/project-detail-evidence.png" alt="Project detail with dates and pre-filled evidence" /><br/><sub><b>Project detail</b> — dates from the repository, evidence pre-filled for review</sub></td>
</tr>
</table>

## Documentation

- [`architecture.md`](architecture.md) — system architecture and data flow
- [`implementation.md`](implementation.md) — phase-by-phase build guide
- [`technologies-used.md`](technologies-used.md) — technology stack rationale
- [`docs/jobmail-tailored-cv.md`](docs/jobmail-tailored-cv.md) — end-to-end tailored CV bridge and security boundaries
- [`resume-admin/docs/discord-cv-bot.md`](https://github.com/ChamathDilshanC/resume-admin/blob/main/docs/discord-cv-bot.md) — Discord CV bot architecture, security and one-time setup
- [`References/`](References/) — design/CSS guidelines, git workflow rules,
  AI prompt specs, and the sample resume data used to bootstrap `resume-core`

## 🔌 JobMail integration

DevResume can be connected to [JobMail](https://github.com/ChamathDilshanC/Job_Email_Generator---Sender-Gmail-Outlook)
for job-application workflows. JobMail verifies a short-lived code generated
by this application, stores only the account relationship, and can retrieve
the latest resume PDF or request a one-off CV tailored to the current role and
company for an email attachment.

```mermaid
flowchart LR
    A[DevResume account] -->|short-lived code| B[JobMail Profile]
    B -->|server-to-server verification| C[(Integration link)]
    C --> D[Latest resume PDF]
    D --> E[Gmail application attachment]
    B -->|role + company + job context| F[DevResume Admin bridge]
    F -->|workflow_dispatch| G[Isolated resume-core render]
    G -->|one-day PDF artifact| F
    F --> H[Tailored PDF attachment]
    B -->|Disconnect| C
    C -.->|link deleted; resume data retained| A
```

The integration is one-to-one per account. Users can revoke it from the
JobMail profile screen at any time; revocation deletes the link only and keeps
resume content intact.

### Delivery and automation scorecard

| Capability | Automated | Output |
| --- | :---: | --- |
| Resume generation pipeline | ✅ | Versioned PDF |
| ATS-oriented content | ✅ | Structured resume data |
| JobMail attachment sync | ✅ | Latest PDF available to send |
| JobMail tailored CV | ✅ | Isolated, short-lived role/company PDF |
| Discord CV bot (`/cv`, Apps → Generate tailored CV) | ✅ | General-purpose or tailored PDF in the bot's reply |
| Manual disconnect | ✅ | Immediate link revocation |

<p align="center">
  <img src="https://raw.githubusercontent.com/ChamathDilshanC/Job_Email_Generator---Sender-Gmail-Outlook/main/docs/screenshots/profile.png" alt="JobMail profile and DevResume integration controls" width="900" />
</p>

## Getting the code

```bash
git clone --recurse-submodules https://github.com/ChamathDilshanC/DevResume-Automation-Pipeline.git
```

Already cloned without `--recurse-submodules`?

```bash
git submodule update --init --recursive
```

Pull in the latest auto-committed resume data/PDF:

```bash
git submodule update --remote resume-core
git add resume-core
git commit -m "chore: bump resume-core submodule reference"
```

## Project structure

```
DevResume Automation Pipeline/
├── architecture.md
├── implementation.md
├── technologies-used.md
├── References/
│   ├── design-guidelines.md
│   ├── git-rules.md
│   ├── prompts.md
│   ├── Screenshots/
│   └── sample-resume.json
├── resume-core/      ← git submodule (pipeline: template, PDF renderer, workflows)
├── resume-admin/     ← git submodule (dashboard: Next.js editor)
└── devresume-api/    ← git submodule (Rust/Axum backend for DevResume AI, independent product)
```

`resume.json` itself lives in a private third repo,
[`resume-data`](https://github.com/ChamathDilshanC/resume-data) — not cloned
here, not a submodule, reached only over the GitHub API by `resume-core`'s
workflows and the `resume-admin` dashboard.
