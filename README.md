# مملكة ضحكان 👑

An Arabic party card game for team calls (Teams / Zoom), for 4–8 players.

**Play:** https://waelm0.github.io/dahkan/

## How to start
1. One person types their name and clicks **افتح غرفة جديدة**.
2. They click **📋 انسخ رابط الدعوة** and paste the link in the Teams chat.
3. Everyone opens the link, types their name, and clicks **ادخل اللعبة**.
4. The host picks the rounds and the answer time, then clicks **بلّش اللعبة**.

It's free and needs no accounts. Players connect directly (peer-to-peer) through the free public PeerJS server.

## Features
- All the rules: rotating judge, the crown and its power, crown duels, 6 chaos cards (two per player for the whole game), betrayal, objections and voting.
- Answer timer, host controls (skip a round, end the game, +30s), and late joining mid-game.
- **Your team's cards**: the host can add custom cards in the lobby (a line with `____` becomes a black card).
- The judge can spotlight 🔊 the answer they're reading, and it lights up on everyone's screen.
- At the end: the funniest answers of the game, plus the court awards.
- Automatic reconnection when a page is refreshed or the internet drops (including the host).

## Adding permanent cards
Edit the `B` list (black cards) and the `W` list (white cards) at the top of the script in `index.html`, and write each blank as `____`.
