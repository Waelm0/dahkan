# مملكة ضحكان 👑

ملك الضحك · مهرّج البلاط

An Arabic party card game for 4–8 players.

**Play:** https://waelm0.github.io/dahkan/

## How to start

1. One player enters their name and opens a room with **افتح غرفة جديدة**.
2. The host shares the link using **انسخ رابط الدعوة**.
3. Everyone opens the invite, enters their name, and clicks **ادخل اللعبة**.
4. The host picks how many times each player serves as King and sets the answer timer, then clicks **بلّش اللعبة**.

The game needs no accounts. Players connect through PeerJS. Keep the host's tab open during play.

## How a round works

- The King reads anonymous answers and picks a winner. If someone objects, players vote. The King sits out the vote, and players cannot vote for their own answers.
- The first player to reach two points earns the Court Jester title. A tie leaves the title with its holder. If someone passes the Jester during the Jester's turn as King, a separate ballot decides the title.
- Each player may use two different chaos cards per game. The room can activate one per round. Challenge cards require a Court Jester who is participating in the round. Renewal cards can be used before the title is awarded.
- The Court Jester can use the censorship card once per game. In eligible rounds, an eight-second window before reveal lets the Jester replace one submitted card at random. The targeted player keeps their original card.

## Adding cards

The host can add team cards in the lobby, one per line. Write each blank as `____`. Lines with blanks become black cards.

To add permanent cards, edit the `B` (black cards) and `W` (white cards) lists in `index.html`.
