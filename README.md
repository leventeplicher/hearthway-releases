# Hearthway – downloads

**English** · [Magyar](README.hu.md)

Hearthway is a macOS app that runs Windows Steam games on an Apple Silicon Mac, with its own Wine engine (built from the open CrossOver 26.3.0 source), Apple's D3DMetal layer and the Windows Steam client.

**Website:** https://hearthway-app.vercel.app

## Download

The newest release: [Releases → Latest](https://github.com/leventeplicher/hearthway-releases/releases/latest).

- **Requirements:** an Apple Silicon Mac (M1 or later), macOS 15 or later, Rosetta 2.
- **Language:** the interface is in English; Hungarian is in Settings → General.
- **Not notarized:** Apple hasn't notarized the app. After your first attempt to open it, allow it under System Settings → Privacy & Security.
- **D3DMetal:** you download the Game Porting Toolkit yourself from Apple (a free Apple account is required), and Hearthway only imports it. Apple's D3DMetal is not part of Hearthway.

## Source code

Every release comes with the full source of the bundled Wine engine (`Hearthway-engine-source-cx-<version>.tar.gz`):

- the unmodified CrossOver source;
- the build scripts and Hearthway's patches;
- the licences and sources of the bundled libraries (`Engine/THIRD_PARTY.md`).

Wine and the patches are licensed under the LGPL 2.1 or later.

## Legal

An independent project, not affiliated with Valve, Apple, CodeWeavers, Microsoft, Sony or the games' publishers. Trademarks belong to their owners.
