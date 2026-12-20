# Contributing to ARA 2715 — Tracker · Reptiles

Thank you for helping improve this local-first, trilingual (EN/PT/ES) reptile-tracking agent.

## Principles
- **Local-first:** no accounts, servers, analytics, or network calls for core use. Notes stay in the browser; exports are explicit user actions.
- **Wildlife first:** never encourage handling, cornering, digging out, or relocating reptiles, and never publish precise locations of rare, venomous, or collected species.
- **Evidence over identity:** keep observed signs (tracks, sheds, scat, basking sites) separate from inferred species, with confidence levels.
- **i18n parity:** every user-facing string, README section, guide heading, and scenario summary must exist in English, Portuguese (PT-BR), and Spanish (ES) with equivalent meaning. Do not ship a feature in one language only.

## Development
1. Clone the repository and open `index.html` in a modern browser, or serve the folder statically.
2. Make focused changes; keep the single-file app dependency-free.
3. Update `README.md`, `README.pt-BR.md`, and `README.es.md` together when behaviour changes.
4. Add or update examples in `examples/scenarios.md` and guidance in `docs/guide.md` when workflows change.

## Tests
Run the test suite before opening a pull request:

```sh
node tests/run.mjs
```

CI runs the same command on every push and pull request. Tests check required files, trilingual parity markers, the banner, and key content. If you add a file or language string, extend the tests accordingly.

## Pull requests
- Describe the change, the reptile-tracking use case, and how you tested it.
- Note any i18n strings added and confirm EN/PT/ES parity.
- Keep commits small and messages imperative (e.g. `Add shed-skin confidence prompt`).
- Do not commit personal field locations, photos with sensitive geotags, or browser-storage exports.

## Reporting issues
Include browser/version, language selected, steps to reproduce, and expected vs. actual behaviour. For identification content, cite a reputable field guide or herpetology source.
