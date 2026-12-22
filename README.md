# TI-Nspire CX CAS homebrew bundle builder

Public project for assembling a redistributable TI-Nspire CX / CX CAS homebrew
collection. The target setup notes cover CX CAS OS 4.5.0.1180.

## What the build includes
- Ndless 4.5 package (official support for OS 4.5.0.1180 on CX and CX CAS).
- gpSP Nspire GBA emulator build and Geometry Dash Advance (a GBA homebrew demake).
- Redistributable Game Boy / Game Boy Color homebrew ROMs and test ROMs.
- Freedoom open-source Doom-compatible game data.
- Installation, compatibility, attribution and legal-use notes.
- Six original TI-BASIC text games are included: Roulette, Lost Signal, High / Low, Quiz Quest, Dungeon Escape, and Math Sprint. They are source text, not ready-made .tns documents; paste each into a Program document on the calculator. Four redistributable GB/GBC homebrew games are included: Tobu Tobu Girl Deluxe, µCity, Geometrix, and Libbet and the Magic Floor. Test ROMs are also included. An extra-games list links to additional TI-Nspire games such as Hangman DX, FreeCell, Gravity Guy, Snake, Tetris, Minesweeper, Pong, and Solitaire.

Some emulator downloads are best-effort: TI-Planet may block automated downloads of gbc4nspire and nDoom. If absent, the ZIP contains a note with the original project/archive page. GB/GBC ROMs require the gbc4nspire emulator; Freedoom data requires nDoom. Neither game is fully playable from the ZIP alone if its emulator binary is missing.

## Build and downloads
GitHub Actions runs on pushes to main and via manual dispatch. The workflow uploads the generated ZIP as a 7-day Actions artifact. The archive is checked with unzip -t and constrained to under 50,000,000 bytes (50 MB). Open the Actions tab, select the latest successful run, and download the bundle artifact. The public source repository is https://github.com/zigzigvr-wq/ti-nspire-cx-cas-bundle-builder.

Optional additional games and direct download links are listed in `games/MORE_GAMES_DOWNLOADS.txt` and copied into the ZIP under `Instructions/`. NumPlay advertises a large CX/CX II game collection but its TI-Nspire build is beta and contains fan recreations; download it only from its creator's release page and follow that project's own terms.

## Legal scope
Only redistributable homebrew/open-source game files and source examples are included. No commercial ROMs, proprietary BIOS, or TI OS firmware are included. Commercial games such as Pokémon titles and Grand Theft Auto: Advance are copyrighted and are not included. The bundle includes a `Personal_ROMs_You_Own` folder for users to place their own legally obtained backups; the build never fetches commercial ROMs. The original Atari 2600 E.T. game is copyrighted and is not included. If 'E.T.' means a different calculator text game, provide its exact title or creator page. Do not upload ROMs unless you have redistribution rights.

## Sources
- Ndless 4.5: https://github.com/ndless-nspire/Ndless/releases/tag/v4.5
- gbc4nspire: https://tiplanet.org/forum/archives_voir.php?id=1649
- gpSP-Nspire: https://github.com/andymcca/lr-gpsp-nspire/releases
- Geometry Dash Advance: https://github.com/AleFunky/geometry_dash_advance
- Homebrew ROMs and license notes: https://github.com/mxmgorin/oxgbc/tree/main/crates/web/assets
- Freedoom: https://github.com/freedoom/freedoom/releases
