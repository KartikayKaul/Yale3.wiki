# 🛠 How Yale3 Works

Yale3 runs as a content script on LinkedIn profile pages and:

1. Injects a floating sidebar UI (`slider.html`).
2. Uses DOM selectors (`selectors.js`) to extract profile data.
3. Allows user to review & save the scraped data as JSON.
4. Uses `events.js` as a service worker for messaging.

Data is pulled from:
- Basic Info
- Experience
- Education
- Certifications
- Skills

Data is rendered into `textarea` fields, editable by the user.
