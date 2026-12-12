# Design system

## Foundations

| | |
|:--|:--|
| **Colour** | Dark only. Background `#121212`, surfaces a step lighter, text `#fafafa`, one red accent. A seasonal warm tone appears only in edition chrome. |
| **Type** | Two typefaces: General Sans for the interface and headlines, Crimson Text for story bodies and decks. |
| **Scale** | Sizes only from one scale: micro 11, meta 13, ui 15, lead 17, title 20, section 28 to 32, headline 36 to 48, display 48 to 84. 11 px is the floor. |
| **Tokens** | One source of truth in `src/index.css` (`@theme`, Tailwind v4), mirrored for TypeScript. Module kits add their own tokens on top (easing curves, radii, shadows). |
| **Motion** | Transform and opacity only. Ambient loops pause off screen and in hidden tabs, and everything stops under reduced motion. |

## Rules

- No em or en dashes in site copy.
- Colour carries meaning: red for live, chosen or rank one; grey for history.
- Info cards share one look across modules (no blur, a hairline ring, the same close control).
- Full-height sections use the stable viewport unit, so mobile browser bars never resize them.
- Embeds reserve their height before they load, so nothing below them jumps.

## Where the design lives

A Figma file with every route at desktop and phone width, a site map board with every page, its SEO and its tokens, and a `design` branch for the designer's work. Code is the source of truth for tokens; the design files follow it.
