# Lobby Lounge

A free pixel-art chat room for people waiting in a game lobby. Share the room link, enter a Riot ID (`Name#TAG`), pick a champion and your pixel character appears with your nickname and tag. Walk around a tavern hall and chat in speech bubbles. No sign-up.

Fan project. Not affiliated with or endorsed by Riot Games. Nicknames are not verified.

Single file, no build step: open `index.html` (or serve the folder with `py -m http.server 8000`).

## How it works

- **Rooms**: the room code is the part after `#` in the address. Opening the page without one creates a new room; use *Copy invite link* to share it.
- **Real time**: Supabase Realtime (presence + broadcast) on one channel per room. Nothing is stored: no accounts, no database, no chat history on the server.
- **Champions**: names and classes come from Riot's public Data Dragon (no images). Each champion gets an **original** pixel character generated from its class (Fighter, Tank, Mage, Assassin, Marksman, Support) and a palette seeded by its name. They are not the official designs.
- Add `?sprites` to see every generated character, or `?demo` for an offline lounge with made-up regulars.

## Notes

- The Supabase project URL and publishable key in `index.html` are public by design. Never commit a secret / service_role key.
- Anyone with a room link can join; there is no moderation yet.
