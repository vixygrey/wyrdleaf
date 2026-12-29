# Wyrdleaf brand guide

Wyrdleaf is a room in **the estate**, the shared visual theme across [vixygrey](https://github.com/vixygrey)'s repositories.
Each project has its own glyph, room, and motif.
All of them share one palette, one type system, and one voice, set in the estate's [master guide](https://github.com/vixygrey/muniment/blob/main/.assets/BRAND.md).

## Identity

| | |
| --- | --- |
| **Name** | Wyrdleaf |
| **Room** | *the library* |
| **Glyph** | 📖 |
| **Hook** | Every page a root. Every link a thread. The agents read only what you leave open. |

**Motif.** An open book whose pages root into the ground, with a Leaf thread linking two pages.

**Why.** *To be decided: why this room and motif fit what Wyrdleaf does.*

## Assets

The artwork lives in `.assets/`.
[Gildframe](https://github.com/vixygrey/gildframe) draws it with `gildframe frame --motif wyrdleaf`.
Its tagline is the hook's first two sentences, since the whole hook doesn't fit the social preview.

| File | Size | Use |
| --- | --- | --- |
| `wyrdleaf-masthead.png` | 2400×600 (4:1, 2× density) | Top of the README |
| `wyrdleaf-social-preview.png` | 1280×640 (2:1) | Repository settings, social preview |
| `wyrdleaf-masthead.svg`, `wyrdleaf-social-preview.svg` | Sources | What `frame` draws |

Redraw them, from the repository's root, with:

```sh
gildframe frame --motif wyrdleaf --name Wyrdleaf --room "the library" --tagline "Every page a root. Every link a thread." > .assets/wyrdleaf-masthead.svg
gildframe frame --motif wyrdleaf --name Wyrdleaf --room "the library" --tagline "Every page a root. Every link a thread." --png > .assets/wyrdleaf-masthead.png
gildframe frame --size social --motif wyrdleaf --name Wyrdleaf --room "the library" --tagline "Every page a root. Every link a thread." > .assets/wyrdleaf-social-preview.svg
gildframe frame --size social --motif wyrdleaf --name Wyrdleaf --room "the library" --tagline "Every page a root. Every link a thread." --png > .assets/wyrdleaf-social-preview.png
```

The palette, typography, and layout rules live only in the master guide.
Don't copy them here, so they can't drift.

## Voice

- The GitHub description starts with the glyph above, then the hook, a short gothic line, then a plain sentence saying what Wyrdleaf actually is.
- Keep it dry and witty rather than edgy.
- Never let the theme hide technical facts, and follow the master guide's [Theme rules](https://github.com/vixygrey/muniment/blob/main/.assets/BRAND.md#theme-rules).
