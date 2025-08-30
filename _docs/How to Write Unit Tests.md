# How to Write Unit Tests

## Tooling

- Mocha + `ts-node/register` for TS execution; assertions via Node `assert`.
- Coverage: `nyc` (run `npm test` for instrumentation, `npm run coveragehtml` for HTML report).

## Running Tests

- All tests: `npm test`.
- Coverage HTML: `npm run coveragehtml` -> open `coverage/index.html`.
- Narrow to a single file: temporarily add `.only` to `describe` or `it` (remember to remove).

## Writing Tests

- Mirror source tree & filename: `src/path/Foo.ts` -> `test/path/Foo.test.ts`.
- Import source via relative path (`../src/...`).
- Build expected HTML using arrays + `join('')`; avoid inline long strings.
- Cover: happy path, edge conditions (empty ops, single newline, option toggles), and integration through `QuillDeltaToHtmlConverter`.
- Prefer explicit equality over snapshot comparisons.
- For async converter tests, `await` `convert()` inside async `it`.
