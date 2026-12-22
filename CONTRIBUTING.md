# Contributing to Deckmill

Deckmill renders agent-authored slide JSON into deterministic PNG carousels —
HTML in, Blitz-rasterized PNGs out, no browser anywhere in the pipeline. Read
[`AGENTS.md`](AGENTS.md) first: it is the binding direction doc (4:5-first
composition, targeted fixes over redesigns, validators as product contract).

## Before you commit

```bash
cargo test                 # 229 tests across the workspace
cargo build --release      # the shipping binary
```

If your change touches slide rendering or layout, also regenerate the test
carousel (`python3 generate_gender_studies_carousel.py`) and eyeball the
exports under `dist/gender_studies_exports/` — HTML is evidence, not the fix.

## Where things live

| you want to… | edit |
|---|---|
| add/fix a slide type | `src/slides/` + the registry entry |
| change layout primitives | `src/components/` helpers — keep the 420×525 base contract |
| add an export aspect | the export pipeline + `CarouselSpec` canvas dims |
| add a validation rule | `src/validate.rs` — warnings must name a concrete fix |
| change tokens/themes | the design system module, never per-slide hardcodes |

## Conventions that will get a PR bounced

- **Preserve the 420×525 base composition.** Exports fit that composition into
  the target canvas; do not recompose per aspect ratio or scale every component
  to the final output — that path was evaluated and rejected (see AGENTS.md).
- **Validators are the contract.** A visual bug fix ships with a validator case
  for its failure class (clipping, overflow, constricted columns, misleading
  marks) when practical.
- **One CTA per deck**, and it is the final slide — `validate_design` enforces it.
- **Data-viz is pure render.** No charting libraries; SVG paths and flex divs,
  with 1D and nested-series inputs both supported.
- **Raw-string collections must render.** Multi-item components accept both
  `[{"title": …}]` objects and plain `["…"]` strings.

## Reporting bugs

Open an issue with the slide JSON (or a minimal repro), the target preset, and
the exported PNG. For render defects, say which validator should have caught it
— that is usually the real bug report.

## License

By contributing you agree your contributions are licensed under the project's
[MIT license](LICENSE).
