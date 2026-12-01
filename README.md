# Hawula website

Static site for Hawula: landing page, How it works, Privacy, Terms, Delete account, plus the invite landing page.

- `/` landing page
- `/how-it-works/`, `/privacy/`, `/terms/`, `/delete-account/`
- `/join/<code>` invite landing page (served from `join/index.html` for any code)
- `/.well-known/assetlinks.json` lets Android open the app straight from invite links. It holds the Play app signing SHA-256 fingerprints, so keep it in sync with Play Console (Protected with Play, Manage Play app signing).

Served by Firebase Hosting at https://hawula.web.app (site `hawula`); https://hawula-b4319.web.app serves the same files. It is also still published on GitHub Pages at https://rafi911.github.io/hawula-site/ because the app and the Play listing link there. Keep that live until the app and Play Console use the new addresses.

## Deploy
    npm install -g firebase-tools
    firebase login
    firebase deploy --only hosting
