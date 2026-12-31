---
version: alpha
name: Uvibe Porcelain minimalism
description: Diffused daylight on fired clay. Built on the Uvibe Standard.
colors:
  background: "#FAFAF9"
  surface: "#fdfdfd"
  raised: "#fffffe"
  sunk: "#eff0ef"
  ink: "#101114"
  ink-secondary: "#6a6a6c"
  line: "#dedede"
  line-strong: "#8d8d8e"
  primary: "#265dff"
  on-primary: "#FFFFFF"
  primary-text: "#255af6"
  danger: "#c4281c"
  success: "#14744a"
  dark:
    background: "#080A10"
    surface: "#15171d"
    raised: "#202227"
    sunk: "#05070a"
    ink: "#F3F5FA"
    ink-secondary: "#95979c"
    line: "#24262c"
    line-strong: "#63656a"
    primary: "#265dff"
    on-primary: "#FFFFFF"
    primary-text: "#5f88fe"
    danger: "#d5726c"
    success: "#52987b"
typography:
  stage:
    fontFamily: Instrument Sans
    fontSize: 88px
    fontWeight: "500"
    lineHeight: 96px
    letterSpacing: -0.035em
  display:
    fontFamily: Instrument Sans
    fontSize: 56px
    fontWeight: "500"
    lineHeight: 60px
    letterSpacing: -0.035em
  title-1:
    fontFamily: Instrument Sans
    fontSize: 40px
    fontWeight: "500"
    lineHeight: 48px
    letterSpacing: -0.035em
  title-2:
    fontFamily: Instrument Sans
    fontSize: 32px
    fontWeight: "500"
    lineHeight: 40px
    letterSpacing: -0.035em
  title-3:
    fontFamily: Instrument Sans
    fontSize: 24px
    fontWeight: "500"
    lineHeight: 32px
    letterSpacing: -0.035em
  lead:
    fontFamily: Instrument Sans
    fontSize: 20px
    fontWeight: "400"
    lineHeight: 28px
  body:
    fontFamily: Instrument Sans
    fontSize: 17px
    fontWeight: "400"
    lineHeight: 28px
  small:
    fontFamily: Instrument Sans
    fontSize: 15px
    fontWeight: "400"
    lineHeight: 20px
  caption:
    fontFamily: Instrument Sans
    fontSize: 13px
    fontWeight: "400"
    lineHeight: 20px
rounded:
  sm: 13px
  md: 17px
  lg: 24px
spacing:
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 24px
  "6": 32px
  "7": 48px
  "8": 64px
  "9": 96px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.small}"
    rounded: "{rounded.md}"
    height: 44px
    padding: 16px
  button-quiet:
    backgroundColor: "{colors.raised}"
    textColor: "{colors.ink}"
    typography: "{typography.small}"
    rounded: "{rounded.md}"
    height: 44px
    padding: 16px
  field:
    backgroundColor: "{colors.raised}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    height: 48px
    padding: 16px
  panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: 32px
---

## Overview

Diffused daylight on fired clay. Neutral surfaces carry the page and one accent marks what can be done. Parts that belong together sit together, and space separates groups before lines or boxes do.

## Colors

Use `primary` only for selection, progress and the primary action, with `on-primary` on top of it. Use `primary-text` when the accent colours text. Keep text at 4.5:1 or better and control outlines at 3:1 or better, in light and dark. Colour is never the only sign of a state.

The values under `dark` replace the ones above them in dark mode. Always design both.

## Typography

One family, Instrument Sans, in nine styles. Take every text size from the nine styles. Reading text is 17 pixels. On a window under 600 pixels the largest styles step down: stage to 48/52, display to 40/44, title-1 to 32/40, title-2 to 24/32, title-3 to 20/28. Use sentence case. Keep lines under 68 characters.

## Layout

Take every margin, padding and gap from one scale: 4, 8, 12, 16, 24, 32, 48, 64, 96 pixels. Nothing in between.

- **4, 8:** Inside a control. An icon and its label, a label and its field.
- **12, 16:** Between things that belong together. Buttons in a row, lines in a card.
- **24, 32:** Between groups, and the padding of a panel.
- **48, 64, 96:** Between sections of a page.

Lay pages out on twelve columns that fold to eight below 840 pixels and four below 600. Change layout only at 600, 840, 1200 and 1600. A page is at most 1296 pixels wide with its margins, and 864 for long reading.

| Window | From | Columns | Margin | Gutter |
| --- | --- | --- | --- | --- |
| compact | 0 | 4 | 16 | 16 |
| medium | 600 | 8 | 24 | 16 |
| expanded | 840 | 12 | 32 | 24 |
| large | 1200 | 12 | 32 | 24 |
| extra-large | 1600 | 12 | 32 | 24 |

## Elevation & Depth

Every shadow falls away from one light. Most of the page is flat. Raise only what floats above it.

## Shapes

Controls use `md`, panels use `lg`, and anything inside a control uses `sm`.

## Motion & Micro-interaction

Movement is brief and answers something a person did. With prefers-reduced-motion set, nothing travels and everything still works. Movement that repeats can be paused.

## Components

Everything pressed is at least 44 pixels tall, with 12 pixels between neighbours that have an edge and 24 between those that do not. Keep the visible focus outline, and keep the tab order the same as the reading order. Every control has a name that says what it changes, and its value is written, not only drawn.

## Do's and Don'ts

- Do give each view one primary button. Show importance with style, not size.
- Do write what happened next to where it happened.
- Don't put cards inside cards.
- Don't set text in capitals, or put a small label above every heading.
- Don't use a spacing, text size or breakpoint that is not listed here.
