# TI-Nspire CX CAS OS 4.5.0.1180 bundle builder

This private repository builds a ZIP artifact for the TI-Nspire CX CAS running OS 4.5.0.1180.

The GitHub Actions workflow downloads Ndless 4.5, gbc4nspire, a GBA emulator build, and redistributable homebrew Game Boy/Game Boy Color games. It includes attribution, installation notes, compatibility caveats, and legal-use notes. It checks the uncompressed payload and final ZIP are each below 3,000,000,000 bytes.

## Compatibility
- Ndless 4.5 explicitly supports OS 4.5.0.1180 on CX and CX CAS.
- gbc4nspire is a Game Boy/Game Boy Color emulator for TI-Nspire CX/CX CAS and requires Ndless.
- gpSP is included as experimental; compatibility with this exact OS has not been independently confirmed.
- No desktop TI-Nspire emulator, commercial ROMs, proprietary BIOS, or TI OS firmware are included.

## Build
The workflow runs on pushes to `main` and via manual dispatch. The resulting ZIP is published as a 7-day GitHub Actions artifact.

## Sources
- Ndless 4.5: https://github.com/ndless-nspire/Ndless/releases/tag/v4.5
- gbc4nspire: https://tiplanet.org/forum/archives_voir.php?id=1649
- gpSP-Nspire: https://github.com/andymcca/lr-gpsp-nspire/releases
- Homebrew ROMs and their license notes: https://github.com/mxmgorin/oxgbc/tree/main/crates/web/assets
