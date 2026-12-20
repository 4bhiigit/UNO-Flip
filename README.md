# Flip Clash (UNO Flip style card game)

A real-time, two-sided (Light / Dark) card game for friends, built as a single `index.html`.

## Features
- Create a room, share the 4-letter code, 2 to 10 players
- Light and Dark sides, Flip, Skip / Skip Everyone, Reverse, Draw One / Draw Five, Wild, Wild Draw Two / Wild Draw Color
- Wild Draw challenge, UNO call and catch penalty, scoring to 500
- Landscape table view, emoji reactions, player leave handling

## Real-time Backend
Real-time sync is powered by **Supabase Realtime** (free tier) using the `rooms`, `players`, and `emotes` tables in Postgres, so the game works directly on GitHub Pages with no account required for players.

The game rules engine (deck, `play`, `resolve`, `drawAct`, `newGame`) is plain JavaScript and works anywhere.

"UNO" is a Mattel trademark; this project uses its own name and artwork.
