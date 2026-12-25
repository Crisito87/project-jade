# Rune Jade — English Translation v1.0

[Download the patch ZIP](https://github.com/Crisito87/project-jade/releases/download/v1.0/Project_Jade_English_1.0.zip) · [Release page](https://github.com/Crisito87/project-jade/releases/tag/v1.0) · [Install](INSTALL.md)

English 1.0 is the first public Project Jade release. It is the exact disc image Cris approved, known during development as **v0.51**. Nothing in the game was changed for the new number.

## Automated checks

- The patch in the ZIP rebuilds the approved disc from the Japanese one, byte for byte, with the included installer and with xdelta3.
- 818 of the 504,150 sectors in track 3 differ from the Japanese disc. Every other sector, both other tracks, the audio and the movies are identical.
- A separate reader, written without the build tools, found all 3,208 catalog records on the finished disc.
- 82 regression tests pass.

## In the emulator

Flycast 2.7, offline, with scripted controller input:

- Start-up, loading a character, the front desk, mission choice, base camp, combat on Floor 1, the stairs to Floor 2, Back to Rutakas, and Save and Quit.
- The resulting save loaded on the Japanese disc, was saved there and loaded again in English. Level, EXP and gold matched and every VMU checksum was valid.
- Earlier builds covered the openings of all four classes, shops, the bank, Jade Craft, level-ups and Monster Cave down to Floor 5.

Some screens were shown by changing the emulator's memory or by calling a scene directly, such as gear with several effects, late story scenes and rare titles. Those checks prove how the text looks. They do not prove how a player gets there.

## Human acceptance

Cris played the game, reported display problems that were then corrected, and approved this image for release. This was a playtest and not a review of the Japanese. [Compatibility and limitations](KNOWN_ISSUES.md) lists what remains unverified.

## SHA-256

| File | SHA-256 |
|---|---|
| Japanese track03.bin · V1.027 | `d58316677ca9c5a1d301e862dd0b1acff49e1a56bb2adfe5414778163964112c` |
| English 1.0 patch | `5bb2d4e0e89c47080ad1beee30b030b02729c05a4359e7d37692cc57e5c578cf` |
| English 1.0 track03.bin | `b78ff6bb1dd7509c17f4e6d0e8c89143e195fee0d99903b4ce295b9061026741` |

The ZIP checksum is on the release page. See [credits and AI assistance](CREDITS.md) for the project's contributors.
