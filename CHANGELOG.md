# Changelog

## 1.0.1

**Fixes**
- The game no longer quits to the HOME Menu after a long session when it loads a large model
  (for example walking into a business). When the main memory is too fragmented for a big
  block, the block now comes from spare graphics memory.
- Removed the dance party, which froze the game while its animations loaded.

**New**
- Smoking: a **Smoke** row on the home menu, and a smoking lounge in place of the dance spot.
  Other players in the room see you smoke.
- Online chat is typed on a keyboard on the lower screen, so the game keeps running while you
  type.

1.0 and 1.0.1 players can't join each other's rooms; update to play together.

## 1.0

The first public release.

**The game**
- Vice City Stories' map, peds, traffic, vehicles, weapons, radio and cutscenes, converted from
  your own PS2 disc.
- The story's mission scripts run through reVCS's VCS-to-engine command translation. Commands
  it doesn't support yet are skipped, so some missions may misbehave.
- Empire sites show the built business buildings once they're yours.
- 3D on the top screen. The lower screen is a touch home menu: cash, health, weapon, a live
  radar, stats, the latest objective, and Map / Stats / Settings / Online / Save Game.
- A full touch map, with waypoints, the GPS route, and an icon key you can tap.

**Online free roam (up to 8 players)**
- Public and private rooms, join by code, host migration, chat.
- A persistent profile: money, rank, cars, properties, stats.
- Six job givers, vehicle side jobs, races between players, bounties.
- Crews, co-op jobs and heists with cuts.
- Cars, garages, insurance and Pay 'n' Spray mods; safehouses (the Diaz estate included) and
  businesses with interiors.

**Known issues**
- Some story missions may stop or skip steps where a command isn't supported yet.
- Online features have had limited testing with full rooms. Please report problems with your
  `boot.log`.
