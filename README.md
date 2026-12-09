# Super Smash Bros. Wii U Amiibo Archive

A private archival collection of amiibo `.bin` dumps, kept as a personal backup for future reference and use with compatible amiibo software or emulators.

> **Privacy note:** This repository is intended to remain private. It contains binary amiibo dump files, not just a list of filenames. Do not make the repository public or redistribute the dump files.

## Overview

The archive supplied for this README contains **58 binary files**:

- **52** amiibo from the *Super Smash Bros.* amiibo series.
- **6** amiibo from the *Super Mario* amiibo series.
- Every `.bin` file in the supplied archive is **540 bytes**.
- The files are stored under the `Smash Bros Wii U/` folder.

The numbers at the beginning of the filenames (`0` through `57`) are this archive's own inventory numbers. They are not Nintendo product numbers or amiibo serial numbers.

## Repository layout

```text
.
├── README.md
└── Smash Bros Wii U/
    ├── 0 - Super Smash Bros. - Mario (...).bin
    ├── 1 - Super Smash Bros. - Peach (...).bin
    ├── ...
    └── 57 - Super Mario Bros. - Bowser (...).bin
```

The filenames also include descriptive region, game-series, and figure labels. These labels are useful for browsing, but the embedded amiibo identifier is the better way to identify which character a file represents.

## Character identity check

The files were checked using the 8-byte amiibo identifier stored at offsets `0x54` through `0x5B` of each 540-byte dump. Those identifiers were compared with a reference amiibo database to determine the character and, where applicable, the variant.

**Important:** This check verifies the character/variant indicated by the embedded identifier. It does **not** decrypt or validate every protected portion of the dump, prove that every byte is intact, or guarantee compatibility with every emulator or game. The files have not all been individually tested in an emulator.

### Filename corrections to make

The following existing filenames do not describe the character identified inside the file. Rename the files as shown; renaming does not alter the binary dump itself.

| Archive number | Current character label | Correct character label |
|---:|---|---|
| `22` | Link | **Toon Link** |
| `23` | Zelda | **Sheik** |
| `25` | Mario | **Dr. Mario** |
| `29` | Samus | **Zero Suit Samus** |
| `33` | Mii | **Mii Brawler** |
| `34` | Mii | **Mii Swordfighter** |
| `35` | Mii | **Mii Gunner** |

### Recommended filename clarifications

These are not additional character-identity mismatches; they make the names more descriptive or closer to the amiibo database's display names.

| Archive number | Existing label | Recommended label |
|---:|---|---|
| `19` | Rosalina | **Rosalina & Luma** |
| `27` | Ganon | **Ganondorf** |
| `45` | Mr. G&W | **Mr. Game & Watch** |
| `46` | R.O.B. | **R.O.B. - Famicom** |
| `51` | R.O.B. | **R.O.B. - NES** |

Keep the archive number and the rest of each filename's descriptive structure when renaming. The labels above are the character/variant portion of the filename, not a request to change the underlying `.bin` data.

## Verified inventory

This table lists the character indicated by each file's embedded amiibo identifier. It is the identity reference for the files in this archive, even where the current filename uses a shortened or incorrect character label.

| Archive number | Verified character / variant | Amiibo series |
|---:|---|---|
| `0` | Mario | Super Smash Bros. |
| `1` | Peach | Super Smash Bros. |
| `2` | Yoshi | Super Smash Bros. |
| `3` | Donkey Kong | Super Smash Bros. |
| `4` | Link | Super Smash Bros. |
| `5` | Fox | Super Smash Bros. |
| `6` | Samus | Super Smash Bros. |
| `7` | Wii Fit Trainer | Super Smash Bros. |
| `8` | Villager | Super Smash Bros. |
| `9` | Pikachu | Super Smash Bros. |
| `10` | Kirby | Super Smash Bros. |
| `11` | Marth | Super Smash Bros. |
| `12` | Luigi | Super Smash Bros. |
| `13` | Diddy Kong | Super Smash Bros. |
| `14` | Zelda | Super Smash Bros. |
| `15` | Little Mac | Super Smash Bros. |
| `16` | Pit | Super Smash Bros. |
| `17` | Lucario | Super Smash Bros. |
| `18` | Captain Falcon | Super Smash Bros. |
| `19` | Rosalina & Luma | Super Smash Bros. |
| `20` | Bowser | Super Smash Bros. |
| `21` | Bowser Jr. | Super Smash Bros. |
| `22` | Toon Link | Super Smash Bros. |
| `23` | Sheik | Super Smash Bros. |
| `24` | Ike | Super Smash Bros. |
| `25` | Dr. Mario | Super Smash Bros. |
| `26` | Wario | Super Smash Bros. |
| `27` | Ganondorf | Super Smash Bros. |
| `28` | Falco | Super Smash Bros. |
| `29` | Zero Suit Samus | Super Smash Bros. |
| `30` | Olimar | Super Smash Bros. |
| `31` | Palutena | Super Smash Bros. |
| `32` | Dark Pit | Super Smash Bros. |
| `33` | Mii Brawler | Super Smash Bros. |
| `34` | Mii Swordfighter | Super Smash Bros. |
| `35` | Mii Gunner | Super Smash Bros. |
| `36` | Charizard | Super Smash Bros. |
| `37` | Greninja | Super Smash Bros. |
| `38` | Jigglypuff | Super Smash Bros. |
| `39` | Meta Knight | Super Smash Bros. |
| `40` | King Dedede | Super Smash Bros. |
| `41` | Lucina | Super Smash Bros. |
| `42` | Robin | Super Smash Bros. |
| `43` | Shulk | Super Smash Bros. |
| `44` | Ness | Super Smash Bros. |
| `45` | Mr. Game & Watch | Super Smash Bros. |
| `46` | R.O.B. - Famicom | Super Smash Bros. |
| `47` | Duck Hunt | Super Smash Bros. |
| `48` | Sonic | Super Smash Bros. |
| `49` | Mega Man | Super Smash Bros. |
| `50` | PAC-MAN | Super Smash Bros. |
| `51` | R.O.B. - NES | Super Smash Bros. |
| `52` | Mario | Super Mario |
| `53` | Luigi | Super Mario |
| `54` | Peach | Super Mario |
| `55` | Yoshi | Super Mario |
| `56` | Toad | Super Mario |
| `57` | Bowser | Super Mario |

## File handling and backup notes

- **Preserve the originals.** Keep an untouched copy of each dump somewhere separate from this repository.
- **Do not edit the binary files in a text editor.** Their contents are binary data, not readable text.
- **Renaming is safe for the data.** Changing a filename does not change the bytes inside the `.bin` file.
- **Avoid accidental replacement.** When updating the repository, compare file sizes or SHA-256 checksums before replacing existing dumps.
- **Keep the repository private.** Anyone with access to a repository containing these files may be able to download the dumps.
- **Use only compatible software.** Emulator and game support varies; a correct character ID alone is not a compatibility guarantee.

## Scope and limitations

This archive is a personal collection of the 58 files present in the supplied ZIP. It should not be described as every amiibo ever released, or as a complete list of every *Super Smash Bros.* amiibo release. The six files numbered `52`–`57` belong to the *Super Mario* amiibo series and are included alongside the *Super Smash Bros.* series files.

The inventory is based on the embedded amiibo identifiers and the contents of this archive. It does not certify the physical figures, the history or ownership of the dumps, their full cryptographic validity, or their behavior in a particular emulator, game, console, or firmware version.

## Trademarks and affiliation

Nintendo, amiibo, Super Smash Bros., Super Mario, and the character names and related marks are the property of their respective owners. This is an independent personal archive and is **not affiliated with, endorsed by, or sponsored by Nintendo**.

The repository is intended only as a private backup of data dumped from figures in the owner's collection. Follow applicable laws and the terms of any software or service used with these files.

## Audit information

- Archive inspected: `Smash Bros Wii U.zip`
- Files inspected: `58`
- File type: `.bin`
- File size observed: `540 bytes` each
- Identity field checked: bytes `0x54`–`0x5B`
- Character-label mismatches identified: `7`
- Additional filename clarifications recommended: `5`
- Emulator compatibility testing: not performed

---

*Maintained as a private personal backup. Update this README whenever files are added, removed, renamed, or re-verified.*
