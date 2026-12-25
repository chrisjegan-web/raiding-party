# Raiding Party

A medieval city-building and raiding game that runs in a web browser. Gather resources, build up your town, train troops and raid your neighbours.

## The files

| File | What it is |
|---|---|
| `game.html` | The main **solo game**: you against computer-controlled towns. This is the latest solo version. |
| `online.html` | The **online 2-player version**: two players on one shared map, each on their own device, in real time. Also has a practice mode against computer lords. |
| `game-v9-solo.html` | An older solo version (v9), kept for reference. |
| `prototype.html` | The very first prototype, kept for reference. |

Each game is a single self-contained HTML file. All the code (HTML, CSS and JavaScript) is inside it, with no build step and nothing to install.

## How to run it

1. Download the file (or clone this repository).
2. Double-click `game.html` to open it in a web browser (Chrome, Edge, Firefox or Safari).

That's it. To change the game, open the file in any text editor (VS Code works well), save, and refresh the browser.

## Playing online (GitHub Pages)

With GitHub Pages switched on (Settings → Pages → Deploy from a branch → `main`, `/ (root)`), the games are at:

- https://chrisjegan-web.github.io/raiding-party/ (a menu)
- https://chrisjegan-web.github.io/raiding-party/game.html (solo)
- https://chrisjegan-web.github.io/raiding-party/online.html (online 2-player)

### How the online version connects

Inside Claude, `online.html` uses the Claude artifact's multiplayer room. Anywhere else (GitHub Pages, or the file opened from your computer) it uses free public MQTT brokers instead (`broker.hivemq.com` and `broker.emqx.io`, both at once, so one being down doesn't stop a game). No account or setup is needed: one player hosts, sends the 4-letter code, and the other joins.

Both players must use the same kind of copy: a Claude copy can't join a GitHub copy. Messages go through a public broker, so anyone who guessed the game code could read them; there's nothing private in them. To test against your own broker, add `?relay=ws://localhost:8881` to the address.

### Choosing a lord

Before each war, rematch and practice game, each player picks one of five lords. The choice lasts for that war, and a rival's choice stays hidden until the war begins. The strengths and weaknesses are the numbers in `LORDS`, near the top of `RP` in `online.html`; the words shown to players sit beside them, so change both together. Whoever sets up the war can also turn lords off, and then both sides are exactly equal.

The Outlaw is the one lord who changes how fighting works. Their foot soldiers hide in thick forest: the other side can't see, shoot or chase them until they are spotted or spring out, and then they hit harder for 8 seconds. The rules are under "hiding in the forest" in `RP`; the distances and times are `COVER_R`, `COVER_N`, `SPOT`, `SPOT_FAR`, `SPRUNG` and `SEEN`. The computer lords can't see hidden men either.

The Outlaw also has no fixed home. Their main camp takes the place of a capital: it can't be walled, but it can pack up and move (`decamp`, `campStep`, `campError`), and the rival only knows where it was last seen (`knownAt` in the drawing code). They can pitch hidden camps in the woods (`hideout`, `pack`, `pitch`) and rob the supply carts that carry half of a rival's village tribute (`cartsStep`). All of that belongs to whoever plays the Outlaw. How the computer plays it, raiding with better odds and running from worse, is `raidWar` in `RPAI`; `EDGE` is how much stronger it must be before it attacks.

### Maps and length

Whoever sets up a war picks the map (border country, islands, mountain passes, one big river, or a surprise) and the length. A full war runs 40 to 60 minutes. A quick war takes about 20: gathering, building, training and research run 2.5 times as fast, marching and fighting don't, and it ends at 25 minutes at the latest. In the code, `MAPS`, `LAND` and `genMap` make the maps, and `QUICK` sets the pace of a quick war.

### Revolts and the market

A captured village with no garrison pays half tribute and grows angry. After 4 minutes its owner is warned, and a minute later it revolts: it is free again, with a few militia, and keeps what was built there. In a quick war that is 2 minutes and 45 seconds. One garrisoned soldier calms it. The times are `REVOLT` and `REVOLT_QUICK`.

Each player has their own market prices. A sale makes what you sell cheaper and what you buy dearer, and prices drift back over a couple of minutes. `MARKET` sets, for each market level, the share of the value you keep and how far a sale moves prices. Trades are made at the price after the move, so trading in circles never makes a profit.

### Rivalry record

Each finished online war is saved in both players' browsers (local storage, no account). The score, fastest victory (quick wars have their own) and biggest battle show on the menu, in the lobby and at the end of a war. When two players link up, their pages swap any wars the other is missing, so clearing one browser doesn't lose the record as long as that player uses the same name. A yield in the first 3 minutes isn't counted, and practice games never are.

### Practice games

Each of the five computer lords can be played on Easy, Normal or Hard. The settings are in `LEVELS`, next to `RPAI`, and stay out of `RP` so they can't affect an online game. Your wins, losses and fastest victory against each lord, for each difficulty, are kept in your own browser, apart from the rivalry record. A yield in the first 3 minutes isn't counted.

If you change anything inside `RP` in `online.html`, raise the `RULES` number, so two different copies of the game refuse to play each other instead of drifting apart.

### The story of the war

When a war ends, both `online.html` and the solo game in `game.html` replay it on a small map with a list of what happened and a graph of the armies. In `game.html` the record is `S.rec`, kept in the save; it doesn't affect play. The two files have separate code for this. Two-realm duels in `game.html` don't have it.

## Working on the code together

- Make changes on a new branch and open a **pull request**, so the other person can look before it goes into `main`.
- Keep each change to one file where possible, since the files are large.
