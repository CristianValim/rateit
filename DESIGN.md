---
name: Rating às Cegas
description: A judge's scoresheet you fill in one blind entry at a time.
colors:
  paper: "#f1ece2"
  sheet: "#fffdf8"
  ink: "#17140f"
  ink-soft: "#5b544a"
  rule-light: "#d6cdbd"
  score-red: "#e3342f"
  red-deep: "#b8211d"
  highlighter: "#ffd84a"
typography:
  display:
    fontFamily: "Bowlby One, Arial Black, sans-serif"
    fontSize: "clamp(56px, 17vw, 92px)"
    lineHeight: 0.9
  cue:
    fontFamily: "Bowlby One, Arial Black, sans-serif"
    fontSize: "clamp(26px, 8vw, 34px)"
    lineHeight: 0.98
  numeral:
    fontFamily: "Bowlby One, Arial Black, sans-serif"
    fontSize: "22px"
  marker:
    fontFamily: "Permanent Marker, Comic Sans MS, cursive"
    fontSize: "19px"
    lineHeight: 1.1
  body:
    fontFamily: "Instrument Sans, system-ui, sans-serif"
    fontSize: "16px"
    lineHeight: 1.45
  label:
    fontFamily: "Instrument Sans, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 700
    letterSpacing: "0.08em"
rounded:
  none: "0px"
  paddle: "4px"
spacing:
  xs: "6px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "24px"
  2xl: "32px"
components:
  button-primary:
    backgroundColor: "{colors.score-red}"
    textColor: "{colors.sheet}"
    height: "56px"
  button:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
    height: "52px"
  paddle-empty:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
  paddle-used:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.sheet}"
  cue-card:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
---

# Design System: Rating às Cegas

## Overview

**Creative North Star: "The Judge's Scoresheet"**

The player is a judge on a talent show nobody asked for. The host holds up a cue card with the next contestant; the judge has one printed scoresheet with ten numbered lines and a red marker. Each verdict is written by hand on a line, in red, and cannot be crossed out.

Everything is stationery: warm card stock with a faint grain, black printed rules, square-ish score paddles, a strip of yellow highlighter tape holding the cue card, and red marker handwriting. The end screen is the same sheet with a rubber stamp across it.

It rejects the dark neon "party game" look: no glow, no gradients, no rounded bubbly buttons.

**Key Characteristics:**
- One stock (paper), one printing ink (black), one marker ink (red), one highlighter (yellow).
- Printed things are heavy and upright (Bowlby One); written things are handwritten (Permanent Marker).
- The sheet always shows 1 (favourite) at the top and 10 (the bottom) at the bottom.

## Colors

### Primary
- **Score Red** (score-red): the judge's marker. Handwritten entries, the primary button, the stamp. Nothing else.
- **Red Deep** (red-deep): red as small text (stamp text on light paper, error copy).

### Accent
- **Highlighter** (highlighter): the current thing. Tape on the cue card, the hover/focus fill of an empty line, the progress tick for "now". Never text.

### Neutral
- **Paper** (paper): page ground with grain.
- **Sheet** (sheet): the cue card, empty paddles, buttons.
- **Press Black** (ink): all rules, numerals, used paddles, body text.
- **Soft Ink** (ink-soft): secondary copy, counters.
- **Rule Light** (rule-light): the writing line under empty entries.

### Named Rules
**The Marker Rule.** Red means "the judge wrote this". If text was not written by the player, it is not red (the stamp and the primary button are the judge's actions too).

**The Highlighter Rule.** Yellow marks only what is happening now. Once a thing is scored, its yellow is gone.

## Typography

**Display:** Bowlby One, always uppercase. **Handwriting:** Permanent Marker, only for the player's entries. **Body:** Instrument Sans.

### Named Rules
**The Print vs Pen Rule.** The interface prints (Bowlby One, Instrument Sans); the player writes (Permanent Marker). Never put interface copy in the marker face.

**The Tabular Rule.** Counters and score numerals use tabular figures.

## Layout

One centred column, max 480px, 16px gutter, safe-area padding. Game screen (layout B, "Teclado"): top bar (counter + "see my sheet" link), the cue card taking all free height, a one-line scale reminder (1 = favourite · 10 = rock bottom), then a 2×5 keypad of 64px keys (54px under 700px height). While playing, the screen is locked to 100dvh and the footer is hidden. The sheet is a bottom sheet over a dimmed page, opened from the link.

## Dark Mode

"Lights off at the judges' table." Same system, inverted stock: paper #14120e, sheet #211d17, ink #f1ece2, soft ink #a99f90, rule light #3e382e, marker red brightened to #ff5b4f (red deep #ff7a6e). Highlighter stays #ffd84a and any text on it is always #17140f; the hover fill on an empty line drops to 22% highlighter. Multiply blends (tape, stamp) switch to normal, because multiply vanishes on dark stock. It follows `prefers-color-scheme` until the player picks a mode in the footer.

**The Adult Tab Rule.** Kink mode is its own button under "Jogar", outlined in Red Deep, and opens the 18+ confirmation before any item is shown.

## Elevation & Depth

Depth is paper on paper. The cue card is a separate sheet, rotated about −1.5°, with one soft lift shadow and tape on top. Nothing else casts a shadow.

- **Card lift:** `0 12px 24px -14px rgba(23,20,15,.5)`.

## Shapes

Square corners for sheets and buttons (0px). Score paddles get a 4px radius, like die-cut card. Rules: 3px Press Black for containers and paddles, 2px for buttons' inner details, 1.5px Rule Light for writing lines. The stamp is the only rotated element besides the cue card.

## Components

### Keypad (signature)
Ten square keys, 1–10 in reading order, 3px black frame with a hard 3px offset shadow. Free: sheet with a black numeral (hover: highlighter). Used: solid Press Black, already "pressed" (offset collapsed), small struck-through numeral over the item's emoji. Disabled, never removed, so the positions never move.

### Score line
A paddle (52×40, numeral) and a writing line. Empty: sheet paddle with black frame, dashed light rule; hover/focus fills the line with highlighter. Used: paddle turns solid black with a sheet numeral, and the item is written in red marker with a left-to-right reveal (240ms).

### Cue card
Sheet, 3px black frame, tape strip of highlighter at the top, emoji then the item name in Bowlby One caps. Enters from 24px below with a slight tilt (house ease).

### Buttons
Square, 3px black frame. Primary: Score Red with sheet label. Secondary: sheet with ink label. Press drops 3px with a hard 3px black offset shadow collapsing (a printed slab, not a soft shadow).

### Stamp
Results only. Red Deep, 4px border, rotated −8°, `mix-blend-mode: multiply`, "VEREDITO".

### Motion
House ease `cubic-bezier(.16,1,.3,1)`, 180–320ms, no bounce. `prefers-reduced-motion` turns all of it into instant changes.

## Do's and Don'ts

### Do:
- **Do** keep 1 at the top and 10 at the bottom, always.
- **Do** write the player's entries in red marker, and only those.
- **Do** give every tap target at least 44px and a visible focus (3px highlighter outline + black inner).

### Don't:
- **Don't** use gradients, glows or neon.
- **Don't** colour the numbers on a hot/cold scale; the number already says it.
- **Don't** add a second accent hue.
- **Don't** let anything be moved after it is placed.
