# Code Style Guidelines

- TypeScript target ES5 (`tsconfig.json`); no newer syntax in emitted JS path-critical code.
- Strict compiler flags enforced: fix all `noImplicitAny`, `strictNullChecks`, unused locals/params before commit.
- Use `export` only from public barrel `src/main.ts`; internal modules import relatively.
- Keep functions small & pure; helpers go under `src/helpers/`.
- Favor simple objects over classes except for core pipeline entities (`DeltaInsertOp`, converters, groupers).
- Maintain naming: `PascalCase` for classes, `camelCase` for functions/variables, ALL_CAPS only for simple constants.
- Avoid mutation of input arrays; return new arrays (see `InsertOpsConverter.convert`).
- Preserve ordering of ops; never sort unless explicitly required.
- Tests: mirror source file name and relative path (`src/grouper/TableGrouper.ts` -> `test/grouper/TableGrouper.test.ts`).
- Use array joins for expected HTML in tests: build with `[parts].join('')` to keep diff clarity.
- HTML generation: centralize tag building via `funcs-html.ts` (`makeStartTag`, `makeEndTag`, `encodeHtml`). Don't replicate tag string literals when helpers exist.
- Conditional callbacks: guard with `typeof fn === 'function'` exactly as in existing code.
- Options objects merged with `obj.assign` (polyfill util) not spread operator for ES5 compatibility.
- Keep public option interfaces additive; do not remove existing fields—mark deprecated in comments if needed.
- Embed detection and attribute checks use intent helpers on `DeltaInsertOp` (e.g., `isCustomEmbed`, `isJustNewline`). Follow existing pattern before adding new type checks.
- Keep whitespace & newline handling consistent: treat last solitary newline in inline groups as trim (see `_renderInlines`).
- Tables: maintain row identity via `data-row` attr; modifications must keep existing tests green.
- Do not introduce external deps beyond lightweight, currently only `lodash.isequal`.
