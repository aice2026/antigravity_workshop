# Google Antigravity · Hands-On Masterclass

*Smart-Stacked Zero-Repeat Curriculum — Minimal Candidate Workbook & Full Host Studio*

A **public-safe, self-contained single-file interactive HTML masterclass** paired with canonical embedded `.agents/` Reference Templates. Designed for crisp, distraction-free live workshops where the **Host explains concepts verbally** (using built-in `Talk Track` and live `Prompter` coaching) while **Candidates follow minimal, numbered next-step directions and copyable prompts**.

## Smart-Stacked Zero-Repeat 4-Class Syllabus (+ Complete 16-Step Factory)

Every class covers distinct, result-oriented Antigravity development commands with **zero command repetition inside any class** (stacking 1–3 complementary commands per step), followed by a dedicated unnumbered **Live Audience Fill-in-the-Blank Finale** card (`★`). Pure conversation and remote utilities (`/rewind`, `/fork`, `/btw`, `/compact`, `/context`, `/remote-control`) live in the dedicated **Shared Utility Handout** at the top of the **Cheat Sheet** modal.

| Track | Execution & Data Architecture | Core Steps + Finale | Unique Commands (0 Repeats) | Prompt Difficulty & Structure |
| :--- | :--- | :--- | :---: | :--- |
| **Easy** | **Browser-First** (`antigravity.google.com`) · Self-contained `prototype.html` + `localStorage` | `1 → 6` + **Live Finale** | **11** | **Plain English** — short, readable everyday prompts + 3-blank Live Finale |
| **Medium** | **Local PC Frontend + Node.js JSON Backend** (`server.mjs` + `data/*.json`) | `1 → 8` + **Live Finale** | **16** | **Structured Full-Stack** — REST contracts, UI/security skills & browser proof + 4-blank Live Finale |
| **Hard** | **Remote GCP GCE VM (`gcloud`) + Google Cloud Firestore (IAM/ADC)** | `1 → 10` + **Live Finale** | **20** | **Production Cloud & Multi-Agent** — cross-repo discovery, swarms, `/boost` race diagnosis & private tunnel QA + 5-blank Live Finale |
| **Pro** | **Automated Production Engineering Factory** (Local PC or GCP VM via `gcloud`) | `1 → 15` + **Live Finale** | **26** | **Canonical 6-Block XML** (`<role>`, `<context>`, `<objective>`, `<contract>`, `<constraints>`, `<verification>`) on every prompt + 6-block Live Finale |
| **All Levels** | **Complete Zero-Repeat Factory** (Pro's 15 steps + dedicated `/owl` + `/generative_ui` polish step) | `1 → 16` + **Live Finale** | **All 28** | **Canonical 6-Block XML** covering every Antigravity development command once + 6-block Live Finale |

## Workshop Experience & Key Capabilities

1. **Minimal-Explanation Candidate View + Rich Host Coaching (`Talk Track` & Live `Prompter`)**:
   - **Candidate View (`admin=0`, default)**: Displays strictly **Step Number + Title + Stacked Command Pills**, 1-line imperative next-step directions (`1.1`, `1.2`), **Copy Prompt** box, essential selected-OS setup command where required, and a prominent **`Done · Next → Step X+1`** footer button.
   - **Host View (`Ctrl+Shift+H` / `Cmd+Shift+H` or `?admin=1`)**: Preserves full conceptual framing, collapsible working examples, interactive **Talk Track** panels, hover/pin scrollable tooltips, floating bottom-right **Live Teleprompter** (with optional Web Speech API sentence tracking on `https://` or `http://localhost`), and the two-phase Run-of-Show.
2. **Strict Next-Step-Only Numbering (Starting at `1`)**:
   - Keeps sequential execution numbering (`1..N` on step cards & sticky progress pills, `1.1`/`1.2` on action cells, `Done · Next → Step X+1` on footer actions) unmistakably clear while removing competing secondary numbers.
   - A compact collapsible **Environment Readiness Check** sits cleanly above Step 1 so Step 1 is always the syllabus's Step 1.
3. **Two-Phase Masterclass Rhythm + Zero-Repeat Live Audience Finale**:
   - **Phase 1 (`1 → N`)**: Hosts execute the single authoritative best-practice workflow ahead of class to showcase verified live diffs, screenshots, tests, and cloud deployments.
   - **Phase 2 (`Live Finale`, `★`)**: Embeds a difficulty-matched **Interactive Fill-in-the-Blank Prompt Builder** (`[____ LABEL ____]` blanks, live `<pre>` assembly, 3 industry-tailored **Audience Inspiration** chips, **Clear Blanks**, and **Copy Prompt**) with zero repeated slash commands.
4. **Shared Utility Cheat Sheet Handout (`Cheat Sheet` Modal)**:
   - Separates pure conversation and remote-steering utilities (`/rewind` / `/undo`, `/fork` / `/branch`, `/btw`, `/compact`, `/context`, `/remote-control`) into a highlighted handout banner above the searchable 34-command reference table.
5. **Guided Focus Readability Mode (Active-Step, Active-Cell & Sentence Spotlight)**:
   - Enabled by default (`Focus: On` toggle in the sticky progress strip, persisted in `localStorage`) so participants focus cleanly on their current step and active cell while surrounding items soften calmly until hovered or focused.
   - Clicking any action pill (`1.1`, `1.2`) checks off that sub-action (`✓`) and advances the spotlight automatically. Print/PDF output renders at uniform 100% contrast.
6. **Selected-OS Content, Presenter Red Laser Pointer, `A-`/`100%`/`A+` Scaler & WCAG Light/Dark Themes**:
   - Single-pill OS selector (**Windows** default · **macOS** · **Linux**) tailors every command, path, and shortcut strictly to the chosen OS.
   - Includes a Retina `<canvas>` presenter laser pointer, content-only font scaler (`85%`–`145%`), opaque `?w=` Participant Share URLs, Host Links (`?w=&m=`), Offline HTML export (resetting Live Finale blanks cleanly), and Print Runbooks.

## URL Query Parameters

| Parameter | Example Values | Effect |
| :--- | :--- | :--- |
| `w` | `<opaque_token>` | Non-readable Base64URL salted-XOR encoded Host Studio configuration (auto-synced live; overrides `localStorage`; supports `#w=...` fallback) |
| `m` | `<opaque_host_token>` | Non-readable Host Studio token included in Host Links (omitted from Participant Share Links) |
| `admin` | `0` (default), `1` | Minimal Candidate View (`0`, default) vs. Full-Page Host Studio & Talk Tracks (`1`). Legacy `?host=1` and `?locked=1` remain supported |
| `os` | `windows` (default), `mac`, `linux` | Selects the sole OS shown across commands, readiness checks, shortcuts, and paths |
| `activeTab` | `easy`, `medium`, `hard`, `pro`, `all` | Selects the active fixed workbook track (`6 / 8 / 10 / 15 / 16` steps; legacy `map` maps cleanly to `all`) |
| `industry` | `dn`, `bfsi`, `ites`, `public_sector`, `conglo`, `telco`, `retail`, `cpg`, `manufacturing`, `hcls`, `media`, `energy`, `travel`, `custom` | Tailors business brief (`BRD.md`), KPIs, key filter, audit focus, and Live Finale Inspiration presets |
| `designation` | `mixed`, `ceo`, `cfo`, `cto`, `cio`, `ciso`, `cpo`, `coo`, `cdao`, `architect`, `swe`, `delivery` | Tailors Run-of-Show, executive talking hooks, and Host Talk Track Framing |
| `audienceType` | `exec-briefing`, `business-strategy`, `product-ops`, `arch-tech`, `cross-functional` | Adapts pacing and session narrative emphasis |
| `showHostTips` | `0` (default), `1` | Allows candidates to toggle `Talk Track` notes in Candidate View |
| `clientName` | `NovaBank` | Personalizes page headline, `BRD.md`, Live Finale `<context>`, and Run-of-Show |
| `hostName` | `Alex` | Displays host attribution in blueprint and footer |
| `env` | `local`, `ssh` | Switches Local PC vs. Remote GCE VM readiness profile |
| `presenter` | `1` | Expands all `Talk Track` coaching walkthroughs (requires `admin=1`) |
| `theme` | `light`, `dark` | Sets default visual theme |

## Companion Files (`templates/`)

See `templates/README.md` for copy paths covering `BRD.md`, `AGENTS.md`, `portal-qa/SKILL.md` (+ `scripts/verify_portal.sh`), `hooks.json` (+ `safety_gate.sh`), `mcp_config.json`, custom specialist roles (`architect.md`, `security-critic.md`), Python Dynamic Workflows, Scheduled/UI Sidecars, a portable `plugin.json` capability bundle, and `ci/headless-eval.yml`. Every template is also embedded inside `index.html` under **Reference Templates** (filtered per track).
