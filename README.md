# Hearthway – downloads

**English** · [Magyar](README.hu.md)

Hearthway is a macOS app that runs Windows games from Steam and Epic Games on an Apple Silicon Mac, with its own Wine engine (built from the open CrossOver 26.3.0 source), Apple's D3DMetal layer, the Windows Steam client and, for Epic, the open-source Legendary.

**Website:** https://hearthway-app.vercel.app

## Download

The newest release: [Releases → Latest](https://github.com/leventeplicher/hearthway-releases/releases/latest).

- **Requirements:** an Apple Silicon Mac (M1 or later), macOS 15 or later, Rosetta 2.
- **Language:** the interface is in English; Hungarian is in Settings → General.
- **Not notarized:** Apple hasn't notarized the app. After your first attempt to open it, allow it under System Settings → Privacy & Security.
- **D3DMetal:** since 0.2.0 it comes with the app, from Apple's Game Porting Toolkit 4, for non-commercial use under Apple's license (its license texts are in the app). Hearthway 0.1.0 asked you to download the toolkit yourself.

## Source code

Every release comes with the full source of the bundled Wine engine (`Hearthway-engine-source-cx-<version>.tar.gz`):

- the unmodified CrossOver source;
- the build scripts and Hearthway's patches;
- the licences and sources of the bundled libraries (`Engine/THIRD_PARTY.md`).

Wine and the patches are licensed under the LGPL 2.1 or later.

Since 0.2.0 every release also carries the source of the bundled Legendary (`Hearthway-legendary-source-<version>.tar.gz`), the separate program Hearthway runs for Epic Games; it is licensed under the GPL 3.0.

## Legal

An independent project, not affiliated with Valve, Epic Games, Apple, CodeWeavers, Microsoft, Sony, EA, Ubisoft, Rockstar Games or the games' publishers. Trademarks belong to their owners.
