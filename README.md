# Network Security Portfolio (Pure HTML + CSS)

A structured, interactive **Dark Tech** portfolio template built with **100% pure HTML5 & CSS3** (zero JavaScript).

## Files
- `index.html` — All sections, interactive controls, and clearly marked `<!-- EDIT HERE: ... -->` sections.
- `styles.css` — Dark tech theme tokens (`:root`), responsive layout, and pure-CSS interactivity.

## Interactive Features (No JavaScript Required)
1. **Expandable Experience Timeline** — Native HTML `<details>`/`<summary>` accordions.
2. **Security Stack Filter** — Filter skills by *Network Defense*, *Auditing & Packets*, *Hardening & Automation*, or *Certifications*.
3. **Project Category Filter + Case Study Modals** — Filter projects and click **Inspect Case Study** to open a full-screen pure-CSS modal overlay.
4. **Responsive Mobile Navigation** — Pure-CSS hamburger drawer on smaller screens.

## Where to Add Your Details
Search for `EDIT HERE` in `index.html` to update:
- **Identity & Hero:** Your name, handle, availability status, and terminal JSON/links.
- **Bio & Details:** Professional bio paragraphs, location, education, and experience timeline items.
- **GitHub & LinkedIn:** Profile URLs, handles, pinned repos, and credential summaries.
- **Projects & Modals:** Update each project card (`#projects`) and its corresponding modal (`#modal-proj-1` to `#modal-proj-4` at the bottom of `index.html`).
- **Contact:** Update `mailto:you@example.com` (or swap the `<form action="...">` with a Formspree/Web3Forms endpoint).

## Preview Locally
Open `index.html` directly in any browser, or run a quick local static server:
```bash
python3 -m http.server 8080
```
Then visit `http://localhost:8080`.
