# agentic-moment / site — the compare-lab surface

The publishing half of the agentic-moment pen: the **compare lab** (pinned
trio-compare fixtures + derived index). The field-narrative `report/` tree
named in earlier revisions is **empty at extraction** (2026-12-14) and is not
part of this repo's content until it is repopulated pen-side.

Extracted 2026-12-14 from the `agentic-moment` pen into its own private repo
(`toxicwind/site`), boundary-only `git init` in place — paths unchanged.
Pen repo: `toxicwind/agentic-moment`. (An earlier README revision pointed at
`toxicwind/agentic-moment-2026` / GitHub Pages; that is not this repo.)

## Layout (actual, verified 2026-12-14)

```
site/
├── compare/
│   ├── index.html           # derived index (regen-compare-index.mjs)
│   ├── compare-engine-vendor-vs-canonical.html
│   ├── log-helper-datadog-vs-oss.html
│   ├── model-catalog-openrouter-vs-rhodochrosite.html
│   ├── typo-audit.html
│   ├── PLAN-typo-audit.md   # typo-audit programme of record
│   └── fixtures/            # pinned real trio runs (JSON)
│       ├── android-mcp-compare.json
│       ├── compare-engine-vendor-vs-canonical.json
│       ├── llm-forward-fluxling-lineage-2026-11-08.json
│       ├── log-helper-datadog-vs-oss.json
│       ├── model-catalog-openrouter-vs-rhodochrosite.json
│       └── typo-audit.json
├── regen-compare-index.mjs  # regenerates compare/index.html
├── chaos-master-prompt.md   # chaos-forward autonomous engineer prompt
├── report/                  # empty at extraction (see above)
└── BUILD.bazel / MODULE.bazel / .bazelrc / .bazelversion
                             # fleet scaffold (filegroup glob over **)
LICENSE                      # MIT
```

Not present (earlier README revisions claimed these; they do not exist in
this tree): `report/index.html` and the other report pages,
`compare/compare.html`, `compare/compare-engine.js`,
`compare/android-mcp-compare.html` (fixture JSON present, HTML absent —
the regen script's existence guard omits it from the index until rendered),
`compare/model-catalog-openrouter-vs-mimetite.html` (renamed:
`-vs-rhodochrosite`).

## Rules

- **Fixtures are pinned real runs.** Regenerate via the trio compare engine
  (`compare` in `/home/toxic/pens/geode/product/trio`); never hand-write.
- **The index is derived, never hand-edited.** Run
  `bun regen-compare-index.mjs` (or `node regen-compare-index.mjs`).
  It reads the moments ledger at `../audit/moments/index.jsonl` — a pen
  sibling outside this repo after extraction; when absent it emits a
  "moments ledger unavailable" row instead of failing.
- Known dangling reference: the generated index links `compare.html`
  ("interactive lab"), which is not in this tree. Fix pen-side or drop the
  link on next regen; flagged here rather than silently carried.
