# Law Professor Toolkit

A comprehensive Cowork plugin for law professors teaching legal writing, research, and practice skills — combining teaching support, course material creation, legal research, simulation design, and document styling into a single integrated toolkit. Configures itself for your course on first use.

---

## Installation

### Prerequisites

- **Claude Code CLI** installed — [get it at claude.ai/code](https://claude.ai/code)
- Logged in via `claude login`
- **Node.js v18+** (required for the FileSystem connector)

---

### Method 1 — CLI Commands (Recommended)

The fastest path. Run these two commands inside any Claude Code session:

```shell
# Add the repository as a plugin source
/plugin marketplace add mccainchanal-ai/Law-Prof-Toolkit

# Install the plugin
/plugin install law-professor-toolkit
```

Then reload:

```shell
/reload-plugins
```

---

### Method 2 — Interactive Plugin Manager

Useful if you prefer a guided UI:

1. Run `/plugin` inside Claude Code to open the plugin manager
2. Navigate to the **Marketplaces** tab
3. Add the source URL: `[https://github.com/mccainchanal-ai/Law-Prof-Toolkit](https://github.com/ProfJAJONES/lawprofessor_skills'`
4. Switch to the **Discover** tab
5. Find **LawProfessor_skills** and press Enter to select it
6. Choose your install scope — **User** (available in all projects) or **Project** (this project only)
7. Run `/reload-plugins` to activate

---

### Method 3 — Manual Install (Offline / Air-Gapped)

If you can't reach GitHub from Claude Code directly:

1. Clone or download the repository:
   ```bash
   git clone https://github.com/ProfJAJONES/lawprofessor_skills/
   ```
2. Copy the folder into your Claude plugins directory:
   - **macOS/Linux:** `~/.claude/plugins/`
   - **Windows:** `%APPDATA%\Claude\plugins\`
3. Run `/reload-plugins` inside Claude Code

---

### Verify Installation

After reloading, confirm the plugin is active:

```shell
/plugin list
```

You should see **law-professor-toolkit** in the list. Try a trigger phrase like `"set up my dashboard"` or `"create a rubric for"` to confirm skills are responding.

---

### Updating

To pull the latest version:

```shell
/plugin update law-professor-toolkit
/reload-plugins
```

---

## Skills

### Law Professor Dashboard

Builds a fully customized, self-contained `dashboard.html` — a personal workspace hub that opens in any browser with no server required. All data is saved locally in browser `localStorage` so nothing is lost between sessions.

**What you get:** a single HTML file with persistent tabs for the modules you choose:

| Tab | What it does |
|-----|-------------|
| **Tasks** | Kanban board — drag cards between custom columns (e.g., To Do / In Progress / Done) |
| **Deadlines** | Date-sorted list with urgency color-coding (red → orange → yellow as dates approach) |
| **Courses** | Course cards with schedule, LMS link, and per-course notes — all editable in place |
| **Assignments** | Per-course assignment tracker with due dates and status badges |
| **Grading** | Progress tracker with visual progress bars — graded count vs. total |
| **Students** | Roster with per-student notes, course filtering, and bulk-import from a name list |
| **Research** | Writing project cards with status, deadline, and expandable subtask checklists |
| **Calendar** | Chronological event list for conferences, submissions, and meetings |
| **Quick Notes** | Auto-saving scratch pad |

On first use, the skill asks which tabs you want and one focused question per tab (e.g., your column names, course list, current grading assignments) — then generates the complete file. You can add, rename, or remove tabs at any time by asking.

**Trigger phrases:** "set up my dashboard", "build me a dashboard", "customize my dashboard", "add a tab to my dashboard", "rebuild my dashboard", "I want to track tasks, courses, and deadlines in one place"

---

### Law Professor Teaching Assistant
Comprehensive teaching assistant for any legal writing or practice skills course. On first use, runs a short intake to collect your name, institution, course name, legal writing framework (CREAC, IRAC, TREAT, etc.), assignment types, formatting rules, and citation style — then uses that profile to personalize every output. Handles productivity dashboards, course content creation, grading material creation, and student coaching.

**Trigger phrases:** "create a rubric for", "write a fact pattern", "design a simulation", "grade this memo", "give feedback on", "build a semester plan", "create an assignment sheet", "coach student on", "objective memo", "persuasive memo", "contract drafting"

**Bundled references:** `skills/lps-teaching-assistant/references/legal-writing-frameworks.md` — detailed quality standards for rule synthesis, rule explanation, application, and conclusions; objective vs. persuasive writing criteria; contract drafting standards; and common student errors by course stage.

### Skill Creator
Guided workflow for creating, testing, improving, and benchmarking new Claude skills. Supports the full loop: intent capture → skill drafting → eval design → parallel test runs → qualitative review → iteration → description optimization → packaging.

**Trigger phrases:** "create a skill for", "build a skill that", "improve this skill", "optimize the skill description", "run evals on", "benchmark this skill"

### MCP Builder
Step-by-step guide for building high-quality MCP (Model Context Protocol) servers in TypeScript or Python. Covers planning, implementation, testing, and evaluation creation.

**Trigger phrases:** "build an MCP server", "create an MCP for", "wrap this API for Claude", "build MCP tools", "expose tools to Claude"

**Note:** The mcp-builder skill references detailed implementation guides in a `reference/` directory. If you need the full TypeScript/Python implementation guides and best practices docs, copy the `reference/` folder from the original mcp-builder skill into `skills/mcp-builder/reference/`.

### Theme Factory
Toolkit for applying professional visual themes to presentations, documents, and HTML artifacts. Includes 10 pre-set themes with curated color palettes and font pairings, plus the ability to generate custom themes on-the-fly.

**Trigger phrases:** "apply a theme to", "style this deck", "make this look professional", "what themes are available", "create a theme for"

**Note:** The theme-factory skill requires asset files (`theme-showcase.pdf` and `themes/` directory) from the original skill installation to display the full theme showcase. Copy these from the original `theme-factory` skill directory into `skills/theme-factory/`.

---

## Connectors (MCP Servers)

| Connector | Purpose | Setup Required |
|-----------|---------|----------------|
| **Canvas** | Course management, gradebook, assignments, student submissions, announcements | Connect via Cowork connector registry |
| **CourtListener** | Federal court opinions, dockets, RECAP filings, case law research | Connect via Cowork connector registry |
| **Courtroom5** | Legal research and self-help litigation tools | Set `COURTROOM5_MCP_URL` and `COURTROOM5_API_KEY` environment variables |
| **FileSystem** | Read/write local files (Documents, Downloads, Desktop) | Requires Node.js; runs via `npx @modelcontextprotocol/server-filesystem` |
| **NotebookLM** | AI-powered notebook for research, source ingestion, audio overviews | Connect via Cowork connector registry |
| **PowerPoint (Anthropic)** | Create and edit .pptx presentation files | Connect via Cowork connector registry |
| **Word (Anthropic)** | Create and edit .docx Word documents | Connect via Cowork connector registry |
| **Zotero** | Reference management, citation library, research bibliography | Set `ZOTERO_API_KEY` environment variable |

---

## Setup

### Environment Variables

Set the following in your shell profile (`.zshrc`, `.bash_profile`, etc.) or your system environment:

```bash
# Required for Courtroom5 integration
export COURTROOM5_MCP_URL="https://api.courtroom5.com/mcp"
export COURTROOM5_API_KEY="your-courtroom5-api-key"

# Required for Zotero integration
export ZOTERO_API_KEY="your-zotero-api-key"
```

### FileSystem MCP

The filesystem connector runs locally and requires Node.js (v18+). It grants read/write access to `~/Documents`, `~/Downloads`, and `~/Desktop`. To grant access to additional directories, edit the `args` array in `.mcp.json`.

### Dashboard Setup

The dashboard requires no server, no dependencies, and no environment variables. When you run the **Law Professor Dashboard** skill for the first time, it will:

1. Ask which tabs you want (Tasks, Deadlines, Courses, etc.)
2. Ask one quick question per tab to pre-populate your data
3. Generate a `dashboard.html` file and save it to your workspace folder

**To open your dashboard:** find `dashboard.html` in your workspace folder and open it in any modern browser (Chrome, Firefox, Safari, Edge). Bookmark it for quick access.

**Data persistence:** everything you add is saved automatically in your browser's `localStorage`. Data survives page reloads and app restarts but is tied to the browser and device. To back up or move your data, use the browser's developer tools to export localStorage, or simply keep the HTML file in a synced folder (e.g., iCloud Drive, Dropbox).

**To update the dashboard later:** just ask — "add a Research tab to my dashboard", "rename my grading columns", or "rebuild my dashboard from scratch" — and the skill will edit or regenerate the file in place.

---

### Pre-Installed Connectors

Canvas, CourtListener, NotebookLM, PowerPoint, and Word connectors are available through the Cowork connector registry. If they aren't already connected, use the Cowork connector setup flow to add them.

---

## Usage

### Teaching Workflow Example

```
"Create a rubric for a persuasive memo on premises liability"
→ teaching-assistant runs intake (first time), then generates a rubric
  with behavioral anchors matched to your grading scale and framework

"Write a fact pattern for an objective memo assignment on contract formation"
→ teaching-assistant drafts a fact pattern with balanced facts on both sides

"Design a Tavus client interview simulation for a landlord-tenant dispute"
→ teaching-assistant routes to lsw-context-engineering-planner
```

### Research Workflow Example

```
"Find federal cases on landlord liability for third-party violence"
→ CourtListener MCP searches RECAP and opinions

"Add this case to my research notes"
→ Zotero MCP saves to reference library

"Summarize my research sources"
→ NotebookLM MCP ingests and synthesizes
```

### Document Creation Example

```
"Create a slide deck for my torts lecture"
→ PowerPoint MCP creates .pptx file

"Apply a professional theme to this deck"
→ theme-factory shows theme options and applies your choice

"Save the syllabus as a Word document"
→ Word MCP creates .docx file
```

---

## Customization

This plugin uses `~~lms` as a placeholder for your learning management system. By default it assumes Canvas — if you use a different LMS (Blackboard, Moodle, D2L, etc.), replace `~~lms` with your system's name using the `cowork-plugin-customizer` skill, or manually find-and-replace in the skill files. See `CONNECTORS.md` for the full list of placeholders and where they appear.

---

## Companion Skills

This plugin works best alongside these separately installed skills:

- `tavus-legal-sim-prompt-writer` — Writes Tavus CVI system prompts for legal simulations
- `lsw-context-engineering-planner` — Plans full context engineering and professor's guide for Tavus personas
- `bluebook-citation-checker` — Full Bluebook 22d ed. citation audit
- `nextgen-bar-question-writer` — Drafts NextGen bar exam questions
- Any assignment-specific graders for your course (can be built using the Skill Creator)

---

## Version

0.1.0 — Initial release
