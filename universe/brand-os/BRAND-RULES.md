# PeonPing Brand Rules — visual identity

*The non-negotiables for how PeonPing looks. `VOICE.md` governs how we sound;
this governs the character, the mark, the world, and co-branding. Read it before
generating any visual asset. A human can read the same file and hold the line.*

Last updated: 2026-07-19

---

## The character (the Peon)

The Peon is the brand. See `canon/entities/the-peon.json` for the locked record.

- A **muscular green Warcraft-style orc**: green skin, heavy brow, amber eyes,
  pointed ears, two protruding lower fangs.
- **Spiked red-brown leather armor with metal studs**, red pauldrons with silver
  spikes, brown leather belt and wrist guards.
- **Fierce-but-celebratory.** He is a hard worker who loves the job, never a
  villain and never a threat to the viewer. (Craft rule: *joy, not menace*.)
- Painted fantasy-illustration finish, warm tavern firelight. Not photoreal, not
  anime, not flat vector, not cutesy chibi, not grimdark horror.

## The world (the tavern)

The Peon lives in a **Warcraft-style orc tavern**: rough timber walls, a stone
fireplace, barrels, candles and lanterns, skull mounts (some with ember eyes),
fur pelts, a heavy work-table, sometimes a distant volcano through the window.
Warm amber firelight is the key light. See `canon/entities/the-tavern.json`.

## The mark

- The **peon-mark** (a cropped green orc face) is the logo: favicon, app/dock
  icon, closing ornament. Use the **real icon file** (`reference/peon-mark/`),
  never a freehand redraw.

## Palette

| Token | Hex | Use |
|---|---|---|
| Orc green | `#5a9e2f` | the Peon's skin |
| Orc green deep | `#3f7a1f` | shadow / muscle |
| Horde red | `#b1281f` | armor, banners |
| Leather brown | `#6b3f22` | belts, wrist guards, timber |
| Steel stud | `#b9c0c6` | spikes, metal studs |
| Ember gold | `#ffab01` | firelight, gold lettering, treasure, brand accent |
| Tavern night | `#1c1207` | backgrounds, shadow |
| Bone white | `#e8ddc7` | skulls, banner text ground |

`#ffab01` is the shipped brand accent (the Claude-Code badge gold on the repos).

## The cardinal rule: consistency comes from the reference, not the words

**Never generate the Peon or the logo from a text-only prompt.** Character drift
is the #1 defect. Always work in image-**EDIT** mode over a blessed golden
(`goldens/`), instructing the model to *keep the exact same orc, art style, pose,
and Warcraft tavern background* and change only the occasion/props/text. This is
encoded as craft rule `edit-over-generate` and is exactly why the framework makes
references load-bearing. The `garysheng-peon-ping-mascot-image` skill is the
blessed generator.

## Logos and co-branding

When celebrating an integration (a new IDE, a partner), name it in **words** and
nod to its **color** as an accent. Prefer not to fuse another company's official
logo into the mark. One asset carries one hero: the Peon.

## $PEON (the token)

$PEON is a **community token** on Base (`0xf4bA744229aFB64E2571eef89AaceC2F524e8bA3`).
Community-created, DYOR / for fun; PeonPing receives transaction fees that help
fund development. In art it reads as **orc treasure** (gold coins, a crest, a
hoard). **Never** imply an investment, a return, a price move, or an official
offering. See craft rule `token-honest` and `canon/entities/peon-token.json`.

## The homage

PeonPing is a **fan-made homage** to the Warcraft III Orc Peon (Blizzard). Wear
it proudly; never claim an official partnership or endorsement.

## Approval (goldens)

An asset is not **golden** until a human blesses it. Agent output is a
*candidate*; a blessed hero asset lives in `goldens/` with a provenance recipe.
See `goldens/README.md`.
