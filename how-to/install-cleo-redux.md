# How to install CLEO Redux

Most mods here need **CLEO Redux**. Its installer also sets up the other two things they need: the **ASI loader** and the **Dylib plugin**. You only do this once per game.

**The one thing to get right:** the installer must be **in the same folder as the game's program** when you run it. That is how it knows which game to set up.

---

## 1. Open the folder with the game's program

1. Open **Steam** and go to your **Library**.
2. Right-click the game, then choose **Manage → Browse local files**. A folder opens.
3. In that folder, open **Gameface**, then **Binaries**, then **Win64**.

You are in the right place when you can see the game's program:

| Game | Program you should see |
|---|---|
| GTA III – The Definitive Edition | `LibertyCity.exe` |
| GTA Vice City – The Definitive Edition | `ViceCity.exe` |
| GTA San Andreas – The Definitive Edition | `SanAndreas.exe` |

Keep this folder open.

## 2. Download the installer

1. Go to the CLEO Redux download page: [github.com/cleolibrary/CLEO-Redux/releases/latest](https://github.com/cleolibrary/CLEO-Redux/releases/latest)
2. Under **Assets**, click **`cleo_redux_setup.exe`** to download it.

## 3. Move the installer next to the game's program

1. Open your **Downloads** folder.
2. Drag **`cleo_redux_setup.exe`** into the **Win64** folder from step 1, next to the game's program.
3. If Windows asks for permission to move it there, click **Continue**.

## 4. Run the installer from there

1. Double-click **`cleo_redux_setup.exe`** in the **Win64** folder.
2. If Windows asks whether to allow it, click **Yes**. If Windows shows a blue "protected your PC" box, click **More info**, then **Run anyway**.
3. Follow the installer's steps. **Leave everything ticked**, especially the **ASI loader** and the **plugins**: the mods need them.
4. Click **Finish** when it is done.

## 5. Check it worked

The **Win64** folder should now also have:

- `cleo_redux64.asi`
- `version.dll` (the ASI loader)
- a folder named `cleo`

Start the game once. A file named `cleo_redux.log` appears in the same folder: CLEO Redux is working.

Next: [install a mod](install-a-mod.md).

---

**Something went wrong?** The most common mistake is running the installer from **Downloads** instead of the **Win64** folder. Move it next to the game's program and run it again.
