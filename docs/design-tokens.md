# Breeze for Bootstrap 6 – tokens

Values live in `scss/abstracts/_breeze.scss`. In the CSS they are variables with
the `--bs-` prefix (in your own Sass without it) and switch with the dark theme
via `light-dark()`. Everything not listed here is the Bootstrap 6 default.

## Colors

| Variable `--bs-color-*` | Light | Dark | Use |
|---|---|---|---|
| `canvas` | `#f5f8fd` | `#0d131e` | Page background |
| `surface` | `#ffffff` | `#151d2b` | Cards, fields, dialogs |
| `surface-sunken` | `#eff2f6` | `#1c2534` | Recessed areas, segment track |
| `primary-soft` | `#e8f0fe` | `#142a4d` | Selected row |
| `line` | `#e2e7ef` | `#273246` | Dividers (never the only boundary of a control) |
| `line-strong` | `#7d889b` | `#6d7a91` | Field borders (3:1) |
| `ink` / `ink-muted` | `#1a2438` / `#5a667b` | `#e8eef8` / `#9ba8bd` | Text / secondary text |
| `primary` / `primary-hover` | `#0b63e5` / `#0a55c6` | `#5c9dff` / `#82b4ff` | Main action, links |
| `on-primary` | `#ffffff` | `#0b1424` | Text on primary |
| `focus-ring` | `#85b1f2` | `#487ac7` | Keyboard focus |
| `dusk`, `peach` (`on-peach`) | `#5a78a3`, `#f6dccf` | `#809dc8`, `#dcae99` | Decoration only, never states |
| `success` / `-soft` | `#12795a` / `#e3f4ee` | `#4fc99b` / `#10302a` | Success |
| `warning` / `-soft` | `#955700` / `#fdf1dc` | `#f0b358` / `#33260f` | Warning |
| `danger` / `-soft` | `#c0283a` / `#fde8ea` | `#ff8b95` / `#3a1a20` | Error |

State colors always come with a word or an icon.

## Type

Fonts: `--bs-font-sans` Figtree (text), `--bs-font-display` Titillium Web
(headings, amounts) – load them from Google Fonts (`Figtree:400;500;600;700`,
`Titillium Web:400;600;700`). Sizes are the Bootstrap 6 scale (`--bs-text-*`).

| Class / element | Size |
|---|---|
| `bz-display` | `4xl` |
| `bz-page-title`, `h1` | `3xl` |
| `bz-title`, `h2` | `2xl` |
| `bz-heading`, `h3`, `card-title` | `xl` |
| `bz-section-title`, `h4` | `lg` |
| `bz-lead` | `lg`, muted |
| body, inputs | `md` (16 px) |
| `form-label` (600), `form-text` | `sm` |
| `badge`, `bz-caption` | `xs` |

## Sizes

- Fields 48 px, buttons 44 px (`btn-sm` 36, `btn-lg` 52).
- Form spacing: label → field 8 px, field → field 24 px (`gap-7`), side by side 16 px (`gap-5`), sections 32 px with a line.
- Radii: checkbox `md` 6 px · buttons, fields `lg` 8 px · selection row, alert `xl` 12 px · cards `2xl` 16 px · dialogs `3xl` 24 px · badges, radios, switches `pill`.
- Shadows: `xs` fields · `sm` switch thumb · `md` cards · `lg` menus · `xl` dialogs.
- Focus: buttons and links use the Bootstrap focus ring in `focus-ring`; fields, checkboxes, radios and switches a 4 px primary/25 glow (danger/25 on error).

## Deviations from the design system

None.

## UI copy (Slovak)

Formal “vy”, sentence case, no exclamation marks or emoji. Buttons say what
happens („Uložiť vozidlo“). Optional fields get „(nepovinné)“. Errors say how
to fix it. Amounts: `59,07 €`, discount `−7,95 €`.
