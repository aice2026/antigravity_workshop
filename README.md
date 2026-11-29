# Google Antigravity · Hands-On Guide

A public-safe, self-contained single-file HTML guide (`index.html`) paired with `.agents/` reference templates (`templates/`). Built for effortless, minimum-word usability across two clean views — **Steps** and **Cheat Book** — plus a streamlined **Host Studio** for live sessions.

## Two Views + Host Studio

1. **Steps (`#page-candidate`)** — Pick a class directly at the top (`Easy` · `Medium` · `Hard` · `Pro` · `All`), see the dismissible 3-step welcome loop, follow outcome-first numbered steps `1..N` (`1.1`, `1.2`) with visible 1-line Goals, hoverable slash-command tooltips, primary blue **Copy Prompt** buttons (`✓ Copied — Paste in AGY`), wait-time notes on autonomous steps, auto-folding completed steps with **Current: Step X** quick jump, and finish with the interactive **Live Finale** (`★`) plus a **"What You Just Unlocked"** bridge.
2. **Cheat Book (`#page-cheatbook`)** — Single-page gallery of **32 concise teaching cards** across **8 topics** (`Start`, `UI`, `Debug`, `Parallel`, `Prompts`, `Rules`, `Automate`, `Safety & Rescue`) led by the **Safety & Rescue Moves** handout (`/rewind`, `/fork`, `/btw`, `/context`, `/compact`, `/remote-control`).
   - **Multi-keyword search**: Type space- or comma-separated keywords (e.g., `dark select`, `390px /browser`, `race async`) to match all words, or `|` / `OR` (e.g., `undo | fork`) to match any word, with live `<mark>` highlighting and relevance ranking.
   - **Clickable command pills & bookmarks**: Click any `/command` pill to filter, bookmark favorites with `★`, download **4 pure-frontend starter `.html` files**, or expand the **All 34 Commands** quick table at the bottom.
   - **Deep links**: Share filtered views directly via `?view=cheatbook&q=dark+select`.
3. **Host Studio (`#page-host`, `Ctrl+Shift+H` / `Cmd+Shift+H` or `Host` button)** — Pick Class, Industry, Role, Audience, optional branding/passcode/feedback URL, and toggle Talk Track or Cheat Book visibility. Copy opaque Attendee Links (`?w=`), Host Links (`?w=&m=`), download standalone Offline HTML, or print PDF Guides and Host Runbooks.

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

- **Clean Header & Auto-Detected OS**: `Steps` | `Cheat Book`, `BRD.md`, auto-detected single-pill OS selector (`Windows` · `macOS` · `Linux` — preserves exact scroll position on OS or Light/Dark Theme toggle), 1-click `Host`, compact `Tools` menu (`A-` / `100%` / `A+` text size, `.agents/` Templates, Presenter Laser Pointer [off by default], Print PDF), and 1-click Light/Dark theme.
- **Crisp Default + Optional Guided Focus Mode (`Focus: Off`)**: Every step renders crisp and bright on first load; toggle `Focus` on anytime to spotlight only the active step and cell.
- **Host Coaching (`admin=1`)**: Full `Talk Track` notes, inline/hover scrollable tooltips, debounced URL state sync while typing in Host Studio, and floating live `Prompter` with optional voice sentence highlighting (`https://` or `http://localhost`).

## URL Parameters

| Parameter | Example | Effect |
| :--- | :--- | :--- |
| `w` | `<opaque_token>` | Opaque encoded Host Studio setup (overrides `localStorage`; supports `#w=`) |
| `m` | `<opaque_host_token>` | Opens directly in Host Studio (included in Host Links only) |
| `view` | `cheatbook` | Opens directly into the single-page Cheat Book |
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
