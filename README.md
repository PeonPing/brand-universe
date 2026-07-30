# PeonPing Brand Universe

**PeonPing's Agentic Brand Universe — the cartridge.** A portable,
version-controlled brand canon (characters, settings, motifs, rules) plus its
blessed golden assets, in a typed git repo. This is what an *Agentic Brand OS*
runtime loads to generate on-brand PeonPing deliverables (social posts,
announcements, sound-pack art, merch, memes) that stay consistent across every
render.

> Stop babysitting your terminal. Employ a Peon today.

- **Live product:** [peonping.com](https://peonping.com) · [github.com/PeonPing](https://github.com/PeonPing)
- **The standard:** [agenticbranduniverse.com](https://agenticbranduniverse.com)
- **The framework it conforms to:** the Agentic Story spec, [agenticstory.wiki](https://agenticstory.wiki) (schema **v0.4.1**)

---

## Cartridge vs. OS

An **Agentic Brand Universe** is the **cartridge**: the typed, git-versioned
brand canon plus golden assets. An **Agentic Brand OS** is the **runtime** that
loads a cartridge and generates deliverables. This repo is PeonPing's cartridge.
It ships **data, not pipeline code** — the generation skills are the generic
Agentic Story / brand-OS skills, parameterized by this universe's `identity`
block and canon.

## What's inside

```
universe/
  universe.json              # spec provenance + the identity block (mark, palette, voice terms, register)
  brand-os/
    VOICE.md                 # how PeonPing sounds (playful, gamer, Warcraft-nostalgic, honest about $PEON)
    BRAND-RULES.md           # how PeonPing looks (the Peon, the tavern, the mark, palette, co-branding)
  canon/
    entities/                # the Peon, the tavern, the mark, $PEON, the sound-notification motif, the Horde
    relations/               # the typed canon graph (appears-in, derived-from, crossover-with)
    craft/                   # register-rules + the "employ-a-peon" spine (enforceable brand laws)
    scripts/assert.sh        # the load-bearing PRE-RENDER GATE
  stories/                   # employ-a-peon (full), for-the-horde (stub)
  reference/                 # locked reference art per entity (self-contained)
  goldens/                   # blessed hero assets + provenance recipes
```

### Canon seeded

| Kind | Id | Note |
|---|---|---|
| character | `the-peon` | the muscular green orc mascot (locked; golden refs resolve) |
| setting | `the-tavern` | the Warcraft orc tavern (**deliberately unlocked** → gate refuses; see below) |
| motif | `peon-mark` | the orc-face logo / closing ornament |
| motif | `peon-token` | **$PEON**, the community token (framed honestly, DYOR) |
| motif | `sound-notification` | the voice-line + banner motif (mapped to CESP categories) |
| group | `the-horde` | the community, rendered as the Horde |
| story | `employ-a-peon` | the hero narrative (silent terminal → "Work complete!") |
| story | `for-the-horde` | milestone / community rally (stub) |

## The load-bearing gate

References are **load-bearing**: a renderer must call the gate before drawing any
unit, and the build fails loudly if a required asset is missing or a setting is
not locked. That refusal is the feature.

```bash
# from the repo root
universe/canon/scripts/assert.sh validate
universe/canon/scripts/assert.sh spread --characters the-peon                 # OK — the Peon's refs resolve
universe/canon/scripts/assert.sh spread --characters the-peon --location the-tavern  # REFUSES — tavern unlocked
universe/canon/scripts/assert.sh story employ-a-peon                          # REFUSES — story is located in the tavern
```

`the-tavern` is intentionally shipped **unlocked**: we have mood/dressing
descriptors and references, but no clean empty-plate turnaround or blueprint yet,
so the gate correctly refuses to render a spread there until those plates exist
and its `status` flips to `locked`. To lock it, produce an empty tavern
turnaround + per-angle empty plates + a blueprint under
`universe/reference/the-tavern/`, fill the contract fields, and set
`status: "locked"`.

## Validation

```bash
python3 -m agenticstory.cli validate universe/     # from the agenticstory engine dir, or:
universe/canon/scripts/assert.sh validate          # → validate [peonping]: OK
```

The gate resolves the engine at
`~/Documents/github-repos/agentic-brand-universe/engine`; override with
`AGENTICSTORY_ENGINE` if it moves.

## Generating on-brand assets

Read `universe/brand-os/VOICE.md` and `universe/brand-os/BRAND-RULES.md` first.
New mascot art is produced in image-**EDIT** mode over a golden (never text-only)
via the `garysheng-peon-ping-mascot-image` skill, after the gate passes. See
`universe/goldens/README.md` for the recipe.

## Homage & disclaimers

PeonPing is a **fan-made homage** to the Warcraft III Orc Peon (Blizzard); no
official affiliation or endorsement. **$PEON** is a community-created token
(DYOR / for fun); nothing here is financial advice or an offer.

## License

MIT for the canon, code, and prose in this repo (see `LICENSE`). Golden and
reference images are PeonPing brand assets; the Warcraft/Peon likeness is
Blizzard's and used here as homage.
