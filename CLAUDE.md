# CLAUDE.md — AI Color Palette Agent

## Project Overview

A single-page browser app that generates 5-color palettes from natural language mood descriptions using the Claude AI API. No build tools, no framework, no server — the entire app is `index.html`.

## Repository Structure

```
randomhexcolor/
├── index.html                        # Entire app: HTML + CSS + JS in one file
├── README.md                         # User-facing documentation
├── CLAUDE.md                         # This file
└── .github/
    └── workflows/
        └── static.yml                # GitHub Pages deployment workflow
```

## Tech Stack

- **Plain HTML/CSS/JS** — no frameworks, no npm, no build step
- **Claude API** (`claude-haiku-4-5-20251001`) — called directly from the browser via `fetch`
- **GitHub Pages** — deployed automatically on push to `master`

## Key Conventions

### Single-file architecture
All code lives in `index.html`. CSS is in a `<style>` block in `<head>`, JavaScript is in a `<script>` block at end of `<body>`. Do not split into separate files unless explicitly requested.

### Claude API usage
- Endpoint: `https://api.anthropic.com/v1/messages`
- Required header: `anthropic-dangerous-direct-browser-access: true` (enables browser-to-API calls)
- Model: `claude-haiku-4-5-20251001`
- The API key is entered by the user at runtime; it is never stored server-side or committed to the repo.

### Prompt contract
`generatePalette()` sends a structured prompt requesting a strict JSON response:
```json
{
  "mood_description": "...",
  "colors": [
    { "hex": "#RRGGBB", "name": "Poetic Name" }
  ]
}
```
The response parser strips markdown code fences before `JSON.parse`. If the format changes, update both the prompt and the parser in `renderPalette()`.

### Security
- `escapeHTML()` is used on all user-supplied and AI-returned strings before inserting into the DOM. Do not use `innerHTML` with unescaped content.
- The API key is in a `type="password"` input and is only held in memory during the fetch call.

### Styling
- Dark theme: background `#0f0f1a`, card `#1a1a2e`, borders `#2d2d4e`
- Accent gradient: purple `#7c3aed` → pink `#db2777`
- Font: `'Segoe UI'` stack, monospace for hex codes
- All layout uses flexbox; no CSS grid, no media queries currently

## Development Workflow

### Running locally
No server needed. Open `index.html` directly in a browser:
```
open index.html   # macOS
xdg-open index.html   # Linux
```

### Deployment
Push to `master` → GitHub Actions workflow (`.github/workflows/static.yml`) automatically deploys to GitHub Pages. No manual deployment steps required.

### Making changes
1. Edit `index.html` directly.
2. Test in a browser with a valid Claude API key.
3. Commit and push to `master`.

## Functions Reference (`index.html`)

| Function | Purpose |
|---|---|
| `generatePalette()` | Main entry point; validates inputs, calls Claude API, orchestrates UI state |
| `renderPalette(mood, data)` | Builds and injects the swatch grid HTML from parsed API response |
| `copyHex(hex)` | Copies a hex code to clipboard and shows the toast notification |
| `showStatus(msg, isError)` | Updates the `#status` element; sets `.error` class on errors |
| `escapeHTML(str)` | XSS-safe HTML escape for user/AI-provided strings |

## Constraints & Gotchas

- The Claude API does not support CORS from browsers by default; the `anthropic-dangerous-direct-browser-access` header is required.
- `JSON.parse` failure falls through to a user-visible error — do not silently swallow parse errors.
- The Enter key listener fires `generatePalette()` globally (any key press on the page). Scoping this to the input fields would be a future improvement.
- GitHub Pages serves the entire repo root, so any file committed to `master` is publicly accessible.
