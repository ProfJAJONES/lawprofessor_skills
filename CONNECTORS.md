# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whichever tool you connect in that category. During setup, replace these placeholders with your specific tool's name — or use the `cowork-plugin-customizer` skill to do it automatically.

This means the plugin works regardless of which specific products your institution uses.

## Connectors for this plugin

| Category | Placeholder | Default (included) | Other options |
|----------|-------------|-------------------|---------------|
| Learning Management System | `~~lms` | Canvas | Blackboard, Moodle, D2L/Brightspace, Sakai |

## Where placeholders appear

- **law-prof-teaching-assistant** — references `~~lms` when offering to sync assignment data or configure grade columns
- **law-prof-dashboard** — references `~~lms` in the Courses tab (for linking to your course pages)

## How to customize

**Option 1 — Manual:** Find and replace every instance of `~~lms` in the skill files with your LMS name (e.g., `Blackboard`).

**Option 2 — Skill:** Run the `cowork-plugin-customizer` skill and tell it which LMS you use. It will apply the substitution across the plugin automatically.

## Other connectors

The following connectors are declared in `.mcp.json` and connect through Cowork's registry — no placeholder substitution needed, just connect them through the Cowork connector setup flow:

| Connector | Purpose |
|-----------|---------|
| Canvas | LMS (default for `~~lms`) |
| CourtListener | Federal case law and docket research |
| Courtroom5 | Legal research and self-help litigation tools |
| NotebookLM | AI-powered research notebook |
| PowerPoint By Anthropic | Create and edit .pptx files |
| Word By Anthropic | Create and edit .docx files |
| Zotero | Reference management and citation library |
| filesystem | Local file access (requires Node.js v18+) |
