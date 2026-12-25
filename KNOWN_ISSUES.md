# Compatibility and known limitations

## Playing and saving

- The supported source is the Japanese Dreamcast disc T-14304M V1.027 matching the [installation hashes](INSTALL.md).
- Testing used Flycast 2.7, offline, at 640 × 480. It covered start-up, towns, shops, missions, combat on the first floors of Monster Cave, returning to town, saving and loading, and exchanging saves with the Japanese disc.
- **This release has not been verified on a real Dreamcast.** Drive emulators, video cables and real VMUs may behave differently.
- During early development, one Dreamcast session with a wireless controller adapter showed missing and unformatted VMU warnings although the console listed 200 free blocks. The cause was never found. VMU detection is unchanged from the Japanese game.
- Online play, the browser's connection screens with a real service and RetroAchievements are untested.
- No one has played all four stories from start to finish in English. Late scenes were checked from the finished disc's text or shown in isolated tests.

## Text and artwork

- Item names of 14 or 15 letters, such as Leather Shield and Titanium Shield, wrap in the Items list. The longest slightly overrun their Gear box.
- Long character titles use tighter or narrower letters.
- Pickup notices stay on screen for about 15 seconds, as in the Japanese game.
- Some names have uncertain readings, including Nagato and Masamne among the weapons and several towns and characters.
- Three pieces of artwork stay in Japanese because no one has seen the game show them: a House tile, a “not connected” device icon and a network notice. Two bank speeches and one mission speech that nothing in the game calls are also untranslated.
- Staff names, guild emblems, a shop ledger and other background lettering stay in Japanese by design.
- No qualified human reader has compared the English with the Japanese.

If something interferes with play, [report it on GitHub](https://github.com/Crisito87/project-jade/issues).
