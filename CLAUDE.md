# object-path-plus — repo card

> A map, not a manual. Keep it ~1 screen; point to detail, don't inline it.

## What it is
A frozen fork/superset of the `object-path` npm library that adds `+` concatenation, string literals, and dynamic `arr[index]` array lookups on top of dotted paths. Published to npm as `object-path-plus`; last changed 2023-11 and effectively frozen — do not modernize, just patch if a consumer forces it.

## serves
role: dotted-path resolve/validate/set with `+` concatenation and dynamic `[index]` lookups over plain JS objects
referenced-by: [app, rule-utils]

## Code map
- Public API (`resolve`, `validate`, `set`) -> src/index.js
- Tests -> spec/indexSpec.js

## Conventions
- Package manager: npm (`package-lock.json`; no `packageManager` field, no yarn — v1.3.1 was "deyarn").
- Test framework: AVA via `ava-spec`, `nyc` for coverage. Specs are `spec/**/*Spec.js`.
- Build: Babel (`es2015` preset) `src` -> `dist`; entrypoint is `dist/index.js`, `files: ["dist"]`.
- CI: Travis (`.travis.yml`, Node 8.9.3) running `npm run ci` = lint + build + test. No GitHub Actions, no Jenkinsfile.
- Publish: manual `npm publish`; `prepublishOnly` runs the build. No semantic-release/automation.
- Frozen: not `private` (publishable), but pre-2024 deps (babel 6, eslint 4, ava 0.22) and dead Travis CI. Treat as maintenance-only.

## Run / test
- `npm ci`
- `npm test` (AVA) — or `npm run report` for coverage
- `npm run build` (Babel src -> dist), `npm run lint` (eslint)

## Load the matching domain card
- Cross-cutting library — load the consuming capability's card, not a domain-* for this repo.
