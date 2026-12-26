# ถึงกรุงเทพ (Arrive Bangkok) — Build Brief

## What to build

A browser-based point-and-click game where the player arrives at Suvarnabhumi Airport in Bangkok, Thailand, and can't read anything. Thai script is everywhere — signs, menus, receipts, taxi meters — and the player learns to read it by figuring things out from context, gestures, and trial and error.

This is NOT a flashcard app. This is an immersion game. The city teaches you Thai script the way you actually learn it: by being dropped in and pattern-matching.

## Tech stack

- **HTML5 + JavaScript** (vanilla or lightweight framework). Must run in any modern browser.
- **Canvas or DOM-based rendering** for the point-and-click scenes.
- **No server required** — static files, deployable to itch.io or any static host.
- Keep dependencies minimal. This should be a single-page app that loads fast.

## Episode 1: Airport Arrival (the demo)

Build the first playable episode covering the journey from landing to your apartment:

### Scene 1: The Airport (สนามบิน)
- Player exits the plane into Suvarnabhumi Airport arrivals hall.
- Signs everywhere in Thai script. Some have English below them, some don't.
- Player needs to find: baggage claim (รับกระเป๋า), exit (ทางออก), taxi stand (แท็กซี่).
- Clicking signs teaches Thai characters through context. The first sign with English + Thai teaches the pattern. Later signs drop the English.
- Interactive elements: information desk (NPC who speaks broken English + Thai), ATM (ตู้ ATM), restroom signs (ห้องน้ำ).

### Scene 2: The Taxi (แท็กซี่)
- Player gets in a taxi. The meter shows Thai numerals.
- Driver speaks Thai (shown as text with no translation initially). Player picks up meaning from gestures and context.
- Address card system: player shows the driver an address card written in Thai. The driver nods or looks confused based on what you show.
- Street signs pass by the window — player starts recognizing characters from the airport.
- The meter ticks up. Player needs to understand Thai numerals (๐-๙) to know the fare.

### Scene 3: The 7-Eleven (เซเว่น)
- Driver stops at a 7-Eleven (they all do).
- Shelves with products labeled in Thai. Player picks items.
- Water (น้ำ), rice (ข้าว), snacks. Prices in Thai numerals.
- Cashier says the total in Thai. Player hands over money.
- Register receipt is in Thai — player can review what they bought.

### Scene 4: The Apartment (อพาร์ทเมนท์)
- Arrive at the building. Signs on the door, elevator buttons, floor numbers in Thai.
- Landlord NPC speaks Thai slowly, with gestures.
- Player finds their room, gets the key, sees a welcome note in Thai.
- End of demo: player can now recognize ~15-20 Thai characters and Thai numerals 0-9.

## Game mechanics

- **Click to interact**: click signs, objects, people to examine them. Thai text appears with contextual clues.
- **Knowledge journal**: a phone/notebook that fills in as you learn characters. NOT a quest log — just your growing Thai alphabet knowledge.
- **No explicit teaching**: no popups saying "this character is ก (k)." Instead, the player sees ก on 5 different signs in different words and figures out the pattern.
- **Gentle hints**: if the player is stuck for 30+ seconds, an NPC might gesture or a helpful sign might glow subtly.
- **Score/progress**: track characters learned, scenes completed. Show at the end of the demo.

## Thai language accuracy

This is critical. All Thai text must be:
- Real, correctly spelled Thai words used in context
- Accurate Thai script (not romanized, not transliterated)
- Natural — the kind of Thai you'd actually see at an airport, in a taxi, at 7-Eleven
- Ally (the creator) speaks Thai and has lived this experience. The Thai must pass her review.

## Art direction

- Start with **placeholder art**: colored rectangles for buildings, simple drawn characters, text-heavy scenes.
- The vibe is warm, slightly chaotic Bangkok — not sterile. Think late-afternoon golden light, neon signs, food stalls in the background.
- Pixel art or hand-drawn style both work. Gameplay comes first; art polish comes later.
- Each scene is a single background image with clickable hotspots overlaid.

## File structure

```
arrive-bangkok/
  index.html          — entry point
  css/style.css       — styles
  js/
    game.js           — main game engine (scene management, click handling, state)
    scenes.js         — scene definitions (backgrounds, hotspots, dialogues)
    thai.js           — Thai character/word database and learning tracker
    ui.js             — UI components (journal, dialogue boxes, inventory)
  assets/
    scenes/           — background images per scene
    characters/       — NPC sprites/portraits
    ui/               — UI element images
    audio/            — ambient sounds (optional, nice to have)
  data/
    dialogue.json     — all NPC dialogue (Thai + English translations for internal use)
    signs.json        — all sign/label text with character breakdowns
    progress.json     — learning progression milestones
```

## Deliverable

A working, playable browser demo of Episode 1 (4 scenes). The player should land at the airport and, by the time they reach the apartment, recognize Thai numerals and 15-20 consonants from context. It should be fun, not homework.

## Hard rules

- No em-dashes anywhere.
- No references to Duolingo, Memrise, or competitor apps in the game itself.
- Thai text must be real and correct. No placeholder Thai.
- The game teaches through immersion, never through explicit instruction popups.
- Keep it lightweight. No heavy frameworks. Fast load times.
