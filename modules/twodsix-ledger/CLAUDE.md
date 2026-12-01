# CLAUDE.md: Twodsix Ledger

Instructions for working on this module. Read `BACKLOG.md` (what we have decided to wait with) and `dev/RELEASING.md`
(the release checklist) before changing things around them.

## The project

`modules/twodsix-ledger/` is a Foundry VTT module (id `twodsix-ledger`, Foundry v14) for the Twodsix system. It replaces
the Finances tab of the traveller sheet with a ledger and gives the Inventory tab a clearer layout. It lives inside a
fork of the system, `Maltavius/twodsix-foundryvtt`, on the branch **`experiment/ledger-module`**. The first attempt,
the ledger built into the system (`feature/finance-ledger`), is parked, not dead: see BACKLOG.md.

- Works with twodsix 7.7.0 or later (see `module.json` for the version it was last verified with).
- Never edit the system's own files for the module. Everything is done from the module (sheet subclass, hooks, flags).
- Do not commit anything outside `modules/twodsix-ledger/` on this branch except when merging upstream twodsix.
- This repo is public. Never put rules text from Mongoose (for example the character creation rules used by the chargen
  module, which lives in its own private repo) in it. If something like that gets in, it has to be removed from the
  history, not just in a new commit, and that needs Mårten's OK. It happened once (`72c10bc`).

## The user

Mårten (GitHub: Maltavius) runs the game and tests in his own Foundry.

- Answer in **Swedish**, also when he writes or pastes English.
- Fedora and Bash only. Never give Windows instructions.
- Text for Discord or GitHub goes inside a code block (an outer fence of four backticks around a ```md block, `-` for
  bullets) so that the raw markdown copies correctly.
- Do not change things he has said to wait with. For review-style tasks, get an explicit OK for each item.
- Show a sketch before larger changes to the sheet, and ask when something is ambiguous, so that you agree before you
  write code.
- If he interrupts while you are carrying out a plan, finish the plan first (unless he says stop, pause or cancel), and
  add what he interrupted with to `BACKLOG.md` as something to do after the current job.
- Tests run locally. Do not add GitHub Actions for tests or CI. (The tag-triggered release workflow is the only one used.)
- The sandbox cannot push tags or create releases (403). He tags on his own machine.
- Commit messages end with the attribution lines the session gives. After pushing, run
  `git update-ref refs/remotes/origin/experiment/ledger-module HEAD`, or the stop hook complains about unpushed commits.

## Layout

```
module.json          manifest (version, download URL, compatibility)
scripts/main.js      hooks: ready, preUpdateActor, createActor, updateActor, one-time migrations
scripts/store.js     everything that reads or writes actor data (flags, balances, loans, recurring, chargen import)
scripts/ledger.js    pure logic: transactions, balances, adjustments
scripts/loans.js, recurring.js, recurringView.js, financeView.js   pure logic and view data
scripts/financeText.js   pure helpers for the finance text fields (system.finances.*)
scripts/chargenImport.js pure logic for importing money from the MgT2e chargen module
scripts/sheet.js, financeTab.js, inventoryTab.js, inventory.js   the sheet (ApplicationV2)
scripts/settings.js, tidyFinance.js   settings and the "Tidy finance texts" menu
templates/           actor-finances.hbs, actor-items.hbs (a copy of the system's), settings.hbs
lang/en.json, sv.json   every visible text; both files must have the same keys (tests/i18n.test.js)
tests/               vitest, one file per script that has logic
dev/                 ledger-switch.sh, system-switch.sh, RELEASING.md
```

The sheet is a subclass of the system's `TwodsixTravellerSheet`, found in Foundry's sheet registry. The system includes
each tab as a partial by a fixed path; `sheet.js` registers a small wrapper under that path (`{{#if finance}}` and
`{{#if inventory}}`) that shows the module's template when the context has the module's data, and the system's own
template otherwise (another sheet, or the Inventory tab turned off).

Keep the pure logic free of Foundry globals so it can be unit tested in Node. `store.js` and the sheet files are the
only places that touch `game`, `actor` and `foundry`.

## Data model (all on the actor)

- Cash: `system.financeValues.cash` (the system's number). Digital: `flags.twodsix-ledger.digital`. Extra accounts:
  `flags.twodsix-ledger.accounts.<key>`.
- History: `flags.twodsix-ledger.transactions`, an array, oldest first.
- Loans: `flags.twodsix-ledger.loans`. If it was never saved, `getLoans` builds one loan from `financeValues.debt`.
  The sheet's Debt number is kept equal to the sum of the loans.
- Recurring items: `flags.twodsix-ledger.recurring` (groups pension, living, ship). If never saved, they are built from
  the sheet's Pension, Living costs and Ship payments texts. Opening the tab writes nothing.
- The system keeps each amount twice: text `system.finances.<field>` and number `system.financeValues.<field>`.
- Writes from the module pass the update option `{twodsixLedger: true}` so `recordLedgerAdjustments` does not add an
  "adjustment" entry. A balance changed any other way (typing in a field, a macro, another module) gets one.
- The per-player settings (Improved Inventory tab, Automatically expand weapons, Portrait keeps its aspect ratio, Number
  format) have `scope: "client"`: they are stored per browser, not per user account.
- Read other modules' flags with `actor.flags?.[id]`, not `getFlag`, which throws for a module that is not active.
- The chargen import marker is `flags.twodsix-ledger.chargenImported`. The chargen flag
  (`flags.twodsix-chargen-mgt2e.finances`) is read only and never changed or removed. Imported history has no date on
  purpose. Only one client imports (GM, else the online owner with the lowest id). No dependency on the chargen module.

## Things that have bitten us

- **Finance text and spaces.** Before twodsix 7.7.2 the system read `27 150` as 27 with the units `150` and added a
  group of digits at every change. On 7.7.0 and 7.7.1 the module writes the text itself after every change
  (`keepFinanceTextClean`, `formatFinanceText`); from 7.7.2 it leaves it to the system (`systemHandlesFinanceText`).
  Do not remove the old path while 7.7.0 and 7.7.1 are supported.
- **Hook order.** The system's `_preUpdate` runs before `preUpdateActor` hooks, so the module sees the system's rewrite.
- **Settings menus** must be an ApplicationV2 or FormApplication subclass, or the button does not appear.
- **Encumbrance** statuses are recalculated only on item or STR changes, not when the setting is switched on. That is
  twodsix behaviour, not the module's.
- **Magazines are stacks.** A magazine is one consumable item: `quantity` is the number of magazines (the loaded one
  included) and `currentCount/max` is one of them; the rest of the stack is full. Two part-used magazines can never
  share a stack, the system's Reload depends on one count per stack.
- **The system's Reload** puts a part-used magazine aside as a new item without linking it to the weapon. The module
  links it (`refillWithLink`) and finds such magazines put aside earlier by name, subtype and size
  (`matchingUnlinked`).
- **Fire modes** are a choice per attack. Nothing is stored on the weapon; the last mode used is marked only in the
  browser until the page is reloaded.
- **Inventory layout.** Each list is one CSS grid with subgrid rows. Widths are measured after rendering
  (`layoutSections` in `inventoryTab.js`): an empty list takes its name column from the list above, and a list whose
  name column gets narrower than 8em leaves out TL and Qty on its own. A hidden tab has no widths, so it is measured
  again when it is shown (ResizeObserver).
- **Testing the system.** Foundry reads `Data/systems/twodsix`, not the checkout. Use `dev/system-switch.sh`
  (`build`, `dist`, `installed`, `status`) and close Foundry when switching.

## Working

- Installing dependencies in the sandbox: `pnpm install --frozen-lockfile` fails because `foundry-vtt-types` is fetched
  from GitHub and refused (403). Remove that line from `package.json`, run `pnpm install --no-frozen-lockfile`, then
  `git checkout package.json pnpm-lock.yaml`. Tests and lint do not need the package.
- Before every commit: `npx vitest run` and `npx eslint modules/twodsix-ledger` from the repo root must be clean.
  New logic gets a test in `tests/`.
- Test in a real Foundry with `dev/ledger-switch.sh local` (links the module folder; reload with F5), `github` to go
  back, `status` to see which is active. Hooks and sheet code are not covered by unit tests.
- Every visible text goes in both `lang/en.json` and `lang/sv.json`.
- Changes go in `CHANGELOG.md` under `## Unreleased`; the manual (`MANUAL.md`) is updated with them, not at release time.
- The Inventory template is a copy of the system's `actor-items.hbs`. When twodsix changes its template, compare and
  carry the change over (the differences are listed at the top of the file).
- Upstream issues and PRs to twodsix: draft them in English, in a code block, and mention that AI was used if
  contributing code (the project has an AI policy).

## Decided against

Do not propose these again unless Mårten brings them up.

- Ammunition mass from the rulebook's rules of thumb (a share of the weapon's mass): too complicated, and not every
  group uses the rule. Magazines keep the weight they have, which is usually 0.
- Part-used magazines sharing a stack (see "Magazines are stacks").
- Cards for equipped items and colour coding per item type are set aside, not rejected: see BACKLOG.md.

## Releasing

Follow `dev/RELEASING.md` in order. In short: test in Foundry, vitest and eslint clean, rename `## Unreleased` in the
changelog, update `MANUAL.md` including the line `**Applies to version: <version>**`, set `version` and the `download`
URL in `module.json`, push, then tag `ledger-v<version>` on that commit. The tag runs
`.github/workflows/ledger-module-release.yml`, which stops if the changelog, manual or module.json do not match.
