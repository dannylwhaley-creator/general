# Melee / Slippi reference (read only for replay-analysis work)

Sources: our paused Melee Dashboard (Desktop\ClaudeMelee\MeleeDashboard\docs) and TheMAGI
(github.com/Bloodshed-Rain/TheMAGI, MIT, Electron + React + slippi-js 9 + better-sqlite3, v1.19.0).
Before building a Melee tool, check whether TheMAGI already does it (stats, trends, rivals, replay clips,
Playback queue, OBS hooks, live "Cornerman" stats, MCP server).

## slippi-js gotchas
- `conversion.playerIndex` = the VICTIM; `conversion.moves[].playerIndex` = the attacker.
  "Conversions I landed" = conversions where `playerIndex === opponentIndex`.
- `overall.openingsPerKill`: count = openings, total = kills. `damagePerOpening`: count = damage, total = openings.
- `didKill` on a conversion = victim lost a stock during it; not proof of a named finisher by itself.
- Move ids (`lastAttackLanded`): 50/51 getup attack, 52 pummel, 53-56 f/b/u/d throw, 61/62 ledge attack.
  A grab never appears in a conversion (no damage); the pummel/throw after it is the evidence.
- Inputs: `pre.joystickX/Y`; positions: `post.positionX/Y`.
- Reuse slippi-js stats/ConversionComputer and test equality, rather than re-deriving.
- Watcher: wait until the .slp file size is stable (~500 ms) before parsing.

## Accuracy rule (from TheMAGI)
Name a technique only when every condition is proven from frame data (e.g. waveshine needs the wavedash out of
shine, not just shine then a hit). Otherwise describe the observed sequence. TheMAGI's docs/melee-accuracy.md
lists its detector definitions and known approximations; read it before writing a new detector.

## Paths / tools on Danny's PC
- Replays: C:\Users\danny\OneDrive\Documents\Slippi. Connect code FROS#133.
- Playback Dolphin + ISO paths come from %APPDATA%\Slippi Launcher settings.
- Playback queue = Slippi comm JSON `mode: queue`, launched with `-i <json> -e <iso>`.
- start.gg API: token bucket under 80 requests / 60 s.
