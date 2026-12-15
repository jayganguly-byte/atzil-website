# Atzil Legal LLP website (www.atzillegal.com)

Plain static site: five HTML pages plus `assets/`. No build step.

- `index.html`, `practice-areas.html`, `team.html`, `contact.html`, `privacy.html`
- Host on any static host (Render static site: build command empty, publish directory `.`).
- Enquiry form (`contact.html`): posts to the firm's Apps Script web app, which adds a row to the "Atzil Legal - Website enquiries" Google Sheet and emails both partners.
- Each page shows a Bar Council of India disclaimer on first visit ("I agree").
