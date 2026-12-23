Luanti for goodluckOS, as an app: the engine of this tag, Minetest Game and the mods that bring it close to Minecraft.

1. Copy `Luanti-*.zip` to the `apps` folder of the console's HOME (over USB, where the console shows up as a drive, or with the card in a card reader).
2. On the console, open System Settings -> System -> App Installer and install Luanti. It shows up in the Games tab. Without the App Installer, see below.

A newer zip updates it the same way. Worlds and settings stay in `HOME/.minetest`. How it plays, its controls and its mods: [goodluckos/README.md](https://github.com/alvesmaicon/luanti/blob/handheld/5.18/goodluckos/README.md).

**Without the App Installer** (goodluckOS 0.1.0 has none): unzip `Luanti-*.zip` into the `apps` folder of HOME, so that there is `HOME/apps/Luanti/run.sh` (some unzip tools add a folder named after the zip in between: move `Luanti` up if so). Open `HOME/apps.puppy` in a plain text editor, add these lines at the end, save it and restart the console, since the launcher reads that file when it starts. Luanti shows up among the games.

```ini
[ENTRY]
CATEGORY=Games
NAME=Luanti
COMMAND=cd /home/player/apps/Luanti && exec sh run.sh
ICON=/home/player/apps/Luanti/icon.png
```

To update it by hand, delete `HOME/apps/Luanti` and unzip the new version in its place: the lines in `apps.puppy` stay the same, and so do the worlds.
