# Onboarding Guide

Welcome—read this file first, then skim `Code Style Guidelines.md`.

## Project Purpose

Library converting Quill Delta insert operations to HTML with correct list nesting, block grouping, tables, custom blots, and option-driven formatting.

## Core Pipeline

1. Normalize raw ops (`InsertOpDenormalizer`, `InsertOpsConverter`) -> `DeltaInsertOp` instances with helpers.
2. Group (`Grouper`, `TableGrouper`, `ListNester`) into structural units (inline, block, list, table, custom blot, video).
3. Render (`QuillDeltaToHtmlConverter` -> `OpToHtmlConverter`) producing HTML; callbacks allow overrides.

## Extensibility

- Custom blots: provide renderer via `renderCustomWith`; add `renderAsBlock: true` to attributes for block context.
- Tag/attr/class/style customization: via `customTag`, `customTagAttributes`, `customCssClasses`, `customCssStyles` option callbacks.
- Hooks: `beforeRender` / `afterRender` for group-wise override & post-processing.

## Options Highlights

Multi-line merging toggles: `multiLineBlockquote`, `multiLineHeader`, `multiLineCodeblock`, `multiLineParagraph`, `multiLineCustomBlock`.
Inline styling: `inlineStyles` boolean/object; default classes (`classPrefix`) otherwise.
Link handling: `linkRel`, `linkTarget`, per-op overrides, `urlSanitizer`.

## Tables

Rows identified by `table` attribute value; cells assembled row-major; each `<td>` carries `data-row`.

## Code Style Essentials

- ES5 target, CommonJS out, strict TS.
- Tests mirror structure; use array `join('')` for expected HTML.
- Keep grouping helpers pure; avoid side effects besides controlled attribute normalization.

## Development Workflow

- Add/modify feature: write tests first (`test/...`), run `npm test`.
- Build: `npm run build` (emits `dist/commonjs` + browser bundle).
- Coverage: `npm run coveragehtml`.

## When Adding Formats / Attributes

1. Add helper predicate on `DeltaInsertOp` if needed.
2. Adjust grouping (list/table/custom) only if structural.
3. Extend `OpToHtmlConverter` for inline rendering.
4. Add tests: new attribute alone + interaction with existing ones + multi-line toggle scenario.

## Common Pitfalls

- Forgetting to reset indent on nested list items (see `_renderListItem`).
- Merging behavior changed without toggling related `multiLine*` tests.
- Custom blot renderer returning empty string -> produces gaps; ensure fallback or tests updated.
- Table grouping relies on contiguous ops order; reordering breaks output.

## Quick Example

```ts
const ops = [
  { insert: 'Hello' }, { insert: '\n', attributes: { header: 1 } }
];
const conv = new QuillDeltaToHtmlConverter(ops, {});
console.log(conv.convert()); // <h1>Hello</h1>
```

## Getting Help

Check existing similar test; mirror its pattern. Avoid adding new dev deps. Keep PRs minimal, focused.
