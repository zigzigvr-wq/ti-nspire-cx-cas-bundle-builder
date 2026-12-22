# TI-Nspire CX CAS homebrew bundle builder

Public project for assembling a redistributable TI-Nspire CX / CX CAS homebrew
collection. The target setup notes cover CX CAS OS 4.5.0.1180.

## What the build includes
- Ndless 4.5 package (official support for OS 4.5.0.1180 on CX and CX CAS).
- gpSP Nspire GBA emulator build and Geometry Dash Advance (a GBA homebrew demake).
- Redistributable Game Boy / Game Boy Color homebrew ROMs and test ROMs.
- Freedoom open-source Doom-compatible game data.
- Installation, compatibility, attribution and legal-use notes.
- Text game source examples in the games folder: Roulette and Lost Signal. These are TI-BASIC source text, not ready-made .tns documents; paste them into Program documents on the calculator.

Some emulator downloads are best-effort: TI-Planet may block automated downloads of gbc4nspire and nDoom. If absent, the ZIP contains a note with the original project/archive page. GB/GBC ROMs require the gbc4nspire emulator; Freedoom data requires nDoom. Neither game is fully playable from the ZIP alone if its emulator binary is missing.

## Build
GitHub Actions runs on pushes to main and via manual dispatch. The workflow uploads the generated ZIP as a 7-day Actions artifact. The archive is checked with unzip -t and constrained to under 3,000,000,000 bytes.

## Legal scope
Only redistributable homebrew/open-source game files and source examples are included. No commercial ROMs, proprietary BIOS, or TI OS firmware are included. The original Atari 2600 E.T. game is copyrighted and is not included. Do not upload ROMs unless you have redistribution rights.

## Sources
- Ndless 4.5: https://github.com/ndless-nspire/Ndless/releases/tag/v4.5
- gbc4nspire: https://tiplanet.org/forum/archives_voir.php?id=1649
- gpSP-Nspire: https://github.com/andymcca/lr-gpsp-nspire/releases
- Geometry Dash Advance: https://github.com/AleFunky/geometry_dash_advance
- Homebrew ROMs and license notes: https://github.com/mxmgorin/oxgbc/tree/main/crates/web/assets
- Freedoom: https://github.com/freedoom/freedoom/releases
