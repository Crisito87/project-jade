# Project Jade
*Rune Jade* (ルーンジェイド) · Dreamcast · Japan, 2000

[**Download English 1.0**](https://github.com/Crisito87/project-jade/releases/download/v1.0/Project_Jade_English_1.0.zip) · [Report a bug](https://github.com/Crisito87/project-jade/issues) · [Install](INSTALL.md) · [FAQ](FAQ.md) · [Known issues](KNOWN_ISSUES.md)

Pick up your license from the mayor, take a mission at the front desk and step through the gate to base camp. Below it, Monster Cave is waiting.

*Rune Jade* is Hudson Soft's action RPG for the Dreamcast. You choose a Knight, Mage, Monk or Ninja, each with a hometown and story of their own, and go down into dungeons for gold, gear and the Jade you set into it. It was sold as a network game, and it can also be played alone and offline.

Project Jade is a free, unofficial English fan translation. You'll need **your own copy of the Japanese Dreamcast disc, T-14304M**. The download contains a patch, a small installer and documentation.

## Screenshots

These images come from the approved English disc, captured at its native 640 × 480.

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

## Status at a glance

| Area | English 1.0 |
|---|---|
| Text | The stories of all four classes, townsfolk, tutorials, missions, items, spells, menus, VMU messages, 1,473 character titles and the staff roles in the credits |
| Graphics | Menu headings, spell names, equipment tabs and lobby labels, plus the menus of the Dream Passport browser on the disc |
| Kept in Japanese | Staff and player names, the kana keyboards, guild emblems and the text the game sends over the network |
| Original presentation | Opening movie, music, voices and artwork preserved |
| Gameplay | Combat, items, dungeons and saves work as in the Japanese game. Two starting settings differ. [Details](CHANGELOG.md) |
| Verification | All 3,208 catalog records read back from the finished disc. [Release notes](RELEASE_NOTES.md) |
| Compatibility | Flycast 2.7, offline. Saves move both ways between the Japanese and English discs. [Other setups and limits](KNOWN_ISSUES.md) |
| Human acceptance | Cris played the game and approved this exact disc image. A real Dreamcast, online play and complete playthroughs remain unverified. |

## Download

**[Project_Jade_English_1.0.zip](https://github.com/Crisito87/project-jade/releases/download/v1.0/Project_Jade_English_1.0.zip)** · [Release page and ZIP checksum](https://github.com/Crisito87/project-jade/releases/tag/v1.0)

Choose the named ZIP under **Assets**. GitHub's automatic source archives omit the patch.

## Installation and verification

1. Start from a three-track GDI of the Japanese disc. Only `track03.bin` changes.
2. Run the installer, or apply the xdelta patch to `track03.bin` yourself.
3. Check the new track and open the new GDI. [Step-by-step guide](INSTALL.md)

| track03.bin | SHA-256 |
|---|---|
| Japan · V1.027 | `d58316677ca9c5a1d301e862dd0b1acff49e1a56bb2adfe5414778163964112c` |
| English 1.0 | `b78ff6bb1dd7509c17f4e6d0e8c89143e195fee0d99903b4ce295b9061026741` |

## AI assistance

Cris directed the work, played the builds and made the final decisions. The project used AI extensively. **OpenAI Codex** and **Claude (Anthropic)** did the Japanese-to-English translation, reverse engineering, programming, graphical lettering and automated testing. **Íris (ChatGPT / OpenAI)** supported planning, localization strategy and QA coordination.

The translation received separate AI-assisted reviews against the Japanese. There has been no independent human Japanese-language review.

## Credits and licence

[Contributors](CREDITS.md) · [Rights and licensing](LICENSES.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## Bug reports

Open [GitHub Issues](https://github.com/Crisito87/project-jade/issues), choose **New issue** and use **Bug report**. Include your setup, class, place and the steps to reproduce the issue. A screenshot helps. Please keep disc images, BIOS files, saves and personal information out of reports.

*Project Jade is an unofficial, non-commercial fan project. It is independent of Hudson Soft, Konami, Sega and the game's other rights holders. No endorsement is implied.*
