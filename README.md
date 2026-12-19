# Responsive Personal Profile

A responsive personal profile page for **Kush Chauhan**, Full-Stack Developer. It runs offline when opened directly and uses no external libraries, fonts, CDNs, or network assets. CSS and JavaScript remain inline in `index.html`.

## Files

- `index.html` — page structure, inline styles, and inline behavior
- `profile-photo.jpg` — supplied portrait, optimized for the page
- `cover-art.svg` — original decorative technology cover artwork

## Features

- Wide desktop layout with a 1320px maximum card width and a mobile-first layout
- Personal portrait and decorative cover artwork, both loaded from local files
- OS-aware light/dark theme, saved preference, accessible toggle, and no-flash initialization
- Resume-based role, summary, location, skills, and selected impact highlights
- Copy-email button with Clipboard API, fallback, and screen-reader announcement
- Email, GitHub, LinkedIn, and portfolio links
- Keyboard focus indicators and reduced-motion support
- No external dependencies or network requests

## How to open

1. Open this project folder in your file manager.
2. Double-click `index.html` to open it in your default browser. Keep the two image files beside it so they load correctly. The page works offline.
3. Or open the folder in VS Code, install the **Live Server** extension if needed, right-click `index.html`, and choose **Open with Live Server**.

## Manual testing checklist

The HTML and JavaScript were checked in the workspace. Interactive browser tests were not run after this layout update.

- [ ] Toggle light/dark mode; check label and pressed state, then reload to verify persistence — **Not run**
- [ ] Clear saved theme and confirm OS `prefers-color-scheme` controls first load — **Not run**
- [ ] Copy email and confirm clipboard result and “Email copied!” toast — **Not run**
- [ ] Inspect 320px, 768px, 1024px, and 1440px widths; confirm no horizontal scrolling and images load — **Not run**
- [ ] Navigate by keyboard and verify visible focus states — **Not run**
- [ ] Enable reduced motion and confirm animations/transitions are minimized — **Not run**

## Implementation notes

- **Theming:** CSS custom properties are selected by the root `data-theme` attribute. An inline head script reads localStorage safely before first paint, then falls back to the OS preference. The toggle updates its accessible label and pressed state.
- **Color palette:** Graphite surfaces pair with pale yellow in light mode and muted golden accents in dark mode.
- **Clipboard:** The copy action tries the Clipboard API in a secure context, then a temporary textarea with `execCommand('copy')`; it announces success or failure in an `aria-live` status region.
- **Responsiveness:** The card grows to 1320px on large screens and uses a two-column profile layout at desktop widths. Below that breakpoint it stacks into a single column. Fluid banner, type, and spacing preserve the layout on mobile.
- **Images:** The supplied portrait is included as a local JPEG, and the cover is a local SVG illustration. Neither depends on a network connection.

## Self-review

Checked the updated document for matching IDs, inline JavaScript syntax, local image references, the supplied resume details, and absence of placeholder profile data. Browser layout and interactive behavior still need the manual checks above.
