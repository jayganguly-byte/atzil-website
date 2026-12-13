# Atzil Legal LLP website (www.atzillegal.com)

Plain static site: four HTML pages plus `assets/`. No build step.

- `index.html`, `practice-areas.html`, `team.html`, `contact.html`
- Host on any static host (Render static site: build command empty, publish directory `.`).
- Enquiry form (`contact.html`): posts to the Apps Script web app set in the form's `action`; until that URL is set it opens the visitor's email app instead.
- Each page shows a Bar Council of India disclaimer on first visit ("I agree").
