---
verified: "4a49fe506cb41cd52f86e9c6a617f5bde0205453"
covers: "crates/**"
---

# Architecture

**What this document is.** How deckmill turns a text request into a slide image,
written for someone who wants to know why it looks the way it does and what it
takes to run, rather than someone about to read the rendering engine.

CLI plus an MCP server. In: a slide request. Out: PNG images. No browser
anywhere in the pipeline.

---

## The one sentence

Deckmill writes a slide's layout, text and colour rules as code, then renders
that code to an image directly, so the same request gives the same slide every
time and nothing depends on a browser being installed.

---

## Why no browser

This is the decision everything else follows from, so it is first.

The normal way to turn a slide into an image is to open it in a browser and take
a screenshot. That works, and it costs three things: the browser has to be
installed, the run is slow enough to matter when you are producing a carousel,
and the output can differ between two machines because fonts and rendering
depend on what the machine happens to have.

Deckmill renders from its own engine instead. The consequence is that the output
is a function of the code, not of the environment: the same slide on the same
code gives the same image on any machine, and the pipeline runs on a server with
no display, no browser, and nothing to install.

---

## The path a request takes

```
 a slide request
      |
      v
  design_system ....... the rules: colour, type scale, spacing, what a layout may do
      |
      v
  layouts ............. where each block sits, sized to the slide
      |
      v
  slides .............. the slide itself, from the registry
      |
      v
  blocks, components,
  dataviz, effects,
  archetypes .......... the pieces a slide is made of
      |
      v
  styling ............. the rules applied, in order
      |
      v
  export ............... the PNG, written
```

Read it downward: the design system decides what is allowed, the layout decides
where it goes, the pieces fill it in, styling makes it specific, and export is
the only part that knows an image is coming out.

---

## The parts

| Part | What it owns |
|---|---|
| `design_system` | The rules. Colour, type, spacing, what each layout may contain. |
| `slide_registry` | Every slide type that exists, including the ones that have been removed, each removed entry naming its replacement. |
| `layouts` | How a slide's blocks are arranged, and how they scale to the target size. |
| `slides` | A slide, assembled. |
| `blocks`, `components` | The pieces a slide is built from. |
| `archetypes` | The whole-slide patterns: what kind of slide this is. |
| `dataviz` | Charts and graphs, drawn as part of the slide rather than an image dropped in. |
| `effects` | Gradients, shadows, the treatments that make a slide look designed. |
| `styling` | Applying the design rules in a fixed order. |
| `export` | Writing the PNG. The only part that knows about images. |
| `validate` | Checking a slide against the rules before it renders. |
| `overflow_model` | What happens when text is longer than the space for it. |
| `platforms` | The output sizes each platform wants. |
| `font_vendor` | Where fonts come from, so the same fonts render on every machine. |
| `stock` | Stock assets, when a slide needs one. |
| `mcp_server` | The tool surface an AI agent drives. |

---

## The registry, and why removed entries stay

The registry holds every slide type, and slide types that have been superseded
stay in it marked as removed, each naming the thing that replaced it.

That is deliberate, and it is the difference between a system that records its
own history and one that quietly rewrites it. A reader can see that a type was
retired and what took its place, instead of finding a gap and guessing. It also
means an old request that names a removed type gets a message naming the
replacement, not a silent failure.

---

## Fonts are the other half of reproducibility

Rendering the same image on every machine depends on the same fonts being
present on every machine. `font_vendor` is how that is guaranteed, and it is a
load-bearing part rather than a detail: without it, a carousel produced on one
machine would not match the same carousel produced on another, and the whole
reproducibility claim would collapse into a claim about a specific laptop.

---

## What this is not

- **Not a general HTML renderer.** It renders slides. The constraint is the
  point, because a slide has rules a webpage does not.
- **Not a design tool.** It applies rules; it does not help you choose them. The
  rules live in the design guide, and changing them is a code change.
- **Not complete for every slide type.** The registry distinguishes live from
  removed entries, and that distinction is the honest statement of coverage.
