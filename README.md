# Google Antigravity · Hands-On Masterclass

*From Business Vision to Guided Delivery — Universal Hands-On Workbook*

A **public-safe, self-contained single-file interactive HTML masterclass** paired with canonical embedded `.agents/` Reference Templates. Designed for calm, distraction-free live workshops and executive sessions across business, product, architecture, and engineering leaders.

## 5 Fixed Workbook Tracks — Google Antigravity Web (`antigravity.google.com`)

Participants view the single workbook configured in **Host Studio**, organized into two clear delivery phases: **Phase 1: Host Pre-Run & Showcase (`Step 1 → Step N-1`)** — built ahead of class to showcase verified live artifacts — and **Phase 2: Live Audience Fill-in-the-Blank Finale (`Step N`)** — co-authored and executed live on stage with the room. Every step uses sequential **`Step 1` → `Step N`** numbering, cell-synced **`Prompt X.Y`** numbering (`Prompt 1.3`, `Prompt 2.2`, etc.), and **track-matched prerequisites**:

| Track | Execution & Data Architecture | Steps | Prompt Difficulty & Structure | Prerequisites Shown | Reference Templates |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Easy** | **Browser-First** (`antigravity.google.com`) · Self-contained HTML Prototype (`localStorage`) + Starter Rules & Skills | `Step 1 → Step 5` (4 Pre-Run + **Step 5 Live Finale**) | **Easy · Plain English** — concise, warm everyday-language prompts + 3-blank Live Finale | **Antigravity Web in Google Chrome** | Focused on `BRD.md` + inline examples |
| **Medium** | **Local PC Frontend + Node.js JSON Backend** (`server.mjs` + `data/*.json`) | `Step 1 → Step 7` (6 Pre-Run + **Step 7 Live Finale**) | **Medium · Structured Full-Stack** — clear numbered specs for Frontend, Node.js REST routes (`/api/records`), JSON persistence & QA + 4-blank Live Finale | **Antigravity Web + Node.js v20+** | `AGENTS.md`, `portal-qa/SKILL.md`, `security-critic.md` |
| **Hard** | **Remote GCP GCE VM (Stateless Compute) + Google Cloud Firestore (Managed Cloud DB)** via `gcloud` + IAM / ADC + Cloud Governance | `Step 1 → Step 7` (6 Pre-Run + **Step 7 Live Finale**) | **Hard · Production Cloud Engineering** — formal specs covering GCE VM + Cloud Firestore, IAM/ADC, `gcloud_mcp`, fail-closed `PreToolUse` hooks, bounded retries/503 & `/goal` gates + 5-blank Live Finale | **Antigravity Web + `gcloud` CLI & Active GCP Project + Remote GCE VM** (+ `.agents/` hooks at Step 4) | Roles, Cloud MCP, `hooks.json`, `safety_gate.sh`, SSH tunnel |
| **Pro** | **Frontier Platform Capabilities** (runnable on **Local PC or GCP VM via `gcloud`**): Skill helper scripts, Git worktrees + Best-of-N, Python workflows, Plugins, Sidecars & Cloud Build/CI Evals | `Step 1 → Step 8` (7 Pre-Run + **Step 8 Live Finale** + 5-principle **Pro Architecture & Frontier Reference**) | **Pro · Canonical 6-Block XML Anatomy** — every Pro prompt models `<role>`, `<context>`, `<objective>`, `<contract>`, `<constraints>`, `<verification>` + 5-block interactive Live Finale | **Antigravity Web + Node.js + Git (+ clean baseline) + Python 3 / `agy` CLI** (+ `gcloud` VM in Remote mode) | All canonical Pro templates |
| **All Levels** | **Unified Progression**: Browser → Local PC Backend → GCP VM + Cloud Firestore → Pro Automation | `Step 1 → Step 20` (19 Pre-Run + **Step 20 Live Finale** + **Pro Architecture & Frontier Reference**) | **Progressive Calibration**: Easy Plain English → Medium Full-Stack → Hard Cloud → Pro 6-Block XML + Pro Live Finale | **Just-in-time per stage** (`Step 1`: Web; `Step 5`: Node.js; `Step 9`: `gcloud` + GCE VM; `Step 15`: Git; `Step 16`: Python/`agy`) | Complete canonical Reference Templates |

## Workshop Experience & Key Capabilities

1. **Two-Phase Masterclass Rhythm (Host Pre-Run Showcase + Live Audience Fill-in-the-Blank Finale)**:
   - **Phase 1 (`Step 1 → Step N-1`, `Pre-Run · Host Showcase`)**: Hosts execute the single authoritative best-practice workflow ahead of class so every architectural milestone, diff, `#kpi-grid` PNG, security header check, and Cloud Firestore collection is ready to showcase live.
   - **Phase 2 (`Step N`, `Live Finale · Audience Prompt`)**: Embeds a difficulty-calibrated **Interactive Fill-in-the-Blank Prompt Builder** right above the live prompt box in cell `N.1`:
     - Displays crisp `[____ LABEL ____]` blanks cleanly on projectors and printed worksheets.
     - Updates `<pre>` in place as the host or participants type, includes 3 industry-tailored 1-click **Audience Inspiration** chips and a **Clear Blanks** reset, and copies the exact live-assembled prompt via **`Copy Prompt N.1`**.
     - Guides the room to steer `implementation_plan.md` with one live audience comment, click **Proceed**, and verify the live result with `/browser`, **Review**, and `/learn`.
2. **Difficulty-Calibrated Prompts & Canonical 6-Block Pro Prompt Anatomy**:
   - Prompts scale naturally from short plain-English instructions (**Easy**), to structured Full-Stack contracts (**Medium**), to formal Cloud Engineering specifications (**Hard**), culminating in the **Canonical 6-Block XML Prompt Architecture** (`<role>`, `<context>`, `<objective>`, `<contract>`, `<constraints>`, `<verification>`) taught in Pro Step 1 and modeled across every Pro step and Finale.
3. **Single Authoritative Best-Practice Path + Reference Templates**:
   - Every step guides builders along one clear, production-grade path where Antigravity authors tailored `.agents/` files live.
   - The **Reference Templates** modal in the top header filters to the active track and serves as a canonical specification viewer with selected-OS helper commands and GUI folder paths (`File Explorer` / `Finder` / `Files`).
4. **Track-Matched Antigravity Web Prerequisite Architecture**:
   - Hidden-by-default `.prereq-gate` cards show the exact prerequisites for each track:
     - **Easy**: **Antigravity Web (`https://antigravity.google.com`)** in Google Chrome.
     - **Medium**: **Antigravity Web + Node.js v20+** for the Local PC Frontend + Backend JSON API (`server.mjs` + `data/*.json`).
     - **Hard**: **Antigravity Web + `gcloud` CLI & Active GCP Project + Remote GCE VM** (stateless compute on GCE VM; persistent records in managed **Google Cloud Firestore** via GCP IAM / ADC).
     - **Pro**: Adds **Git** (for isolated `git worktree` Best-of-N swarms) and **Python 3 / `agy` CLI** (for Dynamic Workflows, Sidecars, and Cloud Build / GitHub CI Evals) — runnable locally or on your GCP VM via `gcloud`.
5. **Working Examples + "Where to Use" + Interactive `Talk Track` & Live Voice Teleprompter**:
   - Every advanced capability across **Medium**, **Hard**, and **Pro** includes a collapsible working example on a high-contrast code surface paired with a plain-English **Where to Use** callout and tailored **Talk Track** coaching script.
   - **Size-Aware Scrollable Talk Track Tooltip & Live Host Voice Listener**: Compact action Talk Tracks (`<= 520` chars) appear directly inside a scrollable hover/pin tooltip, while full-step walkthroughs preview Framing + Screen Cue in the tooltip and expand cleanly inline or inside the floating bottom-right **Live Teleprompter** (`Prompter`). Optional Web Speech API listening (`https://` or `http://localhost`, e.g., `python3 -m http.server 8080`) tracks paraphrased host speech to highlight and auto-scroll the **next readable sentence**, paired with click-to-resync and `←` / `→` keyboard stepping.
6. **Guided Focus Readability Mode (Active-Step, Active-Cell & Sentence Spotlight)**:
   - Enabled by default (`Focus: On` pill in the sticky progress strip, persisted in `localStorage`) so participants stay locked on their current step, active action cell, and primary instruction sentences while surrounding steps, completed cells, and secondary context soften calmly.
   - Hovering, clicking, or Tabbing (`:focus-within`) onto any dimmed step, action cell, or individual sentence (`.rd-sent`) smoothly brings it to **100% high-contrast clarity**; clicking any numbered pill (`1.1`, `2.2`) checks off that sub-action (`✓`) and automatically advances the spotlight to the next cell. Print/PDF output automatically renders at uniform 100% contrast.
7. **Full-Width Responsive Layout, 4-Beat Step Cards & Sticky Progress Strip**:
   - Single-row desktop header, responsive `1440×900` desktop and `390×844` mobile layouts, 4-tile At-a-Glance Blueprint, 4-Beat Step Cards with **`✓ Complete Step X & Continue`**, top sticky `1`..`N` progress strip with live `IntersectionObserver` scroll highlight, and a 100% Completion Celebration + track-tailored **4 Habits to Carry Into Tomorrow**.
8. **Authentic Presenter Red Laser Pointer + `A-`/`100%`/`A+` Content-Only Font Scaler**:
   - Full-viewport Retina `<canvas id="laser-canvas">` with white-hot core, vivid `#ff1717` ring, 520ms tapered comet tail, and click ripples (desktop default ON, persisted in `localStorage`).
   - `--content-scale` (`85%`–`145%`) scales workbook prose, prompts, examples, Finale builders, and commands while keeping header chrome crisp.
9. **Streamlined Host Studio (`Ctrl+Shift+H` / `Cmd+Shift+H` or `?admin=1`)**:
   - Select from the **5 Fixed Workbook Tracks** + searchable **Industry** (13 verticals + Custom) + searchable **Profile** (12 leadership/role designations) + **Audience Type** (5 session types) + optional session details, with a two-phase **`Step 1 → Step N`** Run-of-Show (**Phase 1: Host Pre-Run & Showcase** + **Phase 2: Live Audience Finale**), opaque `?w=` Participant Share URLs, Host Links (`?w=&m=`), Offline HTML export (clean blank Finale reset), and Print Runbooks.
10. **Selected-OS Content + WCAG High-Contrast Light & Dark Themes**:
   - Compact single-pill OS selector (**Windows** default · **macOS** · **Linux**) displays commands, paths, shortcuts, and Visual GUI steps tailored strictly to the chosen OS. Solid opaque color tokens maintain `>= 4.5:1` text contrast and `>= 7:1` code contrast in both Light and Dark themes.

## URL Query Parameters

| Parameter | Example Values | Effect |
| :--- | :--- | :--- |
| `w` | `<opaque_token>` | Non-readable Base64URL salted-XOR encoded Host Studio configuration (auto-synced live; overrides `localStorage`; supports `#w=...` fallback) |
| `m` | `<opaque_host_token>` | Non-readable Host Studio token included in Host Links (omitted from Participant Share Links) |
| `admin` | `0` (default), `1` | Participant View (`0`, default) vs. Full-Page Host Studio (`1`). Legacy `?host=1` and `?locked=1` remain supported |
| `os` | `windows` (default), `mac`, `linux` | Selects the sole OS shown across commands, readiness checks, shortcuts, paths, icons, and Visual GUI steps |
| `activeTab` | `easy`, `medium`, `hard`, `pro`, `all` | Selects the active fixed workbook track (legacy `map` maps cleanly to `all`) |
| `industry` | `dn`, `bfsi`, `ites`, `public_sector`, `conglo`, `telco`, `retail`, `cpg`, `manufacturing`, `hcls`, `media`, `energy`, `travel`, `custom` | Tailors business brief (`BRD.md`), KPIs, key filter, risk focus, and Live Finale Inspiration presets |
| `designation` | `mixed`, `ceo`, `cfo`, `cto`, `cio`, `ciso`, `cpo`, `coo`, `cdao`, `architect`, `swe`, `delivery` | Tailors Run-of-Show, executive talking hooks, and Talk Track Framing |
| `audienceType` | `exec-briefing`, `business-strategy`, `product-ops`, `arch-tech`, `cross-functional` | Adapts pacing and session narrative emphasis |
| `showHostTips` | `0` (default), `1` | Allows participants to toggle `Talk Track` notes in Participant View |
| `clientName` | `NovaBank` | Personalizes page headline, `BRD.md`, Live Finale `<context>`, and Run-of-Show |
| `hostName` | `Alex` | Displays host attribution in blueprint and footer |
| `env` | `local`, `ssh` | Switches Local Machine vs. Remote SSH workspace steps |
| `presenter` | `1` | Expands all `Talk Track` coaching walkthroughs (requires `admin=1`) |
| `theme` | `light`, `dark` | Sets default visual theme |

## Companion Files (`templates/`)

See `templates/README.md` for copy paths covering `BRD.md`, `AGENTS.md`, `portal-qa/SKILL.md` (+ `scripts/verify_portal.sh`), `hooks.json` (+ `safety_gate.sh`), `mcp_config.json`, custom specialist roles (`architect.md`, `security-critic.md`), Python Dynamic Workflows, Scheduled/UI Sidecars, a portable `plugin.json` capability bundle, and `ci/headless-eval.yml`. Every template is also embedded inside `index.html` under **Reference Templates** (filtered per track).
