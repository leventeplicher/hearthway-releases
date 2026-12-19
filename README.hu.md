# Hearthway – letöltések

[English](README.md) · **Magyar**

A Hearthway macOS-alkalmazás, amely Windows-os játékokat futtat Steamről és Epic Gamesről Apple Silicon Macen: saját Wine-motorral (a CrossOver 26.3.0 nyílt forrásából fordítva), az Apple D3DMetal rétegével, a Steam Windows-os kliensével, az Epichez pedig a nyílt forrású Legendaryvel.

**Weboldal:** https://hearthway-app.vercel.app

## Letöltés

A legfrissebb kiadás: [Releases → Latest](https://github.com/leventeplicher/hearthway-releases/releases/latest).

- **Követelmények:** Apple Silicon Mac (M1 vagy újabb), macOS 15 vagy újabb, Rosetta 2.
- **Nyelv:** a felület alapból angol, a magyar a Beállítások → Általános alatt választható.
- **Nem notarizált:** az appot az Apple nem hitelesítette. Az első megnyitási kísérlet után a Rendszerbeállítások → Adatvédelem és biztonság alatt engedélyezd a megnyitását.
- **D3DMetal:** a 0.2.0 óta az app része, az Apple Game Porting Toolkit 4-ből, nem kereskedelmi használatra, az Apple licence szerint (a licencszövegek az appban vannak). A 0.1.0-hoz még magadnak kellett letöltened.

## Forráskód

Minden kiadás mellett ott a beépített Wine-motor teljes forrása (`Hearthway-engine-source-cx-<verzió>.tar.gz`):

- a változatlan CrossOver-forrás;
- a build-szkriptek és a Hearthway javításai;
- a beépített könyvtárak licencei és forrásai (`Engine/THIRD_PARTY.md`).

A Wine és a javítások licence LGPL 2.1 vagy újabb.

A 0.2.0 óta minden kiadás mellett ott a beépített Legendary forrása is (`Hearthway-legendary-source-<verzió>.tar.gz`): ezt a különálló programot futtatja a Hearthway az Epic Games-hez. Licence GPL 3.0.

## Jogi megjegyzés

Független projekt; nem kapcsolódik a Valve-hoz, az Epic Gameshez, az Apple-höz, a CodeWeavershez, a Microsofthoz, a Sonyhoz, az EA-hez, az Ubisofthoz, a Rockstar Gameshez, és a játékok kiadóihoz sem. Az említett védjegyek a tulajdonosaiké.
