# Notices

reVCS is distributed as compiled files only. It includes the third-party components below,
under their licences (full texts in `licenses/`):

- **librw**: Copyright (c) 2014 aap. MIT licence.
- **LodePNG**: Copyright (c) 2005-2020 Lode Vandevenne. zlib licence.
- **libctru**: the libctru contributors. zlib licence.
- **citro3d**: Copyright (C) 2014-2018 fincs. zlib licence.
- **OpenAL Soft** (3DS port): GNU Library General Public License 2 (or later).
- **mpg123** (3DS port): Copyright (c) 1995-2020 by Michael Hipp and others. GNU Lesser
  General Public License 2.1.
- **rg_etc1** (converter only): Rich Geldreich. zlib licence; the notice is
  in its source files.

## LGPL relinking

OpenAL Soft and mpg123 are linked into reVCS statically. Each release carries
`revcs-<version>-relink.zip`. It holds every object file the game is linked from, without
debug information, and a `link.sh` script. With it you can relink the game against your own
modified version of either library. The sources of the 3DS ports of both libraries are at
https://github.com/yaboimanguy-a11y/regta-3ds-megapatch-vcs (`common/openal-soft-ctr`,
`common/mpg123-ctr`).

## Trademarks

Grand Theft Auto and Vice City Stories are trademarks of Take-Two Interactive Software, Inc.
reVCS is an unofficial fan project, not affiliated with or endorsed by Rockstar Games or
Take-Two. It contains no game data.
