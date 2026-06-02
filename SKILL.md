---
name: law-prof-dashboard
description: >
  Build or customize a personal dashboard for law professors — generates a self-contained dashboard.html with tabs for Tasks, Deadlines, Courses, Assignments, Grading, Students, Research, Calendar, and Quick Notes. Use this skill whenever a law professor wants to set up a dashboard, rebuild it, add new tabs, or customize what appears in each section. Trigger on "set up my dashboard", "build me a dashboard", "customize my dashboard", "add a tab to my dashboard", "I want a dashboard with [anything]", "rebuild my dashboard", "new dashboard", or any request to create or configure a professor workspace dashboard with sections or tabs. Also trigger when the user says they want to track tasks, courses, and deadlines in one place.
---

# Law Professor Dashboard Builder

This skill guides a law professor through building a fully customized `dashboard.html` — a single self-contained file with the tabs and features they actually use, with all data saved locally in the browser.

## What gets built

- A single `dashboard.html` saved to the user's workspace folder
- Persistent tabs for every selected module
- All data saved in browser `localStorage` (survives page reloads and app restarts)
- Consistent visual design matching the existing dashboard style
- No server required — open in any browser and it just works

---

## Workflow

### Step 1 — Check for an existing dashboard

Read `dashboard.html` from the user's workspace folder. If it exists, ask:

> "I can see you already have a dashboard. Do you want to rebuild it from scratch with new tabs, or just add new tabs to what's there?"

- **Rebuild**: proceed through the full flow below; the new file will replace the old one
- **Add tabs**: note which tabs already exist, then skip to Step 2 and only ask about new ones

If no dashboard exists, proceed directly.

---

### Step 2 — Select tabs

Use `AskUserQuestion` with `multiSelect: true` to ask which tabs to include. Offer these options:

| Option label | Description shown to user |
|---|---|
| Tasks | Kanban board — drag cards between columns like To Do, In Progress, Done |
| Deadlines | Upcoming deadlines list with date, category, and urgency color-coding |
| Courses | Course cards with schedule, ~~lms link, and per-course notes |
| Assignments | Track assignments per course — due dates, status, rubric links |
| Grading | Grading progress tracker — how many left per assignment |
| Students | Student roster with per-student notes, filterable by course |
| Research | Research and writing project tracker with subtasks |
| Calendar | Event list for conferences, meetings, and submissions |
| Quick Notes | Freeform scratch pad that auto-saves as you type |

Also note: "You can also describe a custom tab and I'll build it."

---

### Step 3 — One focused question per tab

For each selected tab, ask a single follow-up question to capture the key customization detail. Keep questions short. Batch them together in one `AskUserQuestion` call if the tool allows multiple questions, otherwise ask them as a short conversational list.

**Per-tab questions:**

- **Tasks**: "What column names do you want? (default: To Do / In Progress / Done — or tell me yours)"
- **Deadlines**: "What categories matter most? (e.g., Grants, Submissions, Course Prep, Conferences, Personal)"
- **Courses**: "What courses are you teaching this semester? Give me names and section numbers if you have them."
- **Assignments**: "Which courses should I set up assignment tracking for? (Can be the same as your courses above)"
- **Grading**: "What assignments are you currently grading or about to grade? I'll pre-populate the tracker."
- **Students**: "Do you want students organized per course, or one combined list?"
- **Research**: "What are your current research or writing projects? (Brief titles are fine)"
- **Calendar**: "Any upcoming events to pre-populate? (Conferences, deadlines, meetings — or leave blank)"
- **Quick Notes**: "Any starter content to include, or blank?"

For any tab the user skips or says "default" / "blank", use sensible defaults.

---

### Step 4 — Generate the dashboard

Build a complete, self-contained HTML file. The generated file should:

1. Match the existing dashboard's visual style exactly (see Design System below)
2. Include only the tabs the user selected
3. Pre-populate any data the user provided in Step 3
4. Save all data to `localStorage` so nothing is lost on reload

#### Design system

Use these CSS variable values exactly — they match the existing `dashboard.html`:

```css
:root {
  --bg-primary: #faf9f5;
  --bg-secondary: #F5F4EF;
  --bg-card: #ffffff;
  --text-primary: #141413;
  --text-secondary: #5c5c5a;
  --text-muted: #8c8c8a;
  --accent: #D97757;
  --accent-hover: #c4684a;
  --border: #e5e4df;
  --border-light: #eeeee9;
  --shadow: rgba(20, 20, 19, 0.04);
  --shadow-hover: rgba(20, 20, 19, 0.08);
}
```

Font: load Inter from Google Fonts — `https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap`

Body font: `'Inter', -apple-system, BlinkMacSystemFont, sans-serif`

#### HTML skeleton

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[User's name or "Dashboard"]</title>
  <!-- Google Fonts, CSS variables, all styles inline -->
</head>
<body>
  <header>
    <div class="header-left">
      <h1>Dashboard</h1>
      <nav class="view-toggle" id="mainTabToggle">
        <!-- One <button> per tab; first tab gets class="active" -->
      </nav>
    </div>
  </header>
  <main id="mainContent">
    <!-- One <section> per tab; first visible, rest display:none -->
  </main>
  <div class="status-bar" id="statusBar"></div>
  <script>
    /* Tab switching + per-tab data logic + localStorage persistence */
  </script>
</body>
</html>
```

#### Tab-by-tab implementation guide

**Tasks** — Kanban board
- Columns defined by user's answer (or default: To Do / In Progress / Done)
- Each column: header with name + card count badge, scrollable card list, "Add card" button
- Cards: title (required) + optional note field, delete button on hover, draggable between columns
- Drag-and-drop between columns using `dragstart`/`dragover`/`drop` events
- localStorage key: `dashboard_tasks`
- Empty state: "No tasks yet — add one below"

**Deadlines** — Date-sorted list
- Add form: title, date (`<input type="date">`), category (dropdown from user's categories), notes
- List sorted ascending by date
- Urgency color coding on the date badge:
  - Past due: `#ef4444` (red)
  - ≤ 7 days: `#f97316` (orange)
  - ≤ 14 days: `#eab308` (yellow/amber)
  - Beyond: `var(--accent)` (normal)
- Mark complete with a checkbox; completed items get strikethrough + reduced opacity
- localStorage key: `dashboard_deadlines`

**Courses** — Card grid
- One card per course: course name, section, schedule, ~~lms URL (clickable link), notes
- Edit-in-place: clicking any field makes it editable
- Add course button creates a blank card
- localStorage key: `dashboard_courses`

**Assignments** — Nested by course
- Course heading with expandable assignment list beneath
- Each assignment: name, due date, status badge (Upcoming / Active / Grading / Complete), notes link
- Click status badge to cycle through statuses
- localStorage key: `dashboard_assignments`

**Grading** — Progress tracker
- One row per assignment: name, graded count / total count input fields, visual progress bar
- Progress bar fills with `var(--accent)` color
- Clicking counts makes them editable inline
- Notes field per assignment
- localStorage key: `dashboard_grading`

**Students** — Roster
- If per-course: tabbed or grouped list by course
- Each student: name, optional notes (click to expand)
- Filter/search box at top
- Import button: paste comma-separated names to bulk-add
- localStorage key: `dashboard_students`

**Research** — Project cards
- Card per project: title, status pill (Drafting / Under Review / Submitted / Published), deadline, description
- Expandable subtask checklist per project
- Add project button
- localStorage key: `dashboard_research`

**Calendar** — Chronological event list
- Each event: name, date/time, location or link, category tag
- Sorted by date; past events collapse into a "Past events" toggle
- Add event form
- localStorage key: `dashboard_calendar`

**Quick Notes** — Auto-saving textarea
- Full-height `<textarea>` that fills the tab
- Debounced auto-save on keystroke (500ms delay)
- Small "Saved" confirmation that fades in/out
- localStorage key: `dashboard_notes`

#### Custom tabs

For any custom tab the user described, build a generic card-based tracker:
- Ask one quick follow-up: "What fields should each item have?" (e.g., Name, Status, Notes, Due Date)
- Build an add form + card list with those fields
- localStorage key: `dashboard_custom_[slugified-tab-name]`

#### JavaScript patterns to follow

- All localStorage reads happen on `DOMContentLoaded`; all writes happen on user action
- Provide a `showStatus(msg)` helper that shows the status bar briefly (fade in, 2s, fade out)
- Tab switching: clicking a tab button shows its `<section>`, hides all others, updates `active` class
- Preserve the currently active tab in `localStorage` key `dashboard_active_tab` so the right tab reopens on reload

---

### Step 5 — Save and present

Save the generated file to `dashboard.html` in the user's workspace folder.

Then use `present_files` to share it, and say something like:

> "Your dashboard is ready — open it in any browser and it'll save your data locally as you work. Let me know if you want to adjust any tab, rename something, or add new sections."

---

## Updating an existing dashboard

When the user asks to **add a tab** later:

1. Read the existing `dashboard.html`
2. Locate the tab nav (`#mainTabToggle`) and the content area (`#mainContent`)
3. Append the new tab button to the nav
4. Append the new tab section to the content area
5. Add the new tab's localStorage logic to the `<script>` block
6. Do **not** regenerate the whole file — preserve all existing data structures and localStorage keys
7. Write the updated file back and present it

When the user asks to **rename a tab or column**: find and replace the relevant display strings only.

When the user asks to **remove a tab**: delete its button from nav and its section from content. Confirm first since this also clears its localStorage data.

---

## Style principles

- Cards over tables wherever possible
- No emoji in the UI unless the user asks for it
- Empty states should be friendly: "No deadlines yet — add one above"
- All interactive elements need hover states (use CSS `transition: all 0.15s ease`)
- Consistent border-radius: 12px on large containers, 8-10px on cards, 6px on small elements
- Keep the generated HTML well-commented so future edits are easy
