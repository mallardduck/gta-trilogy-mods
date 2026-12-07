# GTA Trilogy Completionist Mods

Downloads of three mods for **Grand Theft Auto: The Trilogy – The Definitive Edition** (PC, Steam).

Each mod adds a checklist and a map to the game. Press **F6** while playing to see everything you have **not** done yet for 100%. Pick anything on the list and press **Go there** to put a waypoint on it.

| Your game | The mod to download |
|---|---|
| GTA III – The Definitive Edition | `gta3-completionist` |
| GTA Vice City – The Definitive Edition | `gtavc-completionist` |
| GTA San Andreas – The Definitive Edition | `gtasa-completionist` |

This page only holds the downloads. There is nothing to build.

---

## Before you start: what you need

1. The game, installed through **Steam**.
2. **CLEO Redux**, for the same game, with its **Dylib plugin**. Get it from [re.cleo.li](https://re.cleo.li).
3. An **ASI loader**, such as [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) (use the file named `version.dll`).

Put CLEO Redux and the ASI loader in the game's `Gameface\Binaries\Win64` folder, as their own instructions say.

> **How to find the game's folder:** in Steam, right-click the game, then **Manage → Browse local files**.

---

## Install

1. Open the **[Releases](../../releases)** page.
2. Find the newest release for your game. Its name starts with the mod's name from the table above, for example `gtasa-completionist/v0.1.0`.
3. Under **Assets**, download the `.zip` file.
4. Open the game's folder (the one that contains the `Gameface` folder).
5. Extract the zip into that folder. If Windows asks to merge folders, say **Yes**.

## Play

1. Start the game. It must run in **DirectX 11**. DirectX 12 does not work yet.
2. Load a save.
3. Press **F6** to open or close the checklist. On a controller, hold **Menu** and press **D-pad down**.

---

## Update

Download the newer zip and extract it the same way, replacing the old files. Your settings are kept.

## Remove

Delete the mod's folder, `Gameface\Binaries\Win64\CLEO\<mod name>` (for example `gtasa-completionist`), and the file `README-install.txt` in the game's folder. Your saves are not changed.

---

## Something wrong?

- **F6 does nothing:** make sure the game runs in DirectX 11, and that CLEO Redux and the ASI loader are installed.
- **The game won't start:** take out other mods, then in Steam right-click the game, **Properties → Installed Files → Verify integrity of game files**.
- **Still stuck:** open an [issue](../../issues). Say which game and mod you have, and attach the file `<mod name>.log` from the mod's folder.
