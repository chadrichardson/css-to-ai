# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

**CSS to AI** — A DevTools-to-Claude workflow tool that captures CSS changes made in Chrome DevTools and outputs them as a structured JSON payload ready to paste into Claude Code.

**Core problem:** Communicating CSS changes from the browser to Claude is friction-heavy (describe changes verbally, paste full stylesheets, manual copy-paste). This tool bridges that gap with zero setup.

**How it works:**
1. Visit the page (index.html) and click **Copy Script**
2. Open browser DevTools on any page and paste into the **Console** tab
3. Make CSS tweaks in the DevTools Styles panel
4. Click the floating **CSS to AI** button (bottom-right)
5. A modal appears with instructions + JSON diff
6. Click **Copy All** and paste directly into Claude Code

---

## Architecture

### Two-part structure

Everything lives in a single file: `index.html`.

**Part 1 — The landing page** (`index.html`, outer HTML/CSS/JS)
- Presents the tool with a brief description and "How to use" steps
- A **Copy Script** button reads the script from a hidden `<textarea id="script-src">` and copies it to the clipboard
- Light-mode UI using `Inter` (UI font) and `JetBrains Mono` (code font) from Google Fonts

**Part 2 — The injected script** (stored in `<textarea id="script-src">` inside index.html)
- Plain JavaScript IIFE — no dependencies, no build step
- Pasted into the browser DevTools console on the target page
- Captures a CSS baseline on paste, then diffs on demand

### Core Script Components

1. **CSS Snapshots** (`snapshotCSS()` + `parseDeclarations()`)
   - Iterates `document.styleSheets` and reads all `CSSStyleRule` instances
   - Gracefully skips cross-origin sheets (try/catch on `.cssRules` access)
   - Parses `rule.style.cssText` via `parseDeclarations()` rather than iterating the CSSOM property list (`for prop of rule.style` + `getPropertyValue()`)
   - Returns a `Map<selector, Map<property, value>>`

2. **Diff Logic** (`diffCSS()`)
   - Compares baseline snapshot against current state
   - Emits only changed properties on existing rules
   - Filters out `oldValue === '' && newValue === 'initial'` as a safety net against browser-synthesized values
   - Returns array of `{ selector, property, oldValue, newValue }`

3. **Shorthand consolidation** (`consolidateShorthands()`)
   - Post-processes the diff to collapse longhands back into shorthands when all longhands for a known group (e.g. `border-radius`, `margin`, `padding`) changed from the same old value to the same new value
   - Acts as a cosmetic improvement for shorthands Chrome still normalizes in cssText; not needed for correctness with the cssText approach

3. **UI (Shadow DOM)**
   - Fully isolated from host page styles via Shadow DOM
   - Floating pill button labeled **CSS to AI** (bottom-right, fixed position)
   - Modal with instructions + syntax-highlighted JSON
   - Entrance animation with spring curve

4. **Design Aesthetic: Anthropic Warm**
   - Parchment page background (`#f5f4ed`), Ivory card surface (`#faf9f5`)
   - Terracotta brand accent (`#c96442`), Coral hover (`#d97757`)
   - Warm-toned neutrals exclusively (Olive Gray, Stone Gray, Charcoal Warm)
   - Typography: Georgia italic for serif headings/wordmark, `Inter` (UI), `JetBrains Mono` (code)
   - Ring shadows instead of drop shadows for interactive states
   - Source of truth: `tool.css` (shared between `preview.html` and the inlined string in `index.html`)

### Key Design Decisions

- **Shadow DOM isolation:** Ensures the tool never leaks styles into or receives styles from the host page. Critical for injecting into arbitrary websites.
- **Script delivered via textarea:** Keeps the entire project as a single deployable HTML file. The `<textarea id="script-src">` holds the raw script text; the Copy Script button reads `.value` and writes to clipboard.
- **No sourceFile in JSON:** Claude searches CSS files for the selector. Keeps output lean; adding file paths would require complex sheet-tracking logic.
- **Changed properties only:** Script only diffs property value changes on existing selectors. Adding new rules is a future enhancement.
- **cssText parsing over CSSOM iteration:** `snapshotCSS()` reads `rule.style.cssText` and parses it with a regex (`parseDeclarations()`) rather than using `for (const prop of rule.style)` + `getPropertyValue()`. The CSSOM iterator expands shorthand properties into longhands inconsistently — in particular, shorthands containing `var()` references yield both the shorthand and all longhands with empty/initial values, causing spurious diff entries. `cssText` reflects the raw declaration as written in the stylesheet, including `var()` values, so both snapshots use the same serialization and the diff is reliable.
- **IIFE + `window.__cssDiff` namespace:** Script can be re-pasted to reset the baseline without conflicts.

---

## Usage

### Testing the Tool

1. Open `index.html` in a browser
2. Click **Copy Script** — the script is now in your clipboard
3. Open any page in Chrome, open DevTools console (F12 → Console tab)
4. Paste the script and press Enter
5. Change a CSS property in DevTools (Elements > Styles panel)
6. Click the floating **CSS to AI** button (bottom-right)
7. Modal appears with instructions + JSON diff
8. Click **Copy All** to copy the payload to clipboard

### Manual Testing Checklist

**Landing page**
- [ ] "Copy Script" button copies the script text to clipboard
- [ ] Button shows "✓ Copied!" feedback then resets

**Injected script**
- [ ] Floating **CSS to AI** button appears fixed at bottom-right
- [ ] Button's blue pip pulses
- [ ] Clicking button with 0 changes shows empty state (`∅`)
- [ ] Clicking button with changes shows populated JSON
- [ ] Change count badge updates correctly
- [ ] Syntax highlighting: keys (blue), values (green), numbers (violet)
- [ ] Copy button works (clipboard vs fallback `execCommand`)
- [ ] Copy button shows "✓ Copied!" feedback
- [ ] Modal closes on ESC key
- [ ] Modal closes on backdrop click
- [ ] Re-pasting script resets baseline without button duplication
- [ ] Works across different websites (various color schemes, existing styles)

### Integration with Claude Code

Expected Claude Code workflow:
1. User pastes JSON payload into Claude Code chat
2. Claude reads the instructions (part of the payload)
3. Claude searches the codebase for each selector
4. Claude applies only the specified property changes
5. No new classes created, no file reorganization

---

## Development Notes

### No Build Step

Everything is in `index.html`. No bundler, transpiler, or module system. Deployment is trivial: serve or share the HTML file.

### Modifying the Landing Page

Edit the HTML/CSS in the outer `<head>` and `<body>` of `index.html` (outside the `<textarea id="script-src">`). The landing page uses standard inline styles — no Shadow DOM.

### Modifying the Injected Script

The script lives inside `<textarea id="script-src">`. Edit it there directly. Changes are picked up immediately when the Copy Script button is clicked.

### Modifying Injected Script Styles

The source of truth for the tool's CSS is `tool.css` at the project root. Both `preview.html` (via `<link>` + `fetch()`) and `index.html` (via the inlined string in the textarea) consume it.

**Sync workflow — "add tool.css to the tool":**
1. Edit `tool.css` directly. `preview.html` picks up changes on reload.
2. When ready to ship, copy the entire contents of `tool.css`.
3. In `index.html`, open `<textarea id="script-src">`.
4. Find `styleEl.textContent = \`...\`` (roughly one-third of the way into the script).
5. Replace everything between the outer backticks with the copied CSS.

The landing page CSS (`<style>` in `<head>` of `index.html`) is completely separate and is never touched during this sync — only the `styleEl.textContent` string inside the textarea changes.

**Serving preview.html:** Because `preview.html` fetches `tool.css` at runtime, serve it over `http://` (e.g. `python3 -m http.server`). `file://` will fail CORS. `index.html` has no such constraint — it works directly from disk.

### Modifying the JSON Output

The output format is defined in `diffCSS()`. To add fields (e.g., `sourceFile`), update:
1. The `diffCSS()` return statement
2. The `INSTRUCTIONS` string
3. The `highlightJSON()` function if the new field needs syntax coloring

### Font Loading

The landing page loads fonts via a `<link>` tag in `<head>`. The injected script loads the same fonts dynamically into `document.head` of the target page. To change fonts, update both locations.

### Browser Support

- **Required:** Shadow DOM v1, `Map`, ES2020 (arrow functions, template literals, nullish coalescing)
- **Tested:** Chrome/Edge 90+
- **Not tested:** Safari, Firefox (Shadow DOM supported but styling behavior may differ)

---

## Future Enhancements

- **New rules detection:** Track and report CSS rules added during the DevTools session (currently only property changes on existing rules)
- **Stylesheet source tracking:** Include sourceFile in JSON to tell Claude exactly which CSS file to edit
- **CSS Modules / SCSS support:** Detect preprocessed CSS and add a note that selectors may not match source files 1:1
- **Browser extension:** Package as a proper extension for easier installation/updates
- **Undo/redo in modal:** Let users preview diffs before committing changes
- **Multiple snapshots:** Compare different versions instead of just baseline vs. current
- **Export formats:** JSON, JavaScript object, CSS-in-JS, etc.

---

## File Structure

```
/Users/chad.richardson/Claude/Projects/CSS to AI/
├── index.html    # Landing page + embedded injected script (single deployable file)
├── preview.html  # CSS dev preview — live render of the tool UI for styling work
├── tool.css      # Source of truth for the injected tool's Shadow DOM styles
└── CLAUDE.md     # This file
```

---

## Quick Reference

| Task | Command/Action |
|------|----------------|
| Get the script | Open index.html, click Copy Script |
| Test the script | Paste into browser DevTools console on any site |
| Modify landing page | Edit outer HTML/CSS in index.html |
| Modify injected script | Edit contents of `<textarea id="script-src">` in index.html |
| Modify injected styles | Edit `tool.css`, preview via `preview.html` (http://), then sync to `styleEl.textContent` in `index.html` |
| Change fonts | Update `<link>` in `<head>` AND `_font.href` inside the textarea |
| Reset baseline | Re-paste the script into console |
| Cleanup | Script stores state in `window.__cssDiff` namespace |
