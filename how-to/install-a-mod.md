# How to install a mod

First, [install CLEO Redux](install-cleo-redux.md) if the mod needs it (its release says so).

---

## 1. Download the mod

1. Open the **[Releases](https://github.com/mallardduck/gta-trilogy-mods/releases)** page.
2. Find the newest release of the mod you want. Its name starts with the mod's name, for example `gtasa-completionist/v0.1.0`.
3. Under **Assets**, click the **`.zip`** file to download it.

## 2. Open the game's main folder

1. Open **Steam** and go to your **Library**.
2. Right-click the game, then choose **Manage → Browse local files**.

This is the game's **main folder**: you can see a folder named **Gameface** in it. Keep it open.

> This is **not** the Win64 folder you used for CLEO Redux. The mod goes in the main folder, the one with **Gameface** in it.

## 3. Extract the mod into the main folder

1. Open your **Downloads** folder.
2. Right-click the mod's `.zip` file and choose **Extract All…**
3. Click **Browse…**, go to the game's **main folder** from step 2 (the one with **Gameface** in it), and click **Select Folder**.
4. Click **Extract**.
5. If Windows asks for permission, click **Continue**. If it asks to replace or merge files, choose **Replace** (or **Yes**).

The zip already has the right folders inside, so its files land where the game needs them. Nothing has to be moved by hand.

## 4. Check it worked

In the game's main folder, open **Gameface → Binaries → Win64 → CLEO**. You should see a folder with the mod's name, for example `gtasa-completionist`.

**Wrong place?** If you find a **second** `Gameface` folder inside `Gameface\Binaries\Win64`, the zip went into the wrong folder. Delete that extra `Gameface` folder and extract again into the **main** folder.

## 5. Play

Start the game. The mod's release says how to use it (for example, which key opens it).

---

## Update a mod

Do the same steps with the newer zip. Choose **Replace** when Windows asks. Your settings are kept.

## Remove a mod

1. In the game's main folder, open **Gameface → Binaries → Win64 → CLEO**.
2. Delete the folder with the mod's name.
3. In the game's main folder, delete the file `README-install.txt`.

Your saves are not changed.
