# Compatibility and known limitations

## Supported edition

English 1.0 requires the Japanese Dreamcast edition of *Rune Jade*, **T-14304M · V1.027**, in the [verified three-track GDI layout](INSTALL.md).

## Compatibility

| Environment | Status |
|---|---|
| Flycast 2.7 | Offline play tested at 640 × 480. The English GDI and a lossless CHD conversion both started successfully. |
| Saves | Save and load verified in both directions between the Japanese and English discs in Flycast. Back up the VMU before switching editions. |
| Dreamcast hardware | The published image has not been verified on an original console. Optical drive emulators, video cables and physical VMUs remain unverified. |
| Network features | Online multiplayer and Dream Passport connections to live services remain untested. The translation preserves the original network behavior. |
| RetroAchievements | Compatibility remains untested. |

An earlier hardware test with a wireless controller adapter produced missing or unformatted VMU warnings despite the console reporting 200 free blocks. The cause remains unknown. English 1.0 retains the Japanese game’s VMU detection logic.

## Text and artwork

- Long equipment names such as **Leather Shield** and **Titanium Shield** can wrap in Items. The longest names can extend slightly beyond the Gear window.
- Long character titles use tighter spacing or narrower letters. Item pickup messages remain visible for about 15 seconds, as in the Japanese game.
- Some weapon, character and place names have uncertain readings, including the weapons Nagato and Masamne.
- Staff names, Japanese name entry, guild emblems, a shop ledger, some background lettering and shared network text retain the original Japanese.
- Three Japanese graphics have uncertain in-game use. These are a House tile, a disconnected-device icon and a network notice. Two bank dialogue passages and one mission passage also remain in Japanese. No direct references to those passages were identified.

## Review coverage

Some late scenes were inspected through text review or direct display in the emulator. Complete playthroughs of all four stories remain unverified. The [release notes](RELEASE_NOTES.md) describe the testing and AI-assisted review. There has been no independent human Japanese-language review.

[Report a translation or display issue](https://github.com/Crisito87/project-jade/issues)
