# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS in a single `index.html`, no build step, no backend. Deployed on GitHub Pages via a GitHub Actions workflow (`.github/workflows/pages.yml`).

## Users

Friends killing time together or in a group chat, mostly on a phone. They play for the laugh and for the argument afterwards ("you put the dentist above your mother?"). The game rewards sharing, not skill.

## Product Purpose

A blind ranking game. Ten random things appear one at a time; the player puts each one in a place from 1 (favourite) to 10 (the bottom). Every place can be used only once and nothing can be moved afterwards. Because the next thing is unknown, early choices go wrong in funny ways, and that is the whole joke.

Success: a round takes under a minute, and the result gets pasted into a group chat with a challenge link.

## Positioning

Blind ranking is a known format from video and social media, usually played by hand in a comments section. This turns it into a tidy one-thumb round with a shareable scoresheet and a challenge link that gives a friend the exact same ten things.

## Operating Context

- One-handed on a phone; desktop also works (tap/click, or number keys 1–9 and 0 for 10).
- Two modes only, no theme picking: "Jogar" (all normal items mixed) and "🔞 Modo kink" (kinks only). Kink mode sits behind an 18+ confirmation (remembered for the browser session); a challenge link with kink items asks for it too.
- Game screen = layout B "Teclado": a big cue card and a 2×5 keypad (1–10). The sheet stays hidden during the round ("Ver minha folha" opens it as a bottom sheet). Used keys go black with the number struck through and the item's emoji. Everything fits one phone screen, no scrolling.
- Light and dark mode: follows the system setting, with a toggle in the footer remembered in localStorage.
- Sharing: plain text (works in WhatsApp) through the phone share sheet, or copied to the clipboard. The text includes a challenge link (`?d=` with item ids) that loads the same ten things in the same order.
- No storage needed; a round is short-lived.

## Capabilities and Constraints

- Languages: Brazilian Portuguese (pt-BR) and English, both complete (interface, items, share text). Default = the device language (any `pt*` → Portuguese, anything else → English); a footer button switches and the choice is saved in localStorage. Product name: "Rating às Cegas" / "Blind Rating"; repository `rateit`.
- Content: about 140 deliberately trashy items with an emoji each: gross, absurd and dark humour (the owner's call, e.g. "9/11"), plus a kinks list of consensual adult acts only. Never minors, animals or non-consent.
- Item ids are their position in the flattened `ITEMS` lists (order: trash, pessoas, comida, vida, kinks) and are used by challenge links: only append new items at the end of the last list, or add a new category at the end of `ORDER` (see README).

## Evidence on Hand

None. No player counts, quotes or claims exist; none may be invented.

## Product Principles

1. One thing at a time; the next one is always a surprise.
2. A placed score is final. No undo, by design.
3. The result is made to be pasted into a chat.
4. Trash on purpose; adult content stays behind its own tab and 18+ gate.
