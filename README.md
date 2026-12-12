<p align="center"><img src="images/banner.png" width="512" alt="reVCS"></p>


---

### ☕ Support My Work

If you enjoy my projects, find them useful, or simply want to support what I do, consider buying me a coffee!

Every little bit helps me continue developing, improving, and sharing more projects with the community. It's greatly appreciated!

<a href="https://ko-fi.com/braden3ds" target="_blank">
  <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Buy Me a Coffee at Ko-fi" />
</a>


# reVCS for Nintendo 3DS

**Grand Theft Auto: Vice City Stories** running natively on the New Nintendo 3DS, with an
online free roam mode for up to 8 players.

reVCS is a fan project. It ships **no game data**: you convert your own copy of the PS2 game
with the converter on the release page. It isn't affiliated with or endorsed by Rockstar
Games or Take-Two Interactive.

**[Download the latest release](../../releases/latest)**

---

## Contents

- [Requirements](#requirements)
- [Installing](#installing)
- [Online](#online)
- [Files on the SD card](#files-on-the-sd-card)
- [How reVCS was made](#how-revcs-was-made)
- [Reporting bugs](#reporting-bugs)
- [Credits and licences](#credits-and-licences)

## Requirements

- A **New Nintendo 3DS, New 3DS XL or New 2DS XL** with custom firmware (Luma3DS). reVCS
  uses the New 3DS's extra memory and faster CPU; original 3DS/2DS models are not supported.
- An SD card with about **2 GB** free (the data is about 1.3 GB).
- To make the game data:
  - your own **Vice City Stories PS2 disc, US release (SLUS-21590)**, as an `.iso`;
  - a converted **reLCS** folder (Liberty City Stories for 3DS); reVCS borrows a few of LCS's
    engine files;
  - a Windows, macOS or Linux computer with about 10 GB free while it works, and an internet
    connection the first time.

## Installing

1. **Make the data.** Either way:
   - **REGTA Installer** (easiest): download `REGTA-Installer-reVCS-<your system>.zip`, open
     it, choose *Vice City Stories (reVCS)*, then your disc image, your reLCS folder and the
     SD card's `3ds` folder.
   - **Command line:** unzip `revcs-converter-<your system>.zip` and run, in that folder,
     ```sh
     revcs-converter VCS.iso path/to/relcs path/to/out/revcs
     ```
     (`./revcs-converter` on macOS and Linux). Its README has the details.

   The conversion takes an hour or more. If it's stopped, run it again: finished steps are
   skipped.
2. **Copy the folder** it writes (the installer does this for you) to the SD card as `sdmc:/3ds/revcs/`.
   `DATA`, `models` and the other folders go directly in it, not in a second `revcs` folder.
3. **Install the game**, either way:
   - **HOME Menu (CIA):** in FBI, choose *Remote Install → Scan QR Code* and scan the code
     below, or copy `revcs.cia` to the SD card and install it from FBI's file browser.
   - **Homebrew Launcher:** copy `revcs.3dsx` to `sdmc:/3ds/`.

<p align="center"><img src="images/revcs-cia-qr.png" width="220" alt="QR code for revcs.cia"><br>
<sub>revcs.cia (v1.1.2) for FBI's Remote Install</sub></p>

## Online

Choose **Online** on the lower screen's menu to host or join a room. Rooms can be public
(listed for everyone) or private (joined with a 6-digit code). The lobby only lets the newest
release host, and only players on the **same build** can play together; update when a new
release comes out.

Online free roam is its own persistent game: your money, rank, cars, properties and stats are
kept on the lobby server under an id created on first use. Features:

- up to 8 players, text chat, PvP, synced traffic, peds, cops and wanted levels;
- six job givers (deliveries, car thefts, hits, street races, hideout raids, VIP escorts) and
  vehicle side jobs (taxi, paramedic, vigilante, firefighter);
- races between players with entry fees, and bounties;
- crews of up to 4, with co-op jobs and heists split by the leader's cuts;
- cars to buy, garages, insurance, Pay 'n' Spray mods; safehouses and businesses with interiors
  you can invite others into;
- the map's key names every online icon, and tapping a key row sets a waypoint.

Cheats and the mod menu are off online.

## Files on the SD card

Everything lives in `sdmc:/3ds/revcs/`:

| File | What it is |
| --- | --- |
| `online_id.txt` | Your online identity (id and secret). **Keep it, and never share it**: anyone with it can play as you. Back it up to keep your online progress. |
| `lobby_url.txt` | Optional: one line with another lobby server's address. |
| `reVCS.ini` | Settings. |
| `boot.log` | The log of the last run; attach it to bug reports. |
| `noradiosity` | Optional, empty file: turns off VCS's radiosity glow. |
| `nooverbright` | Optional, empty file: buildings lit to 1x instead of the PS2's 2x. |
| `bikeseat.txt` | Optional: raises or lowers the rider on bikes (a number in cm). |

## How reVCS was made

Vice City Stories was never released on PC, so there was no PC version or source code to port
from. reVCS rebuilds the game for the 3DS from the PS2 release, through extensive reverse
engineering of the PS2 executable and its data formats.

### The engine

VCS runs on Rockstar Leeds' *Stories* engine, the same lineage as Liberty City Stories. reVCS
starts from the reverse-engineered re3/reVC code base, as adapted to LCS for the 3DS. It then
changes it where VCS differs from LCS. The changes were found by disassembling the US
executable `SLUS_215.90`, a MIPS R5900 binary that ships **without symbols**. Every function
used was identified by hand from its behaviour, its strings and its data tables. For example:

- the mission-script dispatcher `CRunningScript::ProcessOneCommand` (at 0x2560ec), with its
  table of member-function pointers at 0x4beaf0 (1,381 slots, 1,252 distinct handlers);
- the parameter readers at 0x254b90 and 0x254f70;
- the map-legend text table (at 0x112a14);
- the interior and building-swap queries (0x21b7a0 to 0x21b9b8).

The renderer is a 3DS backend for librw on the PICA200 GPU, written for this project family.
It has hand-written vertex shaders, ETC1 textures in the GPU's tiled layout, stereoscopic 3D,
and a frame pacing scheme that fits the New 3DS's 804 MHz ARM11 cores.

### Mission scripts

VCS's `MAIN.SCM` (1.9 MB: the main script and 101 missions) uses LCS's container, but its own
bytecode and its own command numbering:

- From command 33 on, the numbering differs. VCS drops LCS's separate local-variable variants,
  so `SCRIPT_NAME` is 568 in VCS but 937 in LCS.
- It adds a string constant type.
- It shifts every variable type by one.
- It has call frames that carry arguments and results.

The argument count of each of the 1,338 command handlers was recovered automatically:

1. A tool walks each handler's reachable machine code and counts the parameter reads it makes.
2. A second pass decodes all 252,211 instructions in the scripts, and corrects the 40 handlers
   that read parameters through their own helpers.

In the game, every VCS instruction is decoded and its parameters converted (models, handles,
weapon types, text labels). It is then rewritten into the equivalent engine instruction and
run by the engine's own handler. Commands VCS added were rebuilt from their disassembly,
including the building-swap interiors and its 104-slot local frames.

### Game data

The converter rebuilds VCS's PS2 data into the PC-style formats the engine loads. Each format
below was worked out from the files themselves and from the code that reads them:

- **World.** Each level arrives as a compressed `.LVZ` file. Its resource table and sector
  headers are decoded into DFF models, TXD textures and IDE/IPL placement files.
  - Buildings are PS2 VIF packet streams: int16 positions, 8-bit UVs and 5-bit prelighting.
  - Each sector sits on a 125 × 108.25 grid, with half-float bounding spheres.
  - Every building is re-expressed in the frame of its first instance.
- **`game.dat`.** The disc's compressed `GAME.DTZ` holds the game's resident tables. These are
  read straight from its memory image: object definitions, instances, the timecycle, zones,
  ped groups and colours, vehicle tables, collision, the path graph, water, fonts and menu
  textures.
- **Models and textures.** The resources in `GTA3PS2.IMG` are converted to DFF/TXD. Every
  texture is then pre-encoded to ETC1/ETC1A4 in the 3DS GPU's tiled layout, so the console
  doesn't have to do it.
- **Animations.** These are relocatable PS2 chunks of 40-byte animation headers with
  half-float keyframes (quaternion, time, translation), converted to IFP. The ped skeleton is
  matched to LCS's by bone tag and name hash.
- **Cutscenes.** `MOCAPPS2.IMG` holds each cutscene's spline camera tracks, scene script and
  animations, converted to the engine's `.cut`/`.dat`/`.ifp` formats.
- **Audio.** The radio, news and cutscene streams are PS-ADPCM, stereo-interleaved in 0x2000-byte
  blocks at 32 kHz. They are decoded and re-encoded as mono IMA ADPCM for the 3DS's DSP. The
  sound-effect banks are rebuilt with VCS's own sounds.

### Online

The online mode is new. VCS's PS2 ad-hoc multiplayer was not used. It has:

- its own UDP netcode, with state snapshots, an event channel and host migration;
- a lobby server running on Cloudflare Workers;
- a persistent profile store.

Because the story's scripts are paused in free roam, every online system is native C++ on top
of the engine: job givers, jobs, races, economy, crews and interiors.

## Reporting bugs

Open an issue with:

- what you were doing;
- your console model;
- the version shown on the online page (for example `1.1.2 <commit>`);
- `sdmc:/3ds/revcs/boot.log` from right after the problem.

For crashes, a photo of the crash screen helps.

## Credits and licences

- **re3 / reVC teams:** the reverse-engineered engine reVCS builds on.
- **aap:** librw, and librwgta's *Stories* format research. The converter downloads librwgta
  and builds it on your machine.
- **The REGTA 3DS ports:** the 3DS III/VC/LCS ports this project grew from.
- **Sanny Builder Library:** command names used by the converter. Not shipped.

Third-party code inside the release files, with each licence in [`licenses/`](licenses):

| Component | Licence |
| --- | --- |
| librw | MIT |
| LodePNG | zlib |
| libctru, citro3d | zlib |
| OpenAL Soft (3DS port) | GNU LGPL 2 |
| mpg123 (3DS port) | GNU LGPL 2.1 |
| rg_etc1 (in the converter) | zlib |
| Python, PyInstaller (converter, installer) | PSF; GPL 2 with bootloader exception |
| wasmtime (converter) | Apache 2.0 |
| certifi (converter) | MPL 2.0 |
| FFmpeg (converter, installer) | GNU GPL 2 or later |
| BusyBox (Windows converter) | GNU GPL 2 |

OpenAL Soft and mpg123 are linked statically. As the LGPL requires, `revcs-1.1.2-relink.zip`
holds the game's object files and a link script. With them you can relink reVCS against your
own modified build of either library; see `RELINK.md` inside it.

Grand Theft Auto and Vice City Stories are trademarks of Take-Two Interactive Software. reVCS
contains none of the game's data; you must own the game to use it.
