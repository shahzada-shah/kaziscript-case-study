# Design system

[← Back to README](../README.md)

KaziScript should look like the editor its users already spend the day in: dark, dense, quiet and keyboard first. Neutral greys carry the interface, white marks the main action and colour is kept for status.

- [Principles](#principles)
- [Colour](#colour)
- [Type](#type)
- [Elevation and shape](#elevation-and-shape)
- [Icons](#icons)
- [Motion](#motion)
- [The component library](#the-component-library)
- [Rules that are enforced, not suggested](#rules-that-are-enforced-not-suggested)

---

## Principles

1. **Quiet by default.** Panels are separated by hairlines, not shadows. Nothing glows unless it is working.
2. **Colour means something.** Greys for structure, white for the one main action and colour only for state: running, needs you, done, failed.
3. **One way to do each thing.** One button component, one type scale, one set of icons, one toast. Consistency is what separates a product from a "vibe-coded" prototype.
4. **Show the work.** Agents show their steps, sources, models and timings. That is what makes people trust them.
5. **Motion explains.** Things move to show where they came from or what changed, never to decorate.

## Colour

Near-black neutrals with no warmth. The frame is darkest, and the page and side panel sit on it as inset cards. All three text greys pass 4.5:1 contrast.

| Token | Value | Use |
|---|---|---|
| `canvas` | `#0e0e10` | Window frame, sidebar |
| `panel` | `#141416` | The main card, the side panel |
| `surface` | `#1c1c1e` | Composer, cards, secondary buttons |
| `raised` | `#232326` | Menus, toasts, hover on secondary |
| `ink` | `#ececed` | Main text and the primary (white) button |
| `muted` / `faint` | `#a3a3a7` / `#85858a` | Secondary text, labels and hints |
| `accent` | `#e4e4e7` | Selected and live state (monochrome by design) |
| `success` / `warning` / `danger` / `info` | `#5cc98a` / `#efb44f` / `#f47c6e` / `#69aef8` | Status only |
| `cast-1…4` | Blue, violet, teal, pink | Telling agents apart, for example in the agent lanes |

Colours are defined once in CSS as hex and as RGB channels and mapped into Tailwind, so opacity modifiers work (`bg-cast-2/15`). **No raw colour values in components**, and no gradients outside the logo.

## Type

- **One family:** the system UI font (SF Pro on the Mac, Segoe UI Variable on Windows), with bundled Inter as the fallback. **JetBrains Mono** is used only for code, prompts, file names and shortcuts. With no web font in the critical path, the app also works offline.
- **A rem scale that follows the person.** Settings › Interface size sets the root font size (Compact 14.4px, Regular 16px, Large 17.6px), and spacing is in rem too, so the whole interface scales together. Nothing is smaller than 11.5px.
- **Weights:** 400 for text, 500 for labels and headings, 600 for page titles and big figures.
- **Sentence case everywhere.** No uppercase labels and no extra letter-spacing; the system font handles its own tracking. Figures that line up use `tabular-nums`.
- Headings balance their lines and paragraphs avoid a one-word last line (`text-wrap: balance` and `pretty`).

## Elevation and shape

Three levels, defined once and used through utility classes. Nothing else casts a shadow.

| Level | Used for |
|---|---|
| `e1` · card | Cards, secondary buttons and chips: a hairline ring, a 1px light edge and a 2px shadow |
| `e2` · pop | Menus, popovers, toasts |
| `e3` · dialog | Dialogs, the hero composer |

## Icons

**151 icons, drawn in-house** on a 1.75 stroke, in one monochrome style, with a gallery at `/icons`. No icon libraries, so nothing looks like stock art. The only outside artwork is the model makers' logos in the model menu, drawn as one-colour silhouettes that turn white on hover ([ADR 0010](decisions/0010-in-house-icons-and-tokens.md)).

## Motion

A small motion kit, used wherever it fits rather than as new screens:

- **Run states:** eight animated states (queued, running, thinking, needs approval, passed, failed and more) in pill, compact and inline sizes.
- **Glide:** a highlight that slides between the items of a menu, tab bar or command palette instead of jumping.
- **Agent orb:** a small canvas orb that shows thinking, searching, listening or speaking, then refocuses into a still mark when the agent finishes.
- **Pipeline:** a stage bar, a log stream with Follow, check rows and a "done" card.
- **Toasts:** slide in at the bottom right, stack up to three, show a run-down bar for **Undo** and pause on hover.
- Every animation respects `prefers-reduced-motion`.

## The component library

`/components` is a living library: each shared pattern is shown on sample data, with the files it lives in and where the app uses it. New shared patterns get a section there. Mockup concepts go into the library first, and they reach the app only as swaps where they fit best (a loader, a tooltip, a status pill), never as new screens.

## Rules that are enforced, not suggested

These came from real feedback and are written into the design spec and the agents' rules file:

- **No visible focus rings or auto-focus borders on click.** Premium hover states do that job instead. Keyboard navigation still works.
- **No browser autofill or autocomplete on any input.** A global installer marks every field as it mounts, so a new form can't forget.
- **Inputs have comfortable inner padding.** Text never hugs the border.
- **Every primary button has a real hover:** it brightens, lifts 1px, gets a soft halo and a light sweep crosses it once.
- **Reversible actions use Undo, not confirmation dialogs** ([ADR 0009](decisions/0009-undo-over-confirm.md)).
