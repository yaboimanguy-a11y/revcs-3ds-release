# Changelog

## 1.1.3

- Fixed New Game staying on a black screen for good after loading. Every version from 1.0.2
  to 1.1.2 had this, whatever data you used; loading a save was fine. A later story mission
  could have stopped the same way.
- Fixed a crash after picking New Game while already in a game.
- Fixed a crash when a parked quad appeared nearby.

Only the game changed: update `revcs.3dsx` or `revcs.cia`. If you made your data with 1.1 or
later, you don't need to make it again.

1.1.2 and 1.1.3 players can't join each other's rooms; update to play together.

## 1.1.2

**Black screens**
- The game now says what is wrong when its data is missing, incomplete or in the wrong folder.
  Before, most of these were a black screen or a silent return to the HOME Menu.
- The installer puts the data in the right place whichever folder you pick: the SD card, its
  `3ds` folder (also when it shows as `3DS`), or `3ds/revcs` itself.

**Making the data**
- The Linux converter and installer work. A library was missing from every earlier Linux zip.
- The converter checks its own files and tools, the disc image and the reLCS folder before it
  starts, and names any file that is missing or damaged.
- Half-finished work from an older converter is no longer reused. If you still hear static
  after updating from data made by hand with 1.0 or 1.0.1, make the data again.
- A step that fails stops the conversion instead of carrying on with files missing.

If your game runs, you don't need to make the data again: data from 1.1 and 1.1.1 is fine.

1.1.1 and 1.1.2 players can't join each other's rooms; update to play together.

## 1.1.1

- Fixed being unable to drive Marty's truck after the store scene in the first mission with
  Marty (getting out and back in worked around it). The same could happen wherever a mission
  seats you in a car.

1.1 and 1.1.1 players can't join each other's rooms; update to play together.

## 1.1

**Fighting**
- Fist fights and melee work much more like the original: punch combos, chained swings with
  bats and similar weapons, a shove with long guns, and handguns that simply fire up close.
- Pedestrians pick far fewer fights. Most run; bumping into someone only sets off a hothead.
- Lock-on prefers whoever is attacking you.

**Fixes**
- Less delay before the detailed world replaces the far models when you drive fast.
- Far models no longer show over Phil's building.
- Cutscene speech no longer stutters and falls behind the picture.
- Mission cars keep their route when a mission repeats the same order, and rejoin the road
  when their order changes.
- Many more mission script commands behave as in the original.
- Interiors keep their surroundings loaded. (Needs the data made again with the 1.1
  converter or installer.)

1.0.2 and 1.1 players can't join each other's rooms; update to play together.

## 1.0.2

**Easier to install**
- The **REGTA Installer** now makes the reVCS data too: pick your VCS disc image and reLCS
  folder, pick the SD card, and it does the rest. For Windows, macOS and Linux.
- The command-line converter is now one program for Windows, macOS and Linux, with nothing
  else to install (no WSL, Node.js, Python or Homebrew packages).

**Fixes**
- Fixed a crash when a mission character's partner was pulled into the seat another mission
  character was in (seen in Phil's missions).
- Mission cars in chases follow the roads again instead of driving into the same wall over
  and over: some stretches of road weren't joined to the rest, so no route reached them.
  (Needs the data made again with the 1.0.2 converter.)
- Vic shows up in cutscenes in every outfit (he was invisible in Marty's first mission).
  (Needs the data made again.)
- Removed **Save Game** from the lower screen's menu, which could break the game. Save at a
  safehouse as usual.

**New**
- **Actions** on the lower screen's menu, in place of Smoke: smoke, phone call, hands up,
  crouch, cower, catch your breath, chat, look around, scratch your head, flip off. Move or
  press a button to stop. Other players in an online room see them.
- **L3 and R3** buttons on the lower screen's home menu, for the controls that need them.
- Gang members and mission characters lean out of the window when they shoot from a car.

1.0.1 and 1.0.2 players can't join each other's rooms; update to play together.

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
