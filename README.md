# GTA Trilogy Mods

Downloads of mods for **Grand Theft Auto: The Trilogy – The Definitive Edition** (PC, Steam).

This page only holds the downloads. There is nothing to build.

---

## The mods

| Mod | For | What it does |
|---|---|---|
| `gta3-completionist` | GTA III | A checklist and map of everything you have **not** done yet for 100%. Press **F6** while playing. |
| `gtavc-completionist` | GTA Vice City | The same, for Vice City. |
| `gtasa-completionist` | GTA San Andreas | The same, for San Andreas. |

Each release says which game it is for and what it needs.

---

## Before you start: what you need

Most mods here need these. A mod's release says if it needs anything else.

1. The game, installed through **Steam**.
2. **CLEO Redux** for the same game, with its **Dylib plugin**. Get it from [re.cleo.li](https://re.cleo.li).
3. An **ASI loader**, such as [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) (use the file named `version.dll`).

Put CLEO Redux and the ASI loader in the game's `Gameface\Binaries\Win64` folder, as their own instructions say.

> **How to find the game's folder:** in Steam, right-click the game, then **Manage → Browse local files**.

---

## Install a mod

1. Open the **[Releases](../../releases)** page.
2. Find the newest release of the mod you want. Its name starts with the mod's name, for example `gtasa-completionist/v0.1.0`.
3. Under **Assets**, download the `.zip` file.
4. Open the game's folder (the one that contains the `Gameface` folder).
5. Extract the zip into that folder. If Windows asks to merge folders, say **Yes**.
6. Start the game. The release's notes say how to use the mod.

## Update a mod

Download the newer zip and extract it the same way, replacing the old files. Your settings are kept.

## Remove a mod

Delete the mod's folder, `Gameface\Binaries\Win64\CLEO\<mod name>`, and the file `README-install.txt` in the game's folder. Your saves are not changed.

---

## Something wrong?

- **The mod does nothing:** check that CLEO Redux and the ASI loader are installed, and read the release's notes (some mods need the game in DirectX 11).
- **The game won't start:** take out other mods, then in Steam right-click the game, **Properties → Installed Files → Verify integrity of game files**.
- **Still stuck:** open an [issue](../../issues). Say which game and mod you have, and attach the file `<mod name>.log` from the mod's folder if there is one.
