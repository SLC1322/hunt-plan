# hunt-plan

A single-page field guide that loads its content from `plan.json`.

## Files

| File | What it does | Edit it? |
|---|---|---|
| `index.html` | The page: 8 tabs, colors, night mode. Reads `plan.json` for the Today, Hunt plan, Animals, Skills and Land tabs. The Load-out, Field dressing and Sounds tabs are fixed content. | Only the color block and the lists (load-out, sounds, ID photos) at the top |
| `plan.json` | The data: dates, conditions, steps, cards. Replaced on each update. | By the update job only |
| `validate.js` | Checks `plan.json` before publishing. Blocks unsafe or identifying content. | No |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. | No |

## Update rule

1. Write the new `plan.json`.
2. Run `HUNT_BLOCK_TERMS="<private word list>" node validate.js plan.json`.
   The word list is kept outside this repo. The check fails if it is missing.
3. Commit and push only if it prints `OK`.

## Data shape (schema 1)

`plan.json` holds `schema`, `generated` (ISO date-time) and `hunts` (1 to 4 entries in date order).
Each hunt holds `date`, `label`, `subtitle`, optional `rules`, `conditions`, `wind`, `safe_arc`,
`in_season`, `plan`, `load`, `animals`, `skill`, `land`, `safety`, `regs` and `gaps`.
`validate.js` is the exact definition. Text may use `**bold**` and nothing else.

## Tabs (Dec 8, 2026)

1. Today: live National Weather Service forecast and pressure trend (uses the phone's location; it is stored only on the phone), sun/moon times and solunar windows (computed on the phone), the plan's rules, and the in-season table.
2. Load-out: fixed night-before checklist from the squirrel pack lid card. Ticks are saved on the phone until Reset. Below it, the plan's gun-and-shells card. Plan lines that start with "Pack -" are not shown.
3. Hunt plan: conditions the plan was built on, the steps, and the shooting-arc diagram.
4. Animals: the plan's animal cards (with a photo when the name matches) plus a fixed Field ID guide of 19 species and look-alike pairs. Photos load from Wikimedia Commons; all are public domain or Creative Commons, credited on the page. 5. Skills. 6. Land and safety: USGS aerial/topo map with GPS dot; pins are stored only in the phone's browser (never in this repo), with a copy-paste backup.
7. Field dressing: deer, squirrel, rabbit, turkey. Our own steps and drawings, with the source guides credited.
8. Sounds: identification only, headphones only. Clips must be the owner's own, public domain, or a license that allows sharing, with credit.
