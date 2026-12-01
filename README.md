# Google Antigravity · Hands-On Guide

A public-safe, self-contained single-file HTML guide (`index.html`) paired with `.agents/` reference templates (`templates/`). Built for effortless, minimum-word usability across three clean views — **Steps**, **Designer**, and **Cheat Book** — plus a streamlined **Host Studio** for live sessions.

## Three Views + Host Studio

1. **Steps (`#page-candidate`)** — Pick a class directly at the top (`Easy` · `Medium` · `Hard` · `Pro` · `All`), see the dismissible 3-step welcome loop, follow outcome-first numbered steps `1..N` (`1.1`, `1.2`) with visible 1-line Goals, hoverable slash-command tooltips, primary blue **Copy Prompt** buttons (`✓ Copied — Paste in AGY`), wait-time notes on autonomous steps, auto-folding completed steps with **Current: Step X** quick jump, and finish with the interactive **Live Finale** (`★`) plus a **"What You Just Unlocked"** bridge.
2. **Workshop Designer (`#page-custom`, `?view=designer` / `?view=custom`)** — Calm, minimum-effort 3-step **AI Workshop Curator** producing one ready-to-run **Final Sequence of Prompts**:
   - **Step 1 — Pick Client Context & Skills**: Quick-pick pills right up front — optional **Starter** preset (`45m Exec` · `2h Hands-On` · `6h Full-Day` · `Multi-Day`), **Client Stage** (`Exploring` · `Evaluating` · `Pilot` · `Scaling`), **Current AI Tool** (`GitHub Copilot`, `Cursor`, `Claude Code`, `Gemini Code Assist`, `Amazon Q`, `ChatGPT Enterprise`, or `Starting Fresh`), **Top Pain Points** with 1-click *Auto-match skills*, and compact **Level & Prompt Count** selectors. Optional extra details (**Client Name, Industry, Session Duration, Primary Tech Stack, Discovery Notes**) tuck cleanly inside one collapsible `+ Optional: Client name, industry, stack & notes` drawer with a filled-count badge. Directly below sits the full-width **32-Skill Pill Catalog** (covering 34 commands) with phase filter pills, search, **one stationary horizontal explanation bar** that updates smoothly on hover/focus/tap, and a compact lifecycle-ordered **Selected Skills** strip with smart auto-placement and 1-click remove.
   - **Step 2 — Curate with AI (Copy Prompt → Paste JSON)**: One unified 2-part AI handoff card:
     - **A. Copy Prompt**: Choose between **two prompt modes only** — **Deep Analysis Prompt** (default: thorough multi-step analysis weaving client stage, current AI tool bridge, pain points, stack, and selected skills into one optimal sequence) or **Quick** (fast, concise single-pass prompt ready for Gemini, Antigravity, or any LLM) — and click **Copy AI Curation Prompt** (raw prompt stays collapsed behind `Preview prompt` until opened). Both modes generate **one single Final Sequence Workshop JSON**.
     - **B. Paste AI Reply**: Paste the curated JSON reply into one clean textarea (resilient parser handles fenced ` ```json ` blocks, bare `{ ... }` objects, embedded code fences inside prompt strings, prose around JSON, and graceful fallback for older dual-JSON payloads) and click **Build Workshop** — or use quiet inline `Upload .json`, `Try Sample`, and `Reset`. Imported workshops persist automatically in `localStorage`.
   - **Step 3 — Run Workshop**: Renders one clean **Final Sequence of Prompts** — compact **"What We're Building"** summary (`Live Draft` vs `✦ AI-Curated`, `0/K done` progress counter), **Execution Prompts | Host Talk Track** tabs (`Inline talk track` and `Expand all` toggles), click-to-reveal prompt cards (full prompt hidden until clicked, clickable `1..K` completion checks, immediate **Copy Prompt**, expected outcome, and host coaching), and a single export strip (**Copy Runbook**, **Download JSON**, **Proposal / Print**, **Share Link** — plus Markdown `.md` export in Proposal view).
3. **Cheat Book (`#page-cheatbook`)** — Single-page gallery of **32 concise teaching cards** across **8 topics** (`Start`, `UI`, `Debug`, `Parallel`, `Prompts`, `Rules`, `Automate`, `Safety & Rescue`) led by the **Safety & Rescue Moves** handout (`/rewind`, `/fork`, `/btw`, `/context`, `/compact`, `/remote-control`).
   - **Multi-keyword search**: Type space- or comma-separated keywords (e.g., `dark select`, `390px /browser`, `race async`) to match all words, or `|` / `OR` (e.g., `undo | fork`) to match any word, with live `<mark>` highlighting and relevance ranking.
   - **Clickable command pills & bookmarks**: Click any `/command` pill to filter, bookmark favorites with `★`, download **4 pure-frontend starter `.html` files**, or expand the **All 34 Commands** quick table at the bottom.
   - **Deep links**: Share filtered views directly via `?view=cheatbook&q=dark+select`.
4. **Host Studio (`#page-host`, `Ctrl+Shift+H` / `Cmd+Shift+H` or `Host` button)** — Pick Class, Industry, Role, Audience, optional branding/passcode/feedback URL, and toggle Talk Track or Cheat Book visibility. Jump to **Steps** or **Workshop Designer**, copy opaque Attendee Links (`?w=`), Host Links (`?w=&m=`), download standalone Offline HTML, or print PDF Guides and Host Runbooks.

## Workshop JSON Schema (v2.0)

Step 2A's curation prompt (**Deep Analysis Prompt** or **Quick**) emits **one single fenced ` ```json ` block** representing the Final Sequence of Prompts. Step 2B's parser (`parseCuratedWorkshopJson`) accepts a fenced ` ```json ` block, a bare `{ ... }` JSON object, JSON surrounded by prose or containing embedded code fences inside prompt strings, `.json` file uploads, and graceful fallback for older dual-JSON payloads. **Download JSON** exports the same single-sequence schema below:

```json
{
  "schemaVersion": "2.0",
  "title": "NovaBank Platform Engineering · Curated Antigravity Workshop",
  "subtitle": "Hands-on workshop progression bridging from GitHub Copilot to verified delivery.",
  "whatWereBuilding": {
    "headline": "One-line concrete outcome attendees build and verify together",
    "summary": "2-3 sentence summary connecting current AI tool(s), stage, pain points, stack, and Antigravity workflow.",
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
      "prompt": "Complete, ready-to-paste Antigravity prompt tailored to the client stack, current AI tool transition, and pain points.",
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

## Classes (0 Repeated Commands per Class)

| Class | Environment | Steps + Finale | Unique Commands | Prompt Style |
| :--- | :--- | :--- | :---: | :--- |
| **Easy** | Antigravity Web (Chrome) · `prototype.html` + `localStorage` | `1 → 6` + `★` | **11** | Plain English + 3-field Live Finale |
| **Medium** | Local PC + Node.js JSON Backend (`server.mjs` + `data/*.json`) | `1 → 8` + `★` | **16** | Structured Full-Stack + 4-field Live Finale |
| **Hard** | Remote GCP GCE VM (`gcloud`) + Cloud Firestore (IAM/ADC) | `1 → 10` + `★` | **20** | Production Cloud & Multi-Agent + 5-field Live Finale |
| **Pro** | Production Factory (Local PC or GCP VM) | `1 → 15` + `★` | **26** | 6-Block XML (`<role>` → `<verification>`) + XML Live Finale |
| **All** | Complete Path (Pro + `/owl` & `/generative_ui` polish) | `1 → 16` + `★` | **28** | 6-Block XML covering all 28 dev commands once + XML Live Finale |

Pure session utilities (`/rewind`, `/undo`, `/fork`, `/branch`, `/btw`, `/context`, `/compact`, `/remote-control`) are highlighted at the top of the **Cheat Book** as **Safety & Rescue Moves** and listed in the **All 34 Commands** quick table.

## Built-In Ergonomics

- **Clean Header & Auto-Detected OS**: `Steps` | `Designer` | `Cheat Book`, `BRD.md`, auto-detected single-pill OS selector (`Windows` · `macOS` · `Linux` — preserves exact scroll position on OS or Light/Dark Theme toggle), 1-click `Host`, compact `Tools` menu (`A-` / `100%` / `A+` text size, `.agents/` Templates, Presenter Laser Pointer [off by default], Print PDF), and 1-click Light/Dark theme.
- **Crisp Default + Optional Guided Focus Mode (`Focus: Off`)**: Every step renders crisp and bright on first load; toggle `Focus` on anytime to spotlight only the active step and cell.
- **Host Coaching (`admin=1`)**: Full `Talk Track` notes, inline/hover scrollable tooltips, debounced URL state sync while typing in Host Studio, and floating live `Prompter` with optional voice sentence highlighting (`https://` or `http://localhost`).

## URL Parameters

| Parameter | Example | Effect |
| :--- | :--- | :--- |
| `w` | `<opaque_token>` | Opaque encoded Host Studio setup (overrides `localStorage`; supports `#w=`) |
| `m` | `<opaque_host_token>` | Opens directly in Host Studio (included in Host Links only) |
| `view` | `designer`, `custom`, `cheatbook` | Opens directly into the Workshop Designer (`designer` or legacy `custom`) or Cheat Book |
| `skills` | `agents-md,codesearch,plan,browser` | Optional comma-separated skill IDs for Workshop Designer |
| `prompts` | `4` | Optional target number of curated prompts in Workshop Designer |
| `q` | `dark+select` | Pre-fills the Cheat Book multi-keyword search bar |
| `admin` | `0` (default), `1` | Attendee View (`0`) vs. Host Studio & Talk Track (`1`) |
| `os` | `windows`, `mac`, `linux` | Selects the sole OS shown across commands and paths |
| `activeTab` | `easy`, `medium`, `hard`, `pro`, `all` | Selects the active class |
| `industry` | `dn`, `bfsi`, `retail`, `hcls`, ... | Tailors `BRD.md`, KPIs, filters, and Live Finale ideas |
| `designation` | `mixed`, `ceo`, `cto`, `swe`, ... | Tailors Run-of-Show and Host talking hooks |
| `audienceType` | `exec-briefing`, `cross-functional`, ... | Tailors pacing and Host framing |
| `clientName` / `hostName` | `NovaBank` / `Alex` | Personalizes header, `BRD.md`, and footer |
| `theme` | `light`, `dark` | Sets default visual theme |

## Templates (`templates/`)

See `templates/README.md` for copy paths (`BRD.md`, `AGENTS.md`, `portal-qa/SKILL.md`, `hooks.json`, `mcp_config.json`, specialist agents, Python workflows, scheduled sidecars, `plugin.json`, and CI evals). Every template is also embedded under **Tools → Templates (`.agents/`)**.
