# Hearthway – letöltések

[English](README.md) · **Magyar**

A Hearthway macOS-alkalmazás, amely Windows-os Steam-játékokat futtat Apple Silicon Macen: saját Wine-motorral (a CrossOver 26.3.0 nyílt forrásából fordítva), az Apple D3DMetal rétegével és a Steam Windows-os kliensével.

**Weboldal:** https://hearthway-app.vercel.app

## Letöltés

A legfrissebb kiadás: [Releases → Latest](https://github.com/leventeplicher/hearthway-releases/releases/latest).

- **Követelmények:** Apple Silicon Mac (M1 vagy újabb), macOS 15 vagy újabb, Rosetta 2.
- **Nyelv:** a felület alapból angol, a magyar a Beállítások → Általános alatt választható.
- **Nem notarizált:** az appot az Apple nem hitelesítette. Az első megnyitási kísérlet után a Rendszerbeállítások → Adatvédelem és biztonság alatt engedélyezd a megnyitását.
- **D3DMetal:** a Game Porting Toolkitet az Apple oldaláról magad töltöd le (ingyenes Apple-fiók kell hozzá), a Hearthway csak importálja. Az Apple D3DMetal nem része a Hearthway-nek.

## Forráskód

Minden kiadás mellett ott a beépített Wine-motor teljes forrása (`Hearthway-engine-source-cx-<verzió>.tar.gz`):

- a változatlan CrossOver-forrás;
- a build-szkriptek és a Hearthway javításai;
- a beépített könyvtárak licencei és forrásai (`Engine/THIRD_PARTY.md`).

A Wine és a javítások licence LGPL 2.1 vagy újabb.

## Jogi megjegyzés

Független projekt; nem kapcsolódik a Valve-hoz, az Apple-höz, a CodeWeavershez, a Microsofthoz, a Sonyhoz, és a játékok kiadóihoz sem. Az említett védjegyek a tulajdonosaiké.
