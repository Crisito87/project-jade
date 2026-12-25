# Rune Jade — English Translation v1.0

Sega Dreamcast · Japanese edition T-14304M · V1.027 · 25 December 2026

[Download the ZIP](https://github.com/Crisito87/project-jade/releases/download/v1.0/Project_Jade_English_1.0.zip) · [Release and screenshots](https://github.com/Crisito87/project-jade/releases/tag/v1.0) · [Installation](INSTALL.md) · [Known issues](KNOWN_ISSUES.md)

## Translation features

- English story dialogue for the Knight, Mage, Monk and Ninja, including town conversations, tutorials and mission objectives.
- English menus, equipment descriptions, spell names, VMU messages and 1,473 character titles.
- Localized menu graphics, lobby labels and on-disc Dream Passport menus.
- Proportional English text using the original game font, with adjusted spacing and window layouts.

English 1.0 preserves the original combat, movement, progression, item statistics and save format. New characters start with control Type B. The on-screen keyboard opens on ABC. Both control layouts and Japanese input remain available. See the [changelog](CHANGELOG.md).

## Installation

Extract the release ZIP and follow the [installation guide](INSTALL.md) for the three-track Japanese GDI. The installer creates a separate English copy. Manual installation with xdelta3 changes only `track03.bin`.

## Compatibility and testing

Human playtesting and final release acceptance were completed.

Offline testing in Flycast 2.7 used scripted controller input to load a character, select a mission, enter Monster Cave, fight on the first floor, reach the second floor, return to town and save. An English save loaded on the Japanese disc, was saved there and loaded again in English. Level, EXP and gold matched. All nine VMU file checksums were valid.

Additional testing during development covered all four class openings, shops, banking, Jade Craft and later dungeon floors. Some late scenes and rare titles were inspected directly in the emulator using controlled test conditions. These checks established how the text appeared on screen. Complete playthroughs of all four routes remain unverified.

## Verification

The packaged installer and xdelta3 each reproduced the approved English disc data byte for byte. Only 818 of the 504,150 sectors on track 3 changed. The other two tracks, audio and movies match the Japanese release. A separate check confirmed all 3,208 cataloged translation records on the English disc.

| File | SHA-256 |
|---|---|
| Release ZIP | `a11cec883073898b46e9804fa322b9dcde23dc777433147e0517b0d26227d173` |
| English 1.0 xdelta patch | `5bb2d4e0e89c47080ad1beee30b030b02729c05a4359e7d37692cc57e5c578cf` |
| Japanese `track03.bin` · V1.027 | `d58316677ca9c5a1d301e862dd0b1acff49e1a56bb2adfe5414778163964112c` |
| English `track03.bin` · 1.0 | `b78ff6bb1dd7509c17f4e6d0e8c89143e195fee0d99903b4ce295b9061026741` |

## Known limitations

Physical Dreamcast hardware, online services and RetroAchievements remain unverified for English 1.0. Long equipment names can wrap or overrun the Gear window. Some Japanese text is intentionally preserved, and the use of several remaining graphics and dialogue passages is uncertain. See [known issues](KNOWN_ISSUES.md).

## Credits

**Cris** — Project Lead & Localization Director

[Contributors and acknowledgments](CREDITS.md) · [Rights and licensing](LICENSES.md)

## AI assistance

Project Jade used extensive AI assistance. OpenAI Codex and Claude (Anthropic) contributed to Japanese-to-English translation, reverse engineering, programming, graphics, testing and documentation. Íris (ChatGPT / OpenAI) supported project planning, localization strategy and test coordination.

Separate AI-assisted reviews compared the English text with the Japanese original. The translation has not undergone independent human Japanese-language review.

*Project Jade is an unofficial, non-commercial fan translation. It is independent of Hudson Soft, Konami, Sega and the other rights holders. No endorsement is implied.*
