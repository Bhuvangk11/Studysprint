# StudySprint — Smart Study Planner

A responsive, browser-based study tracker for recording study sessions, noticing subjects that need revision, and following a rolling 7-day study-hours goal.

## Features
- **F1 — Add an entry:** date, subject, minutes and confidence (1–5), with required-field, date, minutes and confidence validation.
- **F2 — Saved history:** records are stored in browser `localStorage` and remain after refresh/reopening the same browser.
- **F3 — Edit and delete:** update or remove records; dashboard, chart, progress and alerts recalculate immediately.
- **F4 — Filter/search:** search by subject, filter by subject, and filter by a from/to date range.
- **F5 — Goal and dashboard:** set a weekly goal; see last-7-days total, subject-time chart, weakest subject and progress bar.
- **F6 — Smart alerts:** Science revision reminder and dynamically calculated time remaining to the weekly goal.
- Responsive layout for laptop and phone. No login, backend or external service required.

## How to run
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Add a study session and set your weekly goal.

The app stores data only in the browser's local storage. Data does not sync between devices or browsers. Clearing browser site data will clear the saved study log.

## Deploy for a public live link
You can publish this static site with GitHub Pages:
1. Create a **public** GitHub repository.
2. Upload `index.html` and this `README.md` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for the Pages URL to appear. Open it in a private/incognito window to test that it loads without login.

## Screenshots
Add screenshots of the dashboard and the mobile layout here before submission, for example:
- `screenshots/dashboard.png`
- `screenshots/mobile.png`

## Tools, AI tools and libraries used
- **AI assistant:** ChatGPT (OpenAI), used to help generate and review the app code and README.
- **Languages:** HTML5, CSS3 and vanilla JavaScript.
- **Browser storage:** Web Storage API (`localStorage`).
- **Libraries/frameworks:** None.
- **App builder/hosting:** No app builder is required. GitHub Pages can be used for static hosting.

Update this list if you use any additional tools, libraries, app builders or AI tools while editing, testing, taking screenshots or deploying the project.

## Notes on calculations
- “Last 7 days” includes today and the six calendar days before today.
- The weakest subject is the subject with the lowest average recorded confidence across its saved sessions.
- The Science reminder uses the date of the latest Science session.
- The remaining-goal alert is calculated from study minutes in the rolling last-7-days window.
