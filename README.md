# Cognitive Blueprint

> **Version 1.0.0.** This is a generic, anonymized template. It is **not a validated psychological assessment.** It doesn't diagnose, score, rank or predict anyone, and it should never be used to.

## What it is

A **Blueprint** is a person-owned, portable record of how someone thinks, learns, creates and aspires. It isn't a résumé or an IQ test. It's *longitudinal*: it grows over time and can hold what a person returns to, how they handle setbacks, and what they build unprompted. It keeps **what they've demonstrated** separate from **what's merely inferred**, and keeps a **wish** separate from a **promise**.

The governing rule is six words:

> **Models are replaceable. Context is sovereign.**

Swap your AI whenever you like. The record stays yours.

This template turns that idea into three practical pieces:

| Piece | What it does |
|---|---|
| `SKILL.md` | Plain-language instructions an AI assistant follows to load, respect and (with permission) update a Blueprint. |
| `schema/blueprint.schema.json` | A JSON Schema for a portable record that any tool can read and validate. |
| `PRIVACY.md` | The privacy design that makes the other two safe to use. |

## Who it's for
- **Individuals** who want their AI to know them over time without handing their inner life to a platform.
- **Educators, mentors and program designers** who want a consent-first way to match people with opportunities.
- **Tool builders** who want a boring, portable format to build against.

## How to use it

New here? The [setup guide](docs/setup-flow.html) walks through the whole flow step by step ([preview image](docs/setup-flow-preview.png)). There's also a Cognitive Blueprint page on [matthanbird.com](https://matthanbird.com).

### As an AI skill / plugin
1. Copy `SKILL.md` into whatever instruction mechanism your AI tool supports (a skill folder, custom instructions, a system prompt, or a project file). It's written to be tool-agnostic.
2. Copy `examples/` persona JSON, replace the content with your own, and keep the file somewhere you control.
3. At the start of a session, hand the AI the JSON and say what you're allowing. The skill tells it to ask before using or changing anything the consent block doesn't cover.
4. When the AI proposes an update, you approve or reject it. Approved changes bump `record.revision` and add to the `audit_log`.

### Validate a record
```bash
pip install jsonschema
python -c "import json,jsonschema; jsonschema.validate(json.load(open('my-blueprint.json')), json.load(open('schema/blueprint.schema.json')))"
```

### Start small
You only need `schema_version`, `record`, `owner`, `consent`, `capabilities` and `aspirations`. Everything else (working style, ecological context, review, audit log) is optional. Starting with five honest entries beats fifty guessed ones.

## What's in the record (summary)

- **consent**: who may use what, for what purpose, until when. Default is none.
- **capabilities**: each marked *demonstrated*, *inferred* or *self-reported*, with evidence or an inference basis.
- **aspirations**: each marked *aspiration* (a wish) or *commitment* (a promise with a review date).
- **working_style**: optional, owner-reviewed notes on how you learn, create and decide. No diagnostic labels.
- **collaboration_protocol**: how you want AI to behave: witness role, write policy, topics never to infer.
- **ecological_context** *(optional, person-controlled)*: a map of the person inside their relationships.
- **provenance** on every entry: where it came from and whether the owner approved it.
- **versioning**: schema version, record revision and changelog.
- **review** and **audit_log**.

## The framing, stated honestly

Two ideas sit underneath the design. Both are **metaphors used to shape a design, not established science.**

- **Holographic metaphor.** Karl Pribram proposed, building on Karl Lashley's lesion experiments, that memory may be stored in distributed, interference-like patterns, the way each fragment of a hologram holds a blurrier version of the whole image ([holonomic brain theory](https://en.wikipedia.org/wiki/Holonomic_brain_theory)). The literal hologram model **isn't accepted neuroscience.** Distributed representations, associative memory and pattern completion are mainstream. Used as a metaphor, it says that fragments of a life (what someone builds, returns to, writes) each carry a partial picture of the whole person.
- **Ecological metaphor.** Urie Bronfenbrenner's [ecological systems theory](https://en.wikipedia.org/wiki/Ecological_systems_theory) says no mind is isolated: family, work, community, culture and time all shape a person. That's why the optional `ecological_context` section maps a person *inside* their relationships rather than scoring a lone mind.

**The catch, and why privacy is the core design:** if fragments can hint at the whole person, a Blueprint is most dangerous exactly where it's most powerful. So the record maps only what the owner chooses to share and never reconstructs a person from leftovers. See `PRIVACY.md`.

## Non-negotiables

1. You own your Blueprint.
2. Nobody is obliged to make their inner life legible.
3. Questions travel to your device instead of your records traveling to a server.
4. Every introduction needs a yes.
5. No assessment fixes your future.
6. No single institution holds unchecked power.
7. Taking the money never buys a claim on your life.

## Governance

The intent is for this to be an **independent, person-owned standard**, not something any company, institution, funder or sponsor controls. No organization should own the format or anyone's record. If a community forms around it, changes should be proposed in the open, with a public changelog and room for dissent. Anyone should be free to implement it, fork it, or ignore it.

## License

Cognitive Blueprint is **source-available**.

- **Personal, academic and nonprofit use** is free under the [PolyForm Noncommercial License 1.0.0](LICENSE).
- **Commercial use**, including use inside a company, team or paid service, requires a separate commercial license from Matthan Bird. Team and enterprise options are in development. See [COMMERCIAL.md](COMMERCIAL.md), and get in touch through [https://matthanbird.com](https://matthanbird.com).

Copyright (c) 2026 Matthan Bird ([https://matthanbird.com](https://matthanbird.com)).

## Disclaimer

**This is not a validated psychological assessment.** It isn't a clinical, hiring, admissions, lending or insurance tool. Entries are self-described or labeled as inferences, and may be wrong. Nothing here is medical, legal or financial advice. The example personas are **fictional**.

## Files

```
README.md
SKILL.md
PRIVACY.md
LICENSE                                     PolyForm Noncommercial 1.0.0
COMMERCIAL.md                               commercial licensing
schema/blueprint.schema.json
docs/
  setup-flow.html                           setup guide
  setup-flow-preview.png                    screenshot of the setup guide
examples/
  persona-a-maya-okonkwo-reyes.json / .md    (fictional)
  persona-b-theo-lindqvist.json / .yaml      (fictional)
```
