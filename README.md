# Flip Clash (UNO Flip style card game)

A real-time, two-sided (Light / Dark) card game for friends, built as a single `index.html`.

## Features
- Create a room, share the 4-letter code, 2 to 10 players
- Light and Dark sides, Flip, Skip / Skip Everyone, Reverse, Draw One / Draw Five, Wild, Wild Draw Two / Wild Draw Color
- Wild Draw challenge, UNO call and catch penalty, scoring to 500
- Landscape table view, emoji reactions, player leave handling

## Important
Real-time sync currently uses the Claude Artifacts database (`claude.use('db')`), so the online rooms only work
when the page is opened as a Claude artifact. To host it on GitHub Pages or anywhere else, replace the
`db` layer (the `doc().set / onSnapshot / collection()` calls) with Supabase Realtime or Firebase.

The game rules engine (deck, `play`, `resolve`, `drawAct`, `newGame`) is plain JavaScript and works anywhere.

"UNO" is a Mattel trademark; this project uses its own name and artwork.
