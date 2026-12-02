# Cookhouse Connect

Independent mobile-first cookhouse demonstration. All menus, camp labels, baseline votes and ratings are synthetic. Nutrition and dietary tags are illustrative, not verified dietary or allergen advice. No SAF connection, backend, authentication or database.

## Run locally
Install Node.js 22 (or a compatible Node.js version for Vite 6), then open a terminal in this folder:

```sh
npm install
npm run dev -- --host 0.0.0.0
```
Open the local URL printed by Vite (normally http://localhost:5173). For a phone on the same trusted network, use the Network URL printed by Vite. To build: `npm run build`; to preview that build: `npm run preview`.

## Interactions
Select one of three fictional camps, choose a meal, vote for a dish, or submit a star rating with an optional comment. Dashboard totals combine sample data with local entries for the selected camp. Votes can be changed; one vote per camp/meal/browser. Feedback entries accumulate. Browser localStorage keys: `cc-votes`, `cc-feedback`. Clear these keys to reset. Do not enter personal or operational information.

## Verification
`npm test` runs Node unit tests for menu coverage, vote replacement, camp-scoped feedback and storage. Dependency installation was attempted but blocked by DNS/network access to registry.npmjs.org. Vite build, browser rendering and end-to-end tests were therefore not verified here.

Manual smoke test after installation: switch camps and meal tabs; vote and change vote; reload and verify persistence; submit feedback without stars (validation), then with stars and optional comment; reload and check dashboard; inspect at 375px and desktop widths.

Design adaptation: fictional camp names, emoji food illustrations instead of photos, responsive desktop navigation, bar-based trends. Palette and four-screen navigation follow the supplied mock-up.
