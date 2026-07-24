# 📋 To Do List

A clean, modern to-do list that lives in a **single HTML file** — no frameworks, no build tools, no backend. Just open it in any browser and start tracking your tasks.

## Features

### Sections
- Add, rename (inline), and delete sections to organize your tasks.
- Sections are **expandable and collapsible** — click the chevron to fold a section away.
- Each section shows an `open/total` count badge.

### Tasks
- Add, rename (inline), and delete tasks within any section.
- **Automatic timestamp** — every new task records when it was created.
- Check a task off as done (strikethrough + muted styling).
- **Priority** levels (low / med / high) — click the badge to cycle, color-coded.
- Optional **due date** with red highlighting when overdue.
- Optional **notes** per task, collapsible to save screen space.

### Languages
- Full **English ⇄ Brazilian Portuguese (pt-BR)** interface toggle.
- Dates and timestamps localize automatically to the selected language.
- The language choice is remembered across sessions.

### Themes
- **Light and dark** theme toggle, remembered across sessions.

### Data & backups
- All data is saved to the browser's `localStorage` — your list survives reloads and restarts on the same device.
- **Export** a `.json` backup file at any time (⬇ button), and **Import** it to restore (⬆ button) — your safety net against clearing browser data or moving to a new machine.

## Getting started

1. Download `todo.html`.
2. Open it in any modern browser (double-click, or drag into the browser).
3. Start adding sections and tasks.

That's it — no installation, no dependencies, no internet connection required.

## How it works

The entire app is self-contained in one file:

- **HTML** for structure
- **Embedded CSS** for styling (CSS variables drive theming; an inline SVG provides the favicon)
- **Vanilla JavaScript** for all interactivity, state management, and `localStorage` persistence

Because it's a single file, you can keep it anywhere — your Desktop, a USB stick, a cloud folder — and it just works. The export/import feature lets you move your data between browsers or machines as a portable `.json` file.

## Tech notes

- No frameworks, no build step, no bundler — pure HTML/CSS/JS.
- All user input is HTML-escaped on render (XSS-safe).
- Storage key: `todo.state.v1` in `localStorage`.

## License

Free to use, modify, and share.
