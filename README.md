# Guess Who? Pokédex Duel

A browser-based Pokémon Guess Who game with a custom board builder, AI difficulty levels, and online two-player rooms.

## Play

Open `index.html` in a modern browser. Add at least 12 Pokémon, choose a board size, then start a match against the AI or create/join an online room.

For an online match, the room creator shares the six-character code with the other player. Both players choose a secret Pokémon. The asker chooses a question; the other player must answer Yes or No. Answers are checked against the responder’s selected secret.

## Online connection

The game is a static website. Online room discovery uses PeerJS Cloud for signaling; gameplay messages travel over a browser-to-browser WebRTC data connection. Both players need an internet connection and a browser that supports WebRTC. The room code is temporary and only connects the two players for that match.

## Data

Pokémon names and Pokédex details come from [PokéAPI](https://pokeapi.co/). Artwork URLs are returned by PokéAPI.

