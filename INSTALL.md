# Installing Rune Jade English 1.0

## What you need

- Your own Japanese *Rune Jade* disc, **T-14304M, V1.027**, as a **GDI with three tracks** of 2,352-byte sectors. Other dumps, such as BIN/CUE sets with different tracks, are unverified.
- About 1.2 GB of free space for the English disc.
- [Project Jade English 1.0](https://github.com/Crisito87/project-jade/releases/tag/v1.0). Download `Project_Jade_English_1.0.zip`, compare its SHA-256 with the release page and extract it.
- For the installer, Python 3.8 or later. To patch by hand, xdelta3 or a program that opens xdelta patches, such as Delta Patcher.

Back up your VMU before switching discs.

## Check your files

The disc has four files. The name of the GDI can vary.

| Track | File | Size in bytes | Contents |
|---|---|---:|---|
| 1 | `track01.bin` | 1,058,400 | Data, starts at sector 0. Unchanged |
| 2 | `track02.raw` | 1,735,776 | Audio, starts at sector 600. Unchanged |
| 3 | `track03.bin` | 1,185,760,800 | Game data, starts at sector 45000. **Patched** |

| File | SHA-256 |
|---|---|
| Japanese and English `Rune Jade.gdi` | `025516557d49e1835e7eb8571e09244b64db190cf3981ead555c54b1924ca19f` |
| Japanese and English `track01.bin` | `d0542ad1a4cb8ae6ae2d5aa5c26390ba5c5bab8ae0f0e380fb17869639196e4f` |
| Japanese and English `track02.raw` | `7d3455ba7b37359ae5506bd7c44fb0815d1ae21a69649cb126d87837efbb7ce5` |
| Japanese `track03.bin` | `d58316677ca9c5a1d301e862dd0b1acff49e1a56bb2adfe5414778163964112c` |
| English 1.0 `track03.bin` | `b78ff6bb1dd7509c17f4e6d0e8c89143e195fee0d99903b4ce295b9061026741` |
| `Rune Jade English 1.0 (track03).xdelta` | `5bb2d4e0e89c47080ad1beee30b030b02729c05a4359e7d37692cc57e5c578cf` |

| track03.bin | SHA-1 | MD5 |
|---|---|---|
| Japanese | `c7f7c11d9680f4dec7624290a60ea4ad9f37720c` | `4c96ec59b33554684c3bfe58fb6fc877` |
| English | `33900b981be9d184c821506b117218feb8c3c349` | `ddd53752795ba991d37ff9042f2200bf` |

To calculate SHA-256 yourself:

- Windows PowerShell: `Get-FileHash -Algorithm SHA256 "track03.bin"`
- macOS: `shasum -a 256 track03.bin`
- Linux: `sha256sum track03.bin`

## Option A: the installer

It checks your files, builds the English disc in a new folder and checks the result. Your Japanese files are only read. Open a terminal in the extracted folder and run:

```sh
python3 apply.py "path/to/your/Rune Jade.gdi" "Rune Jade English"
```

On Windows, type `py` instead of `python3`. The second name is a new folder. The three tracks must sit beside your GDI with the names in the table.

If the installer stops at the GDI file but your three tracks match the table, use Option B.

## Option B: patch by hand

1. Copy the whole Japanese disc to a new folder. Work on the copy.
2. Apply `Rune Jade English 1.0 (track03).xdelta` to the Japanese `track03.bin` and save the result under a new name. In Delta Patcher, choose the original file, the patch and the output file. With xdelta3:

   ```sh
   xdelta3 -d -s track03.bin "Rune Jade English 1.0 (track03).xdelta" track03-english.bin
   ```

3. Check that the new file matches the English SHA-256 above.
4. In the copy, delete the Japanese `track03.bin` and rename the new file to `track03.bin`. The GDI needs no change.

The patch works on `track03.bin` only. Do not apply it to a CHD, a GDI or an already patched track.

## Play

Open the English **GDI** in your emulator and start from power-on. Keep the four files together. Save with **Save and Quit** in the Pause menu.

The disc is a full GD-ROM image and does not fit on a CD-R. A real Dreamcast needs an optical drive emulator that reads GDI. That setup is unverified for this release. See [compatibility](KNOWN_ISSUES.md).

## Optional: make a CHD

A CHD holds the same disc in one smaller file, about 194 MB, without losing data. Use `chdman` from MAME, version 0.242 in our check:

```sh
chdman createcd -i "Rune Jade.gdi" -o "Rune Jade (English).chd"
```

To turn a CHD back into a GDI:

```sh
chdman extractcd -i "Rune Jade (English).chd" -o "Rune Jade.gdi"
```

The extracted tracks matched the originals byte for byte in our check, and the CHD opened in Flycast. Drive emulators usually need the GDI.

If your Japanese copy is a CHD, extract it first. The GDI it writes uses other track names, so rename the tracks as in the table, or use Option B.
