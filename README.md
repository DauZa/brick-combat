# Brick Combat

*Working title. An early test version for Windows.*

Build vehicles out of bricks, fight in them or on foot, and take the other team's apart. Everything on the map is made of bricks that break: vehicles, buildings, roads, lamps and trees. Play against bots, or online with friends.

## Download

1. Open [the latest release](https://github.com/DauZa/brick-combat/releases/latest) and download the zip under **Assets**. Skip the "Source code" files, which GitHub adds by itself and which hold only this page.
2. Right-click the zip, choose **Extract all**, and keep the files together.
3. Run `BrickCombat.exe`.

Windows may say it does not recognize the app, because it is a home-made game without a publisher signature. If you trust the person who sent you here, choose **More info**, then **Run anyway**.

You need 64-bit Windows and a fairly recent graphics card. The large maps need more than the small ones.

## Play with friends

1. One of you picks **Play with a friend**, then **Host**. The next screen shows the address to give the others. If Windows asks about network access, allow it.
2. The others pick **Play with a friend**, type the address and press **Join**.

The game asks the host's router to open UDP port 24680. If the router refuses, forward that port to the host's PC, or put both PCs on [Tailscale](https://tailscale.com) (free) and use the address that starts with 100.

If the host has a newer version, the game gets it from the host while joining, then restarts and joins by itself.

## Controls

| Key | Action |
| --- | --- |
| W A S D, mouse | Move or drive, look and aim |
| Left / right click | Fire / aim down sights |
| Shift, Ctrl, Space | Sprint, crouch, jump (brake in a vehicle) |
| F | Get in or out, open doors |
| R | Reload, or turn an overturned vehicle back over |
| B | Build walls, towers, guns and your own designs |
| Q (hold) | Class ability: heal, revive, repair, resupply, spot |
| H (hold) | Bandage |
| M | Map from above, and orders |
| Tab / Esc | Scoreboard / menu |

The rest is under **Settings** in the game and in the README inside the zip.

## Credits

Soldier models and movements are from the Microsoft Rocketbox Avatar Library, and the game runs on Godot Engine, both under the MIT License. The full texts are in `LICENSES.txt` inside the zip.
