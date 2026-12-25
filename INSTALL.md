# Installing Rune Jade English 1.0

## What you need

- Your own Japanese *Rune Jade* disc, **T-14304M, V1.027**, as a **GDI with three tracks** of 2,352-byte sectors. Other dumps, such as BIN/CUE sets with different tracks, are unverified.
- About 1.2 GB of free space for the English disc.
- [Project Jade English 1.0](https://github.com/Crisito87/project-jade/releases/tag/v1.0). Download `Project_Jade_English_1.0.zip`, compare its SHA-256 with the release page and extract it.
- Python 3.8 or later for the installer, or an xdelta patcher such as xdelta3 or Delta Patcher for manual installation.

Back up your VMU before switching discs.

## Check your files

The disc consists of one descriptor and three tracks. The descriptor filename may vary.

| Track | File | Size in bytes | Contents |
|---|---|---:|---|
| 1 | `track01.bin` | 1,058,400 | Data, starts at sector 0. Unchanged |
| 2 | `track02.raw` | 1,735,776 | Audio, starts at sector 600. Unchanged |
| 3 | `track03.bin` | 1,185,760,800 | Game data, starts at sector 45000. **Patched** |

| File | SHA-256 |
|---|---|
| Release ZIP | `a11cec883073898b46e9804fa322b9dcde23dc777433147e0517b0d26227d173` |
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

### Checking SHA-256

Run the command for the operating system in the directory containing the file. Replace `track03.bin` with the ZIP or patch filename to check another file.

| System | Command |
|---|---|
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 "track03.bin"` |
| macOS | `shasum -a 256 "track03.bin"` |
| Linux | `sha256sum "track03.bin"` |

## Option A · Python installer

Open a terminal in the extracted ZIP directory. Supply the path to the Japanese GDI and a new output directory.

```sh
python3 apply.py "path/to/Rune Jade.gdi" "Rune Jade English"
```

On Windows, use `py` in place of `python3`. The output directory must not already exist. Keep the three tracks beside the GDI with the filenames in the table. The installer verifies the patch, descriptor and tracks, creates a separate English copy and verifies the result. The original files remain unchanged.

If the descriptor hash differs but all three Japanese tracks match, use Option B with a copy of the original descriptor. If any track hash differs, check the source edition before proceeding.

## Option B · Manual patching

1. Copy the three tracks and GDI to a separate directory. Keep the original files intact.
2. In the copy, apply the xdelta patch to `track03.bin`. Select a separate output file in Delta Patcher or run this command with xdelta3 from the directory containing the copied tracks and the patch.

   ```sh
   xdelta3 -d -s track03.bin "Rune Jade English 1.0 (track03).xdelta" track03-english.bin
   ```

3. Verify that `track03-english.bin` matches the English SHA-256 above.
4. Replace only the copy of `track03.bin` with the verified output, retaining the filename referenced by the GDI.

The patch applies only to the original Japanese third track. Do not apply it directly to a CHD, a GDI descriptor or an already patched track.

## Starting the game

Open the English **GDI** in the emulator and start from power-on. Keep the four files together. Use **Save and Quit** in the Pause menu to save progress.

The full GD-ROM image exceeds CD-R capacity. Use a GDI-compatible optical drive emulator for console loading. English 1.0 remains unverified on original Dreamcast hardware. See [compatibility](KNOWN_ISSUES.md).

## Optional CHD conversion

After verifying the English GDI, use MAME’s `chdman` to create a lossless CHD. The following example assumes the descriptor is named `Rune Jade.gdi`.

```sh
chdman createcd -i "Rune Jade.gdi" -o "Rune Jade (English).chd"
```

To extract a CHD, use a separate empty output directory. The example below uses the English filename. Substitute the source filename when extracting a Japanese CHD before patching.

```sh
chdman extractcd -i "Rune Jade (English).chd" -o "Rune Jade.gdi"
```

The extracted filenames may differ. Keep the filenames referenced by the extracted GDI, or update the descriptor to match any renamed tracks. Verify the three track hashes before patching a Japanese extraction. Use Option B if the descriptor differs from the reference.

Testing with chdman 0.242 reproduced the English tracks byte for byte. The CHD started successfully in Flycast.
