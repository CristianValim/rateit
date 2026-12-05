# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS in a single `index.html`, no build step, no backend. Deployed on GitHub Pages via a GitHub Actions workflow (`.github/workflows/pages.yml`).

## Users

Friends killing time together or in a group chat, mostly on a phone. They play for the laugh and for the argument afterwards ("you put the dentist above your mother?"). The game rewards sharing, not skill.

## Product Purpose

A blind ranking game. Ten random things appear one at a time; the player gives each one a score from 1 to 10. Every score can be used only once and nothing can be moved afterwards. Because the next thing is unknown, early choices go wrong in funny ways, and that is the whole joke.

Success: a round takes under a minute, and the result gets pasted into a group chat with a challenge link.

## Positioning

Blind ranking is a known format from video and social media, usually played by hand in a comments section. This turns it into a tidy one-thumb round with a shareable scoresheet and a challenge link that gives a friend the exact same ten things.

## Operating Context

- One-handed on a phone; desktop also works (tap/click, or number keys 1–9 and 0 for 10).
- Themes: Tudo (everything), Comida, Vida adulta, Pessoas, Aleatório.
- Sharing: plain text (works in WhatsApp) through the phone share sheet, or copied to the clipboard. The text includes a challenge link (`?d=` with item ids) that loads the same ten things in the same order.
- No storage needed; a round is short-lived.

## Capabilities and Constraints

- Interface language: Portuguese (written so it reads naturally in Portugal and Brazil). Product name: "Rating às Cegas"; repository `rateit`.
- Content: about 120 light, everyday items with an emoji each. Edgy is fine (sogra, o ex, segunda-feira); real tragedies and real disasters are not, because the joke must never land on victims.
- Item ids are their position in the flattened `ITEMS` lists and are used by challenge links: only append new items at the end of a list's category block order (see README).

## Evidence on Hand

None. No player counts, quotes or claims exist; none may be invented.

## Product Principles

1. One thing at a time; the next one is always a surprise.
2. A placed score is final. No undo, by design.
3. The result is made to be pasted into a chat.
4. Funny, never cruel.
