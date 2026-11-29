# MAE COLOR SCHEMA

Adopted on the Commander's word, 2026-11-29: "adopt its our shema for colors".

The source of truth is the `:root` block in this site's pages. This file is the
written copy so a lane building anything MAE-branded does not re-eyeball a
screenshot or invent a near miss. **If the two ever disagree, the CSS wins and
this file is stale.** Check with a diff, never by trusting this heading.

## Dark, the default

| Token | Value | Use |
|---|---|---|
| `--color-bg` | `#0f0f0f` | page ground. Warm near-black, not pure black |
| `--color-surface` | `#1a1a1a` | cards, panels |
| `--color-surface-2` | `#222222` | a raised surface on top of a surface |
| `--color-border` | `#333333` | hairlines and dividers |
| `--color-text` | `#e8e6e2` | body text. Warm off-white, not `#fff` |
| `--color-text-muted` | `#9a9590` | secondary text, captions |
| `--color-text-faint` | `#5c5955` | labels, timestamps, the quietest tier |
| `--color-primary` | `#c45a3c` | terracotta. The one accent. Links, emphasis |
| `--color-primary-hover` | `#d46a4c` | hover |
| `--color-primary-active` | `#e07a5c` | pressed |
| `--color-primary-light` | `#2a1a14` | tinted fill behind primary content |
| `--color-primary-subtle` | `#1f1512` | the quietest tinted fill |
| `--color-primary-ghost` | `rgba(196, 90, 60, 0.1)` | wash, focus rings |
| `--color-gold` | `#d4a843` | the second accent. Used sparingly |
| `--color-gold-muted` | `rgba(212, 168, 67, 0.2)` | gold wash |

## Light

| Token | Value |
|---|---|
| `--color-bg` | `#f5f3f0` |
| `--color-surface` | `#ffffff` |
| `--color-surface-2` | `#edeae5` |
| `--color-border` | `#d5d0c8` |
| `--color-text` | `#1a1815` |
| `--color-text-muted` | `#6b6560` |
| `--color-text-faint` | `#a09a94` |
| `--color-primary` | `#b04a2c` |
| `--color-primary-hover` | `#963e24` |
| `--color-primary-active` | `#7c331d` |
| `--color-primary-light` | `#fae8e2` |
| `--color-primary-subtle` | `#fdf4f0` |
| `--color-primary-ghost` | `rgba(176, 74, 44, 0.08)` |
| `--color-gold` | `#b8922a` |
| `--color-gold-muted` | `rgba(184, 146, 42, 0.15)` |

## How to use it, and the three mistakes worth naming

**Dark is the default and light is a real design, not an inversion.** The light
primary is a different hex (`#b04a2c`, not `#c45a3c`) because the terracotta
needs more depth to hold contrast on a pale ground. Do not generate light by
flipping dark.

**There is one accent, and gold is not a second one you reach for.** Terracotta
carries links, emphasis and action. Gold is for the rare thing that must outrank
an accent, and a page using it everywhere has no accent at all.

**The neutrals are warm on purpose.** `#0f0f0f` and `#e8e6e2`, not `#000` and
`#fff`. A pure grey next to this terracotta reads as unconsidered, which is the
whole reason the palette is written down rather than approximated.

**Semantic colors are not defined here.** If something needs good, warning or
critical, that is a separate decision and it must not be spelled with the
primary or the gold, because then state and emphasis become indistinguishable.
Nobody has ruled on those values, so do not invent them quietly.

## Where this is used

This site, and anything MAE-branded that comes after it. The site pages carry
the tokens inline per page, so a change today means editing each page; pulling
them into one shared stylesheet would be a refactor of the site and is not
something this file authorises.
