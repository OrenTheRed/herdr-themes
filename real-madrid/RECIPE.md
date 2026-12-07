# Real Madrid for Herdr

Your coding agents as Real Madrid players. Two layouts: **RMA** keeps the normal Herdr
window in Real Madrid colors, **RMA-Stadium** puts the whole squad on a pitch.

![RMA-Stadium](preview.png)

![RMA](preview-classic.png)

## What you see

**RMA-Stadium**, top to bottom:

1. **The pitch**: a night stadium at Santiago Bernabéu, floodlights, stands, roof and seats in
   Real Madrid colors, fans and flags in the kit. Top left the stadium name, a scoreboard
   (RMA goals-VAR against the shown space), top right the counts. One player per agent,
   with its shirt number, name, space and tab.
2. **The bar**: every space, then the shown space's tabs, as chips you click; the player you're
   looking at; the keys.
3. **The bench**: the shown tab's terminals, each header naming its player and status.

**RMA**: Herdr's own window with the agents list titled "Los Blancos": each agent wears
the Real Madrid jersey with a shirt number and a player's name; keepers wear their own kit.

## How it behaves

| Status | Stadium | Classic |
| --- | --- | --- |
| working | runs left and right with the ball at its feet | jersey jogs, a ball rolls on a small pitch |
| blocked | jumps under a "VAR · program" bubble with a yellow card | `VAR` tag |
| done | celebrates, arms up, "GOOOL!" | `GOL` tag |
| idle | stands, breathing | ring |

- The agent you're looking at stands in a floodlight beam with the captain's armband and a
  bouncing marker. Agents in the shown tab wear a bright name tag; the rest are dimmed.
- The agent behind a player (Claude Code, Codex, ...) is its shirt sponsor: a badge next to the
  jersey in the list, and on the shirt, the name tag and the ad boards in the stadium, with the
  number of players of each agent (in a short block the boards move to the top right).
- Click a player to show its agent, or a chip in the bar to show a space or tab. Keys:
  `⌘⌥[` `⌘⌥]` space, `⌘⇧[` `⌘⇧]` tab, `⌘[` `⌘]` player.
- Each agent keeps its player while it lives; the first agent gets Mbappé.
  Keepers: Courtois (1), Lunin (13).

## Install

Copy into your Herdr app home (`~/.config/herdr-app`, or `$HERDR_APP_HOME`) only names that are free:
`layouts/RMA.json`, `layouts/RMA.svg`, `layouts/RMA-Stadium.json`, `layouts/RMA-Stadium.svg`,
`themes/RMA.json`, `mods/real-madrid-agents/`, `mods/real-madrid-stadium/`. Or from the repo root:

```sh
./install.sh real-madrid
herdr-app check ~/.config/herdr-app/mods/real-madrid-stadium
herdr-app do layout.switch '{"name":"RMA-Stadium"}'
```

## What it cannot do yet

- Players stand in up to three rows of up to six; with many agents in a narrow window the last
  ones can pass the right edge.
- On a very short pitch block the stadium name and counts move into the scoreboard.

## Squad

2026-27 season squad and shirt numbers (as of 2 September 2026), from Wikipedia '2026-27 Real Madrid CF season' (https://en.wikipedia.org/wiki/2026%E2%80%9327_Real_Madrid_CF_season), read 2026-12-07. Edit `squad` in `teams/real-madrid.json` and run `./install.sh --update real-madrid`.
