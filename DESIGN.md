# Design

The MIDI Rig Guide looks and behaves like a native iPhone app in Dark Mode. It is dark-only on purpose, because it is used in dim rooms and on stage. Extend this system; don't mix in web-dashboard patterns.

## Colour (iOS dark system colours)

| Token | Value | Use |
|---|---|---|
| `--bg` | `#000` | Page background |
| `--s1` | `#1C1C1E` | Grouped cells, cards, sheets |
| `--s2` | `#2C2C2E` | Pressed rows, the inspector, filter capsules |
| `--sep` | `#38383A` | Hairline separators (0.5px) |
| `--tx` / `--tx2` | `#fff` / `#EBEBF5` | Primary text |
| `--mu` / `--mu2` | `#98989F` / `#8E8E93` | Secondary text, inactive tabs, chevrons |
| `--tint` | `#0A84FF` | Accent: selected tab, checkmarks, text buttons |
| `--tint-tx` | `#409CFF` | Text on tinted buttons |
| `--fill` | `#0071E3` | Filled buttons and selected capsules (white text passes 4.5:1) |
| `--fillq` | `rgba(118,118,128,.24)` | Input fields and the segmented-control track |

**Signal colours** mean one thing each, and the cables, legend and badges all share them. Don't reuse them as decoration.

| Token | Value | Meaning |
|---|---|---|
| `--clk` | `#FF9F0A` | Clock |
| `--din` | `#64D2FF` | Notes, CC, channels |
| `--usb` | `#BF5AF2` | USB MIDI |
| `--err` | `#FF453A` | Collisions and errors |
| `--ok` | `#30D158` | OK, and switches that are on |

## Type
- Use the system font (`-apple-system`, SF Pro).
- **Sizes:**

  | Use | Size |
  |---|---|
  | Large title | 34 bold |
  | Bar title | 17 semibold |
  | Body and row titles | 17 |
  | Subhead | 15 |
  | Footnote | 13 |
  | Caption and badges | 12 |
  | Tab labels | 11 |
- **Monospace (SF Mono)** is only for data: channel and CC numbers, port labels in the patchbay, and routing-rule text. Never use it for labels or headings.
- **Section headers** above groups: 13px, uppercase, secondary colour, 16px inset.

## Layout
- **Inset-grouped lists:** 16px side gutters plus the safe areas (all four sides).
- **Groups:** `--s1` background, 12px radius, rows divided by hairlines inset 16px.
- **Joined rows:** consecutive disclosure rows (`details.acc`), channels, CCs and gear rows join into one group.
- **Large title** per tab. It hands over to a centred bar title (with blur and hairline) once it scrolls under the bar.
- **Tab bar:** 49px plus the home indicator. Selected tab is `--tint`.
- **Phone landscape (height ≤ 500px):**
  - No large title.
  - The bar scrolls away.
  - Compact 44px tab bar with the icon beside the label.

## Controls
- **Buttons:**
  - Tinted is the default.
  - Filled (`.pri`) is the one main action.
  - Red-tinted (`.warn`) is destructive.
  - Text buttons (`.tbtn`) go in sheet headers.
  - Pressed state is opacity 0.55. Nothing changes size.
- **Selection controls:**
  - iOS segmented control (with a 2px inset, by design).
  - 51×31 switch, green when on.
  - Settings-style rows with a trailing blue checkmark for single choice.
  - Round check circles for the patch checklist.
- **Sheets:**
  - Grabber, centred title.
  - **Done** only when the sheet has no footer actions.
  - Footer holds Cancel and the main action.
- **Touch targets:** every one is at least 44×44px.

## Icons
- Hand-drawn inline SVG in the SF Symbols style: 24px grid, 1.9 stroke, round caps. They live in `ICO`/`ico()` in `index.html`.
- **No Unicode glyphs or emoji as icons.** iOS may draw them as colour emoji.
- Arrows in sentences (→ ←) are typography and stay as text.

## Motion
- Sheets and the inspector slide up with an ease-out curve.
- The bar title fades in.
- Switches slide.
- `prefers-reduced-motion` turns every transition off.
