# Goldens — blessed hero assets

A **golden** is a brand-blessed asset with a known provenance recipe. Agent
output is a *candidate* until a human blesses it; blessed heroes live here. These
are the canonical PeonPing images an Agentic Brand OS runtime can ship directly
or use as edit-references for new deliverables.

All goldens below are the brand's already-shipped, in-use hero art (see
provenance). New goldens should be produced in image-EDIT mode over one of these
(see `../brand-os/BRAND-RULES.md`, craft rule `edit-over-generate`).

| File | What it is | Provenance |
|---|---|---|
| `peon-work-complete-hero.png` | The Peon celebrating in the tavern, holding up a screen | Shipped mascot art, `peonping_x_bot_repos/assets/2026-02-13-20-40-00-peonping-mascot-community-love.png` |
| `for-the-horde.png` | The Horde behind the FOR THE HORDE! banner | Shipped milestone art, `peonping_x_bot_repos/assets/2026-02-14-peon-horde.png` |
| `peon-mark.png` | The peon-mark logo (orc face) | The shipped favicon/app icon, `peon-ping/docs/peon-icon.png` |

## Generation recipe (how to make a new golden)

1. Pick the nearest golden or `../reference/the-peon/` sheet as the edit base.
2. Use the `garysheng-peon-ping-mascot-image` skill (image-EDIT mode, never
   text-only): "keep the exact same muscular green orc, art style, pose, and
   Warcraft tavern background; change only [occasion / props / sign text]."
3. Run the pre-render gate first: `../canon/scripts/assert.sh spread --characters the-peon`.
4. Get a human bless, then drop the file here with a provenance row.
