# Project Review: `album-website`

## Overview
This repository is a simple static website with three pages:
- Home (`index.html`)
- Album (`album.html`)
- Contact (`contact.html`)

A single stylesheet (`style.css`) drives the visual design and layout across all pages.

## What’s working well
1. **Clear structure for a small static site**
   - The three-page structure is easy to follow and deploy.
2. **Consistent navigation pattern**
   - Each page includes a top navigation section with matching links.
3. **Responsive album grid concept**
   - The album uses CSS Grid (`repeat(auto-fit, minmax(300px, 1fr))`), which scales better than fixed columns.
4. **Basic accessibility present**
   - Images include `alt` text and form fields include placeholders.

## Key issues found (priority order)

### 1) Broken navigation link on Contact page (High)
On `contact.html`, the `CONTACT` nav item links to `album.html` instead of `contact.html`.
- Impact: confusing navigation and poor UX.
- Fix: update the third nav anchor to `href="contact.html"`.

### 2) CSS variable likely undefined (High)
In `style.css`, `.album` uses:
```css
background-color: hsl(var(--primary) / 0.05);
```
No `--primary` variable appears defined in the stylesheet.
- Impact: inconsistent rendering depending on browser handling.
- Fix: define `--primary` in `:root` or replace with a concrete color.

### 3) Publicly exposed third-party form access key (Medium)
`contact.html` includes a visible `access_key` for Web3Forms in plain HTML.
- Impact: key can be reused by others (spam/abuse risk).
- Fix: rotate the key, apply provider-side domain restrictions/rate-limits, and optionally migrate to a backend relay if stronger control is needed.

### 4) Minor HTML validity/semantics issues (Medium)
- `input type="name"` is not a valid standard type (should be `type="text"`).
- Empty `<figcaption>` tags add noise for assistive tech.
- Repeated header markup on each page could be centralized if templating is later introduced.

### 5) Mobile/layout polish opportunities (Low)
- `.talk-to-me` uses `margin-left: 45%`, which can misalign on small screens.
- Fixed header + large top margins are brittle and can be improved with spacing tokens and consistent container rules.

## Recommended next steps
1. Fix navigation and invalid `input` type.
2. Define missing CSS variables (or remove variable usage).
3. Replace empty `figcaption` tags with meaningful captions or remove them.
4. Harden contact form anti-abuse setup (key rotation + restrictions).
5. Add a minimal QA checklist:
   - Verify all nav links on every page.
   - Check layout at common breakpoints (mobile/tablet/desktop).
   - Run HTML/CSS validation in CI.

## Suggested tooling
- Add `prettier` for formatting consistency.
- Add `html-validate` and `stylelint` for basic static checks.
- Optionally add Lighthouse checks for accessibility/performance baselines.
