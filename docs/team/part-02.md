# Part 2 — Trip Planner & Shared UI

This is an assigned module package extracted from the existing BanglaVoyage source
snapshot at commit `01fb0ebb9ef3cab0359c361ec90b4a7bcebd2e24` (https://github.com/diprosayed/BanglaVoyage).
It is not a standalone app, and importing it is not evidence of original authorship.
Review and test the assigned code and make genuine improvements yourself before
committing; credit the original shared project and record your own contributions.

## Assigned scope
- Trip planner, budget and cost calculations, route optimization and itinerary
- Division and district filters for planning
- Shared app shell, navigation history, navbar, language strings, styles and build configuration

## Before pushing

- The team creates **one new empty GitHub repository** and the owner invites all
  four members as collaborators (Settings → Collaborators).
- Push the parts in order 1, 2, 3, 4 so the shared foundation exists first.
- Each member uses their own signed-in GitHub account and their own verified Git
  name/email. Do not share passwords or tokens. Run `gh auth status` if using
  GitHub CLI; authenticate yourself if necessary.
- Keep the ZIP file outside the repository (e.g. Downloads). These packages contain
  relative paths starting at the project root. They do not contain .git history,
  credentials, actual SQLite databases, or node_modules.

## Windows PowerShell

For the first member, clone the empty team repository. For subsequent members,
clone after the previous part has been merged. Replace the URL placeholder with
the team's new repo URL.

```powershell
git clone https://github.com/OWNER/NEW-REPOSITORY.git
cd NEW-REPOSITORY
git status
Expand-Archive -Path "$HOME\Downloads\BanglaVoyage_Part_02_Trip_Planner_UI.zip" -DestinationPath .
git status
```

If a folder already exists, pull main before extraction instead of cloning again.
No source file in your archive duplicates a source file in another part.
After checking the changes and performing your own work:

```powershell
git add -A
git diff --cached --stat
git commit -m "Import and review part 2: Trip Planner & Shared UI"
git push origin main
```

Only use a commit message that describes what you actually performed. If main is
protected, create a feature branch, push it and open a pull request instead.
Use your own verified account and check your GitHub commit association.

## After ALL FOUR packages have been combined

Run these from the repository root:
```powershell
npm ci
Copy-Item .env.example .env
npm run db:setup
npm test
npm run build
npm run dev
```
Set the private JWT_SECRET and any optional demo account passwords locally in
.env. Never commit .env or the SQLite data file. Do not overwrite an existing
.env file. The application uses localhost:3000 by default.

## Original files included (15)

- `index.html`
- `src/App.jsx`
- `src/components/Navbar.jsx`
- `src/components/SafeImage.jsx`
- `src/i18n/translations.js`
- `src/index.css`
- `src/main.jsx`
- `src/pages/TripPlannerPage.jsx`
- `src/utils/navigationHistory.js`
- `src/utils/navigationHistory.test.js`
- `src/utils/plannerFilters.js`
- `src/utils/plannerFilters.test.js`
- `src/utils/tripOptimizer.js`
- `src/utils/tripOptimizer.test.js`
- `vite.config.js`
