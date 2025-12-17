# Google Sheets Apps Script Template

Starter repo for building Google Sheets backed web apps with Apps Script + Alpine.js. It mirrors the `worship-plan-ts` tooling (esbuild bundling, Tailwind CSS, RPC switch) but ships with a single sample view/app so you can plug in your own modules.

## What's inside
- **Apps Script backend** in `src/*.ts` bundled into `dist/Code.gs` via esbuild.
- **Alpine.js front end** in `src/html/` with a pre-wired topbar, context pack, util helpers, and a sample module (`sampleApp`).
- **RPC pattern** (client `callRpc()` + server `src/rpc.ts`) for Sheets CRUD.
- **Bootstrap helpers**:
  - `scripts/bootstrap.mjs` writes `.clasp.json` interactively.
  - `runInitialSetup()` (Apps Script) creates sheets/headers defined in `src/constants.ts` so you can start from a blank spreadsheet.
- **Standalone build** path (`npm run build:standalone`) for hosting outside the Apps Script iframe if needed.

## Getting started
1. `cd google-sheets && npm install`
2. `npm run bootstrap` and supply your Apps Script `scriptId` (skip if `.clasp.json` already configured).
3. `npm run build && npx clasp push` to upload the backend + HTML files.
4. Run the `runInitialSetup` function from the Apps Script editor (or choose **Template ? Initialize Sheets** from the custom menu in the bound sheet) to create the starter tabs/headers.
5. Deploy the Web App (Deploy ? Test deployments or Web App) and start iterating.

## Customizing the template
- Update `src/constants.ts` with sheet names/columns for your project. Add entries to `SHEET_SCHEMAS` so `runInitialSetup()` knows what to create.
- `src/features/sample.ts` shows how to read/write Sheets data. Copy it to create additional features and wire new RPC methods inside `src/rpc.ts`.
- Client-side, duplicate `src/html/js/apps-sample.html` + `src/html/views/sample.html` to spin up additional Alpine apps. Update `src/html/index.html` to mount your new views under whichever routes you need.
- Add client defaults/constants in `src/html/context.html` so multiple views can share them.
- Replace the placeholder views (Plan/Songs/Team/Availability) as your project grows. They currently just explain how to get started.

## Available scripts
- `npm run build`: bundle server, copy HTML, build CSS.
- `npm run watch`: dev loop (build/copy/push on change).
- `npm run build:standalone`: produce `dist-standalone/index.html` with all partials inlined.
- `npm run bootstrap`: interactively generate `.clasp.json`.

## Sheet bootstrapper
`runInitialSetup()` reads `SHEET_SCHEMAS` and ensures each sheet exists with the defined header row + frozen header. Extend the schema to include all tables you rely on. This lets you bind the project to a brand-new spreadsheet without manual table creation.

## Notes
- Secrets (API keys, spreadsheet IDs) should live in Script Properties. `SPREADSHEET_ID` defaults to the bound spreadsheet when empty.
- Feel free to remove modules you don't need (watch tasks, standalone build) if you're aiming for a lighter scaffold.
- The template intentionally keeps TypeScript for server code—it gives you typing for Sheets, RPC payloads, and IDE hints.
