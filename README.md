# Google Antigravity · Hands-On Guide

A public-safe, self-contained single-file HTML guide (`index.html`) paired with `.agents/` reference templates (`templates/`). Built for effortless, minimum-word usability across **three clean views** — **Workshop**, **Cheat Book**, and **Host & Designer**.

## Three Clean Views

1. **Workshop (`#page-candidate`, `?view=workshop` / `?view=steps`)** — Run either a **Custom Curated Workshop** (launched straight from Host & Designer via **`Go to Workshop →`**) or any built-in track (`Easy` · `Medium` · `Hard` · `Pro` · `All`). Includes:
   - Outcome-first numbered steps `1..N` (`1.1`, `1.2`) with visible 1-line Goals, hoverable slash-command tooltips, primary blue **Copy Prompt** buttons (`✓ Copied — Paste in AGY`), auto-folding completed steps with unified progress & **Current: Step X** quick jump, and interactive **Live Finale** (`★`) + **"What You Just Unlocked"** completion recap.
   - One-click **`Share / QR`** (projector-ready scannable QR code with per-day link expiry directly from the main screen and navbar), **`Export PDF`** (exporting a PDF in the **exact same visual format as the webpage**, including the Google accent bar, brand header, hero card, rounded step cards, badges, and educational disclaimer — with HTML downloads disabled), and **`← Edit in Host`** (automatically hidden in locked Attendee links).
2. **Cheat Book (`#page-cheatbook`, `?view=cheatbook`)** — Single-page gallery of **32 concise teaching cards** across **8 topics** (`Start`, `UI`, `Debug`, `Parallel`, `Prompts`, `Rules`, `Automate`, `Safety & Rescue`) led by the **Safety & Rescue Moves** handout (`/rewind`, `/fork`, `/btw`, `/context`, `/compact`, `/remote-control`).
   - **Multi-keyword search**: Type space- or comma-separated keywords (e.g., `dark select`, `390px /browser`, `race async`) to match all words, or `|` / `OR` (e.g., `undo | fork`) to match any word, with live `<mark>` highlighting and relevance ranking.
   - **Clickable command pills, QR sharing & bookmarks**: Click any `/command` pill to filter, click **`Share / QR`** to project a same-day scannable QR code for the active search view, bookmark favorites with `★`, copy **4 pure-frontend starter code snippets** (`Copy Starter Code`), or expand the **All 34 Commands** quick table at the bottom.
   - **Deep links**: Share filtered views directly via `?view=cheatbook&q=dark+select`.
3. **Host & Designer (`#page-custom`, `Host` nav tab, `Ctrl+Shift+H` / `Cmd+Shift+H`, or `?view=host` / `?view=designer` / `?view=custom`)** — Unified Host Studio & 3-step **AI Workshop Curator** with zero duplicated controls:
   - **Navbar Pill Explanation Takeover**: Hovering or keyboard-focusing any skill pill or context/constraint pill cleanly overlays a single-line explanation + compatibility hint right inside the sticky top navbar (`#navbar-pill-inspector`) with zero vertical layout shift — saving vertical space while keeping explanations in one predictable place. On touch devices, tapping a pill opens the overlay with an explicit `×` dismiss button.
   - **Step 1 — Pick Context, Platform & 42 Skills**: Quick-pick pills upfront for optional **Starter** preset (`45m Exec` · `2h Hands-On` · `6h Full-Day` · `Multi-Day`), **Client Stage**, **Current AI Tool**, **Target Platform** (`Web App`, `Backend / API`, `Android`, `iOS`, `Flutter`, `Data / Analytics`, `Cloud / IaC`, `CLI / Systems`), **Top Pain Points**, and **Format** (`Level`: `Easy` · `Medium` · `Hard` · `Pro` · `All`, plus `Prompts`: defaults to **`Auto · Min`** — minimum sense-making prompt count until the user explicitly chooses `2 · 3 · 4 · 5 · 6 · 8`).
   - **Collapsible Environment Constraints & Host Settings Drawer**: One optional drawer (`+ Optional: Environment Constraints, Client & Host Settings`) holds **5 Architect Constraint rows** (**Cloud Preference** [strictly isolating GCP, AWS, Azure, Multi-Cloud, On-Prem/VPC, or Local-Only], **Security & Network**, **OS & Workspace**, **Repo & Codebase** [co-selectable `BYOR` + `Monorepo`/`Polyrepo`], and **CI/CD & Git Host**) plus all **Host Studio controls** (Client Name, Industry, Duration, Role/Designation, Audience Type, Host Name, Host Passcode, Feedback URL, Tech Stack, Discovery Notes, Talk Track & Cheat Book toggles, Reset Defaults, and Exit Host Mode).
   - **42 Platform-Aware Skills Catalog**: Full-width pill catalog with phase filter chips + **`Selected (N)`** filter chip, search, and inline **`Auto-match`** (matching active platforms, pain points, and constraints while filtering out compatibility cautions) + **`Clear`** buttons directly in the catalog header. Skills are automatically ordered along the engineering lifecycle (`Discover → Plan → Guardrails → Build → Verify → Automate → Rescue`) behind the scenes.
   - **Step 2 — Curate with AI (Copy Prompt → Paste JSON)**: Choose between **Deep Analysis Prompt** (default) or **Quick** and copy a single constraint-aware curation prompt ready for Gemini, Antigravity, or any LLM; paste or upload the single-sequence JSON reply (resilient parser handles fenced ` ```json ` blocks, bare `{ ... }` objects, embedded code fences inside prompt strings, prose around JSON, and graceful fallback for older dual-JSON payloads) to load the curated workshop.
   - **Step 3 — Run, Launch & Share**: Review **"What We're Building"** (`Live Draft` vs `✦ AI-Curated`, unified progress with Workshop view), toggle **Execution Prompts | Host Talk Track**, click **`Go to Workshop →`** to deliver directly in `#page-candidate`, click **`Export PDF`** (exports the Workshop in the **exact same format as the webpage**, with an optional **`Include Talk Track`** toggle — HTML download is intentionally disabled), or open **`Share & Export ▾`** for **Show Share QR Code**, **Copy Attendee Link** (with per-day expiry), **Copy Host Link**, **Export Host Runbook PDF**, **Preview Full Proposal**, **Download JSON**, **Copy Markdown Runbook**, and **Download `.md`**.

## Access Control, Per-Day Expiring Links & Projector QR Sharing

- **Direct Landing Login Gate (`AGY` / `AGY`)**: Opening `index.html` directly (without an active shared session link) renders a zero-flash sign-in screen before showing any workshop content. Hosts sign in with Username **`AGY`** and Password **`AGY`** (persisted per browser tab in `sessionStorage`, with 1-click **Tools → Lock / Sign Out**).
- **Same-Day / Expiring Attendee Links (Zero Login Friction)**: When you generate an Attendee Link or QR code, an expiry date (`exp`, defaulting to **Today only** in local calendar time) is encoded inside the compact opaque `?w=` payload. Attendees scanning the QR code or opening the link while valid bypass the login screen automatically into the locked Workshop view (with a green session-validity chip). Once the calendar day passes (or before the scheduled day if **`Active on selected date only`** is checked), the link displays an expired/scheduled notice and requires host sign-in.
  - *Note*: Because this is a 100% static single-file client-side app with no backend server, the landing login gate and per-day link expiry are client-side access controls intended for workshop convenience rather than cryptographic DRM.
- **Main-Screen Share & Projector QR Studio (`#modal-qr`)**: Launch **`Share / QR`** directly from the Workshop hero, Cheat Book, or Host Step 3. Powered by a built-in zero-dependency ISO/IEC 18004 QR generator (zero external QR APIs, works offline), it offers:
  - Target tabs for **This Workshop (Attendee)**, **Cheat Book**, **Feedback Form** (when configured), and **Custom Link** (shortlinks or external repo URLs).
  - Expiry quick chips (**Today only**, **+1 Day**, **+3 Days**, **+7 Days**), `<input type="date">` custom expiry picker, and optional **Active on selected date only** lock.
  - **Projector Mode** (full-viewport room scan view with forced solid white quiet zone even in Dark Mode), scan-readiness density readout, **Copy Link**, **Download PNG** (`1024×1024`), and **Download SVG**.
  - Automatic `file://` / `localhost` detection with a persistent **Hosted Base URL** override so hosts running locally can still project a room-scannable QR code immediately.
  - Compact, privacy-safe attendee URLs: plaintext `hostPasscode` (hashed instead) and internal `customGoal` notes are automatically stripped from attendee URLs and QR codes.

## Workshop JSON Schema (v2.0)

Step 2A's curation prompt (**Deep Analysis Prompt** or **Quick**) emits **one single fenced ` ```json ` block** representing the Final Sequence of Prompts. Step 2B's parser (`parseCuratedWorkshopJson`) accepts a fenced ` ```json ` block, a bare `{ ... }` JSON object, JSON surrounded by prose or containing embedded code fences inside prompt strings, `.json` file uploads, and graceful fallback for older dual-JSON payloads. **Download JSON** exports the same single-sequence schema below:

```json
{
  "schemaVersion": "2.0",
  "title": "NovaBank Platform Engineering · Curated Antigravity Workshop",
  "subtitle": "Hands-on workshop progression bridging from GitHub Copilot to verified delivery.",
  "whatWereBuilding": {
    "headline": "One-line concrete outcome attendees build and verify together",
    "summary": "2-3 sentence summary connecting current AI tool(s), stage, platform, cloud/security constraints, pain points, stack, and Antigravity workflow.",
    "clientName": "NovaBank Platform Engineering",
    "industry": "Banking & Financial Services",
    "clientStage": "Active Evaluation / Trial",
    "currentAiTools": ["GitHub Copilot"],
    "audienceLevel": "Medium",
    "durationLabel": "2 Hours · Hands-On Workshop",
    "techStack": ["TypeScript / Node.js / React"],
    "painPointsAddressed": ["Legacy Refactoring & Tech Debt", "Testing Gaps & Flaky QA"],
    "selectedSkills": ["AGENTS.md", "/codesearch", "/plan", "/browser"]
  },
  "openingTalkTrack": {
    "durationMins": 8,
    "hook": "Opening host hook connecting the team's current AI tool habits and immediate pain points to today's hands-on workshop.",
    "framing": "How the session moves smoothly from discovery and guardrails to verified proof with full human-in-the-loop control.",
    "expectations": ["Session expectation 1", "Session expectation 2", "Session expectation 3"]
  },
  "prompts": [
    {
      "id": 1,
      "title": "Action-oriented prompt milestone title",
      "phase": "Phase 1 · Discover",
      "minutes": 15,
      "skills": ["AGENTS.md", "/codesearch"],
      "goal": "Clear 1-line measurable goal for this step.",
      "whatToDo": ["Short concrete attendee action 1 (1 line).", "Short concrete attendee action 2 (1 line)."],
      "prompt": "Complete, ready-to-paste Antigravity prompt tailored to the client stack, constraints, current AI tool transition, and pain points.",
      "expectedOutcome": "Concrete observable proof visible to the whole room.",
      "talkTrack": "Natural spoken words the host says while introducing and narrating this step.",
      "hostCue": "Practical pacing, screen-share, or room facilitation cue.",
      "recoveryTip": "Fast rescue tip (e.g., /rewind) if attendees hit an unexpected result."
    }
  ],
  "closingTalkTrack": {
    "durationMins": 10,
    "recap": "Crisp wrap-up summarizing the end-to-end proof built live in the room.",
    "nextSteps": ["Stage-appropriate milestone 1", "Stage-appropriate milestone 2", "Stage-appropriate milestone 3"],
    "callToAction": "Immediate concrete next step for the team this week."
  }
}
```

## Standard Built-In Tracks (0 Repeated Commands per Track)

| Track | Environment | Steps + Finale | Unique Commands | Prompt Style |
| :--- | :--- | :--- | :---: | :--- |
| **Easy** | Antigravity Web (Chrome) · `prototype.html` + `localStorage` | `1 → 6` + `★` | **11** | Plain English + 3-field Live Finale |
| **Medium** | Local PC + Node.js JSON Backend (`server.mjs` + `data/*.json`) | `1 → 8` + `★` | **16** | Structured Full-Stack + 4-field Live Finale |
| **Hard** | Remote Cloud VM + Managed NoSQL Database (IAM/ADC) | `1 → 10` + `★` | **20** | Production Cloud & Multi-Agent + 5-field Live Finale |
| **Pro** | Production Factory (Local PC or Remote VM) | `1 → 15` + `★` | **26** | 6-Block XML (`<role>` → `<verification>`) + XML Live Finale |
| **All** | Complete Path (Pro + `/owl` & `/generative_ui` polish) | `1 → 16` + `★` | **28** | 6-Block XML covering all 28 dev commands once + XML Live Finale |

Pure session utilities (`/rewind`, `/undo`, `/fork`, `/branch`, `/btw`, `/context`, `/compact`, `/remote-control`) are highlighted at the top of the **Cheat Book** as **Safety & Rescue Moves** and listed in the **All 34 Commands** quick table.

## Built-In Ergonomics & PDF Export

- **Icon-Equipped 3-Tab Header & Auto-Detected OS**: Crisp zero-dependency inline SVG icons across every navbar item — `Workshop` | `Cheat Book` | `Host`, `BRD.md`, auto-detected single-pill OS selector (`Windows` · `macOS` · `Linux` — preserves exact scroll position on OS or Light/Dark Theme toggle), `Talk Track`, `Prompter`, quick **Share / QR**, quick **Export PDF**, compact `Tools` menu (`A-` / `100%` / `A+` text size, `.agents/` Templates, Presenter Laser Pointer [off by default], **Export Workshop PDF**, **Export Host Runbook PDF**, **Lock / Sign Out**), and 1-click Light/Dark theme.
- **Exact Webpage-Format PDF Export (No HTML Download)**: Uses native browser print-to-PDF with `print-color-adjust: exact`, preserving the live webpage's accent bar, brand header, hero card, rounded step cards, colored badges, GOAL & Expected Result boxes, active Light/Dark theme, auto-expanded steps and full prompt blocks, clean pre-filled filenames (`<Client>-Antigravity-Workshop-Guide` vs `<Client>-Antigravity-Host-Runbook`), and strict hiding of internal host talk tracks and speaker bubbles on Client Workshop PDFs. Downloading the guide as HTML is disabled.
- **Crisp Default + Optional Guided Focus Mode (`Focus: Off`)**: Every step renders crisp and bright on first load; toggle `Focus` on anytime to spotlight only the active step and cell.
- **Host Coaching & Passcode Protection**: Full `Talk Track` notes, inline/hover scrollable tooltips, floating live `Prompter` with optional voice sentence highlighting (`https://` or `http://localhost`), and strict attendee-locked share links (`?locked=1` / Attendee Links hide Host controls completely while respecting any configured `Host Passcode`).

## URL Parameters

| Parameter | Example | Effect |
| :--- | :--- | :--- |
| `w` | `<opaque_token>` | Opaque encoded Host & Designer setup (overrides `localStorage`; supports `#w=`) |
| `m` | `<opaque_host_token>` | Unlocks Host Mode directly (included in Host Links only) |
| `view` | `host`, `designer`, `custom`, `workshop`, `steps`, `cheatbook` | Routes directly to Host & Designer (`host` / `designer` / `custom`), Workshop (`workshop` / `steps`), or Cheat Book |
| `locked` | `1` | Enables strict Attendee Locked Mode (hides `Host` tab, `← Edit in Host`, and footer unlock link) |
| `skills` | `agents-md,codesearch,plan,browser` | Optional comma-separated skill IDs for Host & Designer |
| `prompts` | `4` | Optional target number of curated prompts in Host & Designer |
| `q` | `dark+select` | Pre-fills the Cheat Book multi-keyword search bar |
| `admin` / `host` | `0` (default), `1` | Requests Host Mode (`1`); strictly prompts for `Host Passcode` whenever a passcode is configured without `&m=`, and never overrides Attendee Locked Mode |
| `os` | `windows`, `mac`, `linux` | Selects the sole OS shown across commands and paths |
| `activeTab` | `easy`, `medium`, `hard`, `pro`, `all` | Selects the active standard track |
| `industry` | `dn`, `bfsi`, `retail`, `hcls`, ... | Tailors `BRD.md`, KPIs, filters, and Live Finale ideas |
| `designation` | `mixed`, `ceo`, `cto`, `swe`, ... | Tailors Host framing and talking hooks |
| `audienceType` | `exec-briefing`, `cross-functional`, ... | Tailors pacing and Host framing |
| `clientName` / `hostName` | `NovaBank` / `Alex` | Personalizes header, cover block, `BRD.md`, and footer |
| `theme` | `light`, `dark` | Sets default visual theme |

## Templates (`templates/`)

See `templates/README.md` for copy paths (`BRD.md`, `AGENTS.md`, `portal-qa/SKILL.md`, `hooks.json`, `mcp_config.json`, specialist agents, Python workflows, scheduled sidecars, `plugin.json`, and CI evals). Every template is also embedded under **Tools → Templates (`.agents/`)**.

## Sibling Studio: Live Interview Studio (`live-interview.html`)

A standalone, zero-dependency, 100% public-safe sibling single-file HTML studio (`live-interview.html`) using the same clean card aesthetic, crisp inline SVG navbar icons, client-side landing gate, built-in ISO/IEC 18004 QR generator, and webpage-format PDF engine — purpose-built for structured technical, behavioral, and leadership interviews across **three views**:

1. **Live Interview Cockpit (`#page-live`, default view)** — Real-time interviewer cockpit with 7 built-in starter blueprints (including **`60m Python · Django · DB`** with `Python`, `Django`, and `Database` categories):
   - **Multi-Category Filter Pills & Sticky Deck Navigation**: Filter by `All Categories` or any topic pill (`Python`, `Django`, `Database`, etc.) with per-category & global **`← Prev` / `Next →`** buttons, jump chips, **`Deck (1 Q)` | `All List`** toggle, `Unasked Only` filter, and safe shortcuts (`Alt+←/→/↑/↓/M`).
   - **Speak-Then-Pause Color-Coded Delivery & Custom Question Colors**: Every question renders as alternating color-coded spoken chunks separated by interactive silent `⏸ Pause ~Xs` breath dividers, with **◎ Spotlight Mode** (one colored beat illuminated at a time) plus 6 per-question highlight color swatches (`None / Blue / Emerald / Amber / Violet / Rose`).
   - **Mark Asked, Live Evidence & Live SVG Pie Progress Chart**: 1-click **`Mark Asked (at MM:SS)`**, **`Mark Asked & Next →`**, inline Live Notes with 4 one-tap timestamped signal tags, per-competency rubric scoring, and a live zero-dependency **SVG Pie / Donut Chart** (`Overall` | `By Category`).
   - **Floating Corner Timer (`#corner-timer-dock`) & Screen Share Safe Mode (`Alt+S`)**: Collapsible corner timer with SVG pacing ring, total elapsed/remaining time, active-question elapsed counter, and bottom-right ↔ bottom-left swap; 1-click **Screen Share Safe Mode** masks private beats, rubrics, notes, pie stats, custom colors, scores, and decision controls.
2. **Candidate Overview (`#page-overview`)** — Strictly local-only candidate dossier (`Alias`, `Role`, `Level`, `Stage`, synced `Candidate Resume` snapshot + highlights, interactive `Claims / Projects to Probe` checklist), live **SVG Pie Charts**, Time Allocation bar, Competency Coverage table, Live Signal Dashboard with clickable timestamped Verbatim Quotes, and **`Clear Candidate Data (New Candidate)`** (wipes candidate PII/notes/asked/colors/scores while preserving Role JD, Panelist Notes, and reusable Plan).
3. **Interview Planner (`#page-planner`, `Ctrl+Shift+H`)** — 3-step blueprint builder with upfront local-only **Job Description (JD)**, **Candidate Resume** (`.txt/.md` upload & drag-drop + 1-click local `Redact PII` + `Clear Resume`), and **Panelist Curation Notes**, **`60m` (Default) · `90m` · `120m`** total time selector (plus custom minutes), **LLM-decided question count**, 7 starter presets, 42-Competency Catalog with Zero-Shift Navbar Pill Inspector, Step 2 AI Curation (`v2.1` prompt & resilient parser loading up to 40 curated questions directly into `#page-live`), and Step 3 Blueprint Review + QR Share.
4. **Access Gate, Strict Zero-PII Plan Sharing & 3 Webpage-Format PDF Profiles**:
   - **Landing Gate**: Direct visits sign in with Username **`HOST`** and Password **`INTERVIEW`** (persisted per tab in `sessionStorage`, with `Tools → Lock / Sign Out`). Valid same-day shared `?w=` plan links bypass login directly into the locked `Live Interview` panel.
   - **Strict Zero-PII Share Invariant**: All candidate fields, resume highlights, notes, signals, scores, decision text, private context, and plaintext passcodes live strictly in local storage (`iv_planner_v1_*`) and are structurally blocked from ever entering shared URLs or QR codes.
   - **3 Webpage-Format PDF Profiles (No HTML Download)**: Export **Candidate Scorecard PDF** (Overview + live signal summary + per-question evidence appendix), **Interviewer Guide PDF** (questions with auto-expanded probes & rubrics, zero candidate PII/notes), or **Candidate Prompt Sheet PDF** (clean prompts + blank note space only — zero probes, hints, rubrics, scores, or notes).

## Unofficial Educational Disclaimer

This interactive workshop guide is an **independent, unofficial educational resource** created solely for hands-on training and demonstration. It is **not** an official Google, Alphabet, or Google Cloud product, documentation, endorsement, roadmap commitment, or SLA. All materials are provided **"AS IS"** without warranty of any kind. Always use **synthetic demo data only** (never enter real PII, secrets, API keys, or confidential source code), review all AI-generated code and configurations before production use, and monitor any optional cloud/API resources to avoid unexpected charges. Full terms are accessible anytime via **Terms & Disclaimer** in the footer or `#legal`.
