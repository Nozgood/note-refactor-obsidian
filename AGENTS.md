# AGENTS.md

Obsidian plugin "Note Refactor" (extract selection / split notes). Legacy codebase:
targets the old Obsidian ~v0.9.10 API, TypeScript 4.3, Rollup 2, ES5 CJS output.

## Commands (all broken entries are real — use the workarounds)

- `npm install && npm run build` — Rollup build; emits `main.js` **at the repo root**,
  not `dist/` (rollup.config.js `output.dir: './'`). `main.js` is gitignored; don't commit it.
- `npm run dev` — watch mode; also copies `main.js`, `manifest.json`, `styles.css` into
  `test-vault/.obsidian/plugins/note-refactor-obsidian` so you can load the plugin in a
  real Obsidian vault manually.
- `npm run test` / `npm run coverage` **do NOT exist** (no `test` script in package.json,
  though CI and the `coverage` script reference them — those are broken upstream).
  Run the Jest suite directly: `npx jest` (or `npx jest tests/foo.test.ts` for one file).
- `.vscode/launch.json` still says mocha — stale; ignore it.

## Tests

- Jest 29 via babel-jest using `babel.config.js` (`@babel/preset-typescript`); there is no
  jest config file. Tests live in `tests/*.test.ts` and import from `@jest/globals`.
- `moment-date-regex.test.ts` declares `// @jest-environment jsdom` in a docblock; other
  suites run in the default node environment.
- Date-dependent suites freeze time with `tests/mocks/date.ts` (`mockDate(...)` returns a
  reset callback; always call it in `afterAll`).
- `tests/files/test-note.md` is the shared fixture — `doc.test.ts` asserts exact character
  counts against it, so don't edit it casually.

## Architecture

- `src/main.ts` — plugin entrypoint: registers 8 commands (ids `app:extract-selection-*`
  and `app:split-note-*`) plus the settings tab. `ReplaceMode` = `'split' |
  'replace-selection' | 'replace-headings'`.
- `src/doc.ts` (`NRDoc`) — content assembly, heading splitting, template replacement.
- `src/file.ts` (`NRFile`) — filename sanitization and duplicate dedup.
- `src/obsidian-file.ts` (`ObsidianFile`) — file create/append, folder creation via
  `vault.adapter`.
- `src/placeholder.ts` / `src/moment-date-regex.ts` — `{{placeholder}}` and `{{date:...}}`
  replacement (moment).
- `src/note-modal.ts` / `src/modal-note-creation.ts` — filename prompt flows.

## Gotchas

- `obsidian` is `external` at build time and a runtime stub in tests: `Editor`, `Vault`,
  `FileManager` exist only inside Obsidian. Tests pass `undefined` for vault/fileManager —
  keep NRDoc mid-classes free of real Obsidian instance construction.
- `manifest.json` `css` points at `style.css` but the actual stylesheet is `styles.css`.
- Instructions in `CONTRIBUTING.md` apply: PRs must build and pass tests; the maintainer
  bumps the version — `release.yml` auto-publishes on a tag push (`x.y.z`, no `v` prefix).

## Agent skills

### Issue tracker

Issues and specs live as GitHub issues, operated via the `gh` CLI (`gh issue create`, `gh issue view`, …). See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical triage labels, each label string equal to its role name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: root `CONTEXT.md` plus `docs/adr/` for decisions. See `docs/agents/domain.md`.
