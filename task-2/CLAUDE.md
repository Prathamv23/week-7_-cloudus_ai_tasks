# Fresher Hub

Internal portal for our fresher batch. One static multi-page site, with one page per module (notices, team, leave, daily updates, doubts, events, resources). No framework and no build step for JS.

**Stack:** HTML, Tailwind CSS v4 (compiled with the Tailwind CLI), vanilla JavaScript (`fetch`), and `json-server` with `db.json` as the backend.

## Run it

```bash
npm install            # first time only
npm run api            # json-server on http://localhost:3000, watching db.json
npm run dev            # Tailwind watcher: src/input.css -> src/output.css
```

- Serve the repo root with any static server (VS Code Live Server is fine). Open `index.html`.
- Keep `npm run dev` running while you edit HTML or `shared/theme.css`. Otherwise new classes won't appear.
- Module JS currently calls the hosted API (`https://fresher-hub-api-cloudus.onrender.com/<collection>`), not localhost. To test against your local `db.json`, swap `API_URL` to `http://localhost:3000/<collection>` locally and **never commit that change**.
- There are no tests and no linter. Verify changes by loading the page in a browser and doing add/list/delete on the real UI.

## Structure

```
index.html            Home page (module cards)
header.html           Shared nav, fetched into <div id="header-bar">
footer.html           Shared footer, fetched into <div id="footer-container">
db.json               Local json-server data (shape is fixed, see Rules)
shared/theme.css      Design tokens (@theme) + shared "fh-" components. Edit styling here.
src/input.css         Tailwind entry; imports shared/theme.css
src/output.css        GENERATED. Never edit by hand.
styles.css            Legacy; only index.html uses it. Don't extend it.
assets/               icons/, images/
modules/<name>/<x>.html + <x>.js   One folder per module:
  notice-board/    notice.*     collection: notices
  team-directory/  team.*       collection: team
  leave-request/   leave.*      collection: leaves
  daily-update/    daily.*      collection: updates
  doubts-board/    doubts.*     collection: doubts
  events/          events.*     collection: events
  resources/       resources.*  collection: resources
```

A module is exactly one `.html` and one `.js` in its own folder. Each module page links `../../src/output.css`, mounts the shared header/footer via `fetch('../../header.html')`, and holds its own logic and DOM code in its own `.js`. Don't put one module's logic in another module's file.

## Conventions

- **Styling:** Tailwind utility classes plus the tokens in `shared/theme.css` (`bg-surface`, `text-heading`, `border-line`, `text-primary`, `fh-` components). Don't hardcode hex colours in HTML or JS. Add a token to `theme.css` instead.
- **JS:** `const API_URL = ".../<collection>"` at the top of each module. Use `async/await` with `try/catch`, check `response.ok`, and show an empty state and an error message in the UI instead of failing silently. Escape user-provided text before putting it in `innerHTML` (see `escapeHTML` in `doubts.js`). Validate URLs (see `getSafeResourceUrl` in `resources.js`).
- **Naming:** existing code mixes styles, so match the file you're in. For new code use `camelCase` for variables and functions (`getUpdates`, `displayUpdates`), `UPPER_SNAKE_CASE` for constants (`API_URL`, `ITEMS_PER_PAGE`), and `kebab-case` for folders and file names. Element IDs are camelCase (`updateForm`, `emptyState`).
- **Branches:** `feature/<module-name>` (e.g. `feature/daily-update`), and `fix/<short-description>` for bug fixes. Branch from an up-to-date `main`.
- **Commits:** `type: short imperative summary`, lowercase type, one space after the colon.
  Types: `feat`, `fix`, `style`, `refactor`, `docs`, `chore`. Optional scope: `refactor(doubts-board): ...`.
  Example: `feat: add pagination to team directory`
- **PRs:** one PR per branch into `main`. Pull/merge the latest `main` into your branch before opening it and resolve conflicts on your side.

## Rules

1. **Never commit or push to `main`.** Always work on a branch and open a PR.
2. **Do not add new packages** (npm or CDN `<script>`/`<link>`) without asking first. Use what's already here.
3. **Do not change the `db.json` shape.** Don't rename or remove collections or fields. Don't add required fields. Don't change the type of an existing field. If a feature seems to need that, stop and ask.
4. Never hand-edit `src/output.css`. Run `npm run dev` to regenerate it.
5. Don't change `header.html`, `footer.html` or `shared/theme.css` for a single module's needs. They affect every page, so mention it in the PR if you must.
6. Don't commit `node_modules/` or `.env`, and don't commit local API URL edits.
7. Keep changes small and scoped to the module you were asked to work on. Don't reformat or refactor unrelated files.

## db.json collections (reference only, do not reshape)

`notices`, `team`, `leaves`, `updates`, `doubts`, `events`, `resources`. Each is an array of objects with a json-server `id`. Example fields: `leaves` has `name`, `from`, `to`, `reason`, `status`, `created_at`. `updates` has `date`, `name`, `description`, `blocked`. `team` has `name`, `track`, `skills[]`, `image`. Read the existing module's JS to see the exact fields it reads and writes before touching data code.
