# Lobby Lounge

Made by [h-casanova](https://github.com/h-casanova).

A free illustrated chat room for people waiting in a game lobby. Share the room link, enter a Riot ID (`Name#TAG`), choose your lane and your player token appears with your nickname and tag. Walk around a tiny three-lane arena (an original map, not a copy of any game's) and chat in speech bubbles. No sign-up.

Fan project. Not affiliated with or endorsed by Riot Games. Nicknames are not verified.

Single file, no build step: open `index.html` (or serve the folder with `py -m http.server 8000`).

## How it works

- **Rooms**: the room code is the part after `#` in the address. Opening the page without one creates a new room; use *Copy invite link* to share it.
- **Real time**: Supabase Realtime (presence + broadcast) on one channel per room. Nothing is stored: no accounts, no database, no chat history on the server.
- **Lanes**: Top, Jungle, Mid, ADC or Support. Each has its own colour and emblem token.
- Add `?demo` for an offline lounge with made-up regulars.

## Notes

- The Supabase project URL and publishable key in `index.html` are public by design. Never commit a secret / service_role key.
- Anyone with a room link can join; there is no moderation yet.
- **Country**: each browser asks Cloudflare (`cdn-cgi/trace`) for its own country and shares only the two-letter code; flags come from flagcdn.com. A VPN changes the result.
- **Abilities**: Q, W, E and R, four per lane, aimed with the mouse; on phones tap the buttons. They damage (or heal) other players; see Combat. Walk with a click or the arrow keys. Designed for desktop browsers: Enter to chat, Q W E R to cast.
One person per lane: taken lanes are darkened, and your lane is locked until you go to another room.
- **Combat**: everyone has a health bar. A takedown scores for the attacker and counts a death for the victim, who comes back at a base after 5 s. Free for all, nothing is stored; each browser reports its own health, so it is not cheat-proof.
