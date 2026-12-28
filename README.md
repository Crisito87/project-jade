# Project Jade
*Rune Jade* (ルーンジェイド) · Sega Dreamcast · Japan, 2000

[**BPS**](https://github.com/Crisito87/project-jade/releases/download/v1.0/Project_Jade_English_1.0_Track03.bps) · [**xdelta3/VCDIFF**](https://github.com/Crisito87/project-jade/releases/download/v1.0/Project_Jade_English_1.0_Track03.xdelta) · [SHA-256](https://github.com/Crisito87/project-jade/releases/download/v1.0/Project_Jade_English_1.0_Track03_SHA256SUMS.txt) · [Report a bug](https://github.com/Crisito87/project-jade/issues) · [Install](INSTALL.md) · [FAQ](FAQ.md) · [Known issues](KNOWN_ISSUES.md)

**Project Jade English 1.0** is a free English translation of Hudson Soft’s Dreamcast action RPG *Rune Jade*. Each of the four playable classes has a distinct hometown and story. The game supports offline single-player missions, dungeon exploration and equipment customization with Jades.

This release preserves the original gameplay and save format. The experimental Enhanced edition is separate and private.

Choose **one** patch. Both produce the same complete image, byte for byte. The direct xdelta is identical to the one in the original ZIP. No installer is required.

## Screenshots

English 1.0 · Native Dreamcast resolution, 640 × 480.

<table>
<tr>
<td width="50%" align="center"><img src="images/title.png" alt="Rune Jade title screen with Play and Site" width="100%"><br><sub>Title screen</sub></td>
<td width="50%" align="center"><img src="images/character.png" alt="A level 2 Knight's stats beside the save slots and a menu with Play, Choose Another and Delete Character" width="100%"><br><sub>Your characters</sub></td>
</tr>
<tr>
<td align="center"><img src="images/front-desk.png" alt="The Town Hall clerk says: The mayor says you're off to Monster Cave, yes?" width="100%"><br><sub>The front desk in Rutakas</sub></td>
<td align="center"><img src="images/help-menu.png" alt="Borg asks: Have any questions? Ten topics are listed, from Front Desk to A.K.A." width="100%"><br><sub>Ask Borg for advice</sub></td>
</tr>
<tr>
<td align="center"><img src="images/missions.png" alt="The Missions board with Monster Cave selected and a Confirm prompt" width="100%"><br><sub>Choose a mission</sub></td>
<td align="center"><img src="images/combat.png" alt="A Knight fights a crowd of purple monsters on Floor 1" width="100%"><br><sub>Floor 1 of Monster Cave</sub></td>
</tr>
<tr>
<td align="center"><img src="images/items.png" alt="The Items list with Magic Dew selected and its description, Restores MP" width="100%"><br><sub>Items</sub></td>
<td align="center"><img src="images/pause.png" alt="The Pause menu with Save and Quit, Map, Controls and Idle Limit" width="100%"><br><sub>Pause menu</sub></td>
</tr>
</table>

## Gameplay video

[Watch the official English 1.0 gameplay showcase](https://youtu.be/u1-9EZj8w_Y). Recorded in Flycast with scripted controller inputs, original game audio and no commentary. The video follows a new Knight from Rutakas into Monster Cave and shows a save and reload.

## Status at a glance

| Area | English 1.0 |
|---|---|
| Translation | Four class stories, missions, tutorials, menus, item and spell text, character titles and VMU messages |
| Graphics | Menu headings, equipment tabs, spell names, lobby labels and on-disc Dream Passport menus |
| Original presentation | Opening movie, music, voices and original artwork preserved apart from localized lettering |
| Japanese retained | Staff names, Japanese name entry, guild emblems, some background lettering and shared network text |
| Controls | New characters start on Type B. Keyboards open on ABC. Type A and Japanese keyboard pages remain available. |
| Compatibility | Offline play in Flycast 2.7. Save transfers verified in both directions with the Japanese edition. |
| Human testing | Human playtesting and final release acceptance were completed. |
| Coverage limits | Original hardware, online play, RetroAchievements and complete playthroughs of all four stories remain unverified. |

## Download

**[Project_Jade_English_1.0.zip](https://github.com/Crisito87/project-jade/releases/download/v1.0/Project_Jade_English_1.0.zip)** · [GitHub release](https://github.com/Crisito87/project-jade/releases/tag/v1.0) · [Release notes](RELEASE_NOTES.md)

The ZIP contains the xdelta patch, a Python installer and documentation. GitHub’s automatic source archives omit the patch. A copy of the Japanese game is required.

## Installation and verification

1. Start with the Japanese three-track GDI, **T-14304M · V1.027**. Back up the VMU.
2. Apply the BPS with Floating IPS or the xdelta with Delta Patcher to a copy of `track03.bin`. Keep the original filename in a separate folder.
3. Verify the English track against the SHA-256 below. Keep all three tracks beside the GDI and open the English GDI in the emulator.

[Installation guide and full disc hashes](INSTALL.md)

| File | SHA-256 |
|---|---|
| Release ZIP | `a11cec883073898b46e9804fa322b9dcde23dc777433147e0517b0d26227d173` |
| English 1.0 xdelta patch | `5bb2d4e0e89c47080ad1beee30b030b02729c05a4359e7d37692cc57e5c578cf` |
| Japanese `track03.bin` · V1.027 | `d58316677ca9c5a1d301e862dd0b1acff49e1a56bb2adfe5414778163964112c` |
| English `track03.bin` · 1.0 | `b78ff6bb1dd7509c17f4e6d0e8c89143e195fee0d99903b4ce295b9061026741` |

## Compatibility and known limitations

Offline testing covered missions, combat, saving and loading. Some long equipment names may wrap or extend beyond the Gear window. A small number of Japanese graphics and dialogue passages have uncertain in-game use. [Compatibility and known limitations](KNOWN_ISSUES.md) describes these cases and the limits of testing.

## AI assistance

Project Jade used extensive AI assistance. OpenAI Codex and Claude (Anthropic) contributed to Japanese-to-English translation, reverse engineering, programming, graphics, testing and documentation. Íris (ChatGPT / OpenAI) supported project planning, localization strategy and test coordination.

Separate AI-assisted reviews compared the English text with the Japanese original. The translation has not undergone independent human Japanese-language review.

## Credits and licence

**Cris** — Project Lead & Localization Director

[Full credits](CREDITS.md) · [Rights and licensing](LICENSES.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## Bug reports

Use the **Bug report** template in [GitHub Issues](https://github.com/Crisito87/project-jade/issues). Include the game version, hardware or emulator, character class, location and steps to reproduce the issue. A screenshot can help identify a display problem. Omit disc images, BIOS files, saves and personal information.

*Project Jade is an unofficial, non-commercial fan translation. It is independent of Hudson Soft, Konami, Sega and the other rights holders. No endorsement is implied.*
