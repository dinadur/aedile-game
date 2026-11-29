# Aedile

**A city builder of ancient Rome.** You are sent to a patch of empty land with a little money and Caesar's expectations. Lay roads, bring water, feed your people, keep the fires out and the gods content, and climb from citizen to the highest offices of the empire.

An *aedile* was the Roman official in charge of a city's buildings, markets, water and public games. That is your job here.

Aedile is a free fan project inspired by Caesar III (1998), rebuilt from scratch in full 3D with a camera you can turn and zoom. It is in beta: playable, with rough edges.

**[Play it in your browser](https://aedilegame.app)** with nothing to install, or **[download the latest release](https://github.com/dinadur/aedile-game/releases/latest)** for Mac or Windows.

The browser version needs a recent desktop browser with WebGPU, such as Chrome or Edge, and its first load is a large download. The Mac and Windows versions look their best and run faster.

![A growing Roman town in Aedile](screenshots/city.jpg)

## What's in it

- **Homes that grow.** Give a street water, food, pottery, furniture, oil and wine, temples and entertainment, and its tents grow into ever finer houses.
- **Farms, workshops and trade.** Wheat, olives and vines, clay, timber and marble, sold and bought along the empire's roads and sea routes.
- **Fire, collapse and crime.** Prefects, engineers and a content population keep a city standing.
- **Gods to keep happy,** with temples, oracles and festivals.
- **Legions and walls.** Some provinces are peaceful. Others are not.
- **A career across the empire,** starting with a full tutorial village, with Caesar setting goals and sending requests. Six missions are open so far. There are open-ended sandbox maps too.

All art, sound and music were made for this game.

## Install

### Mac

Needs a Mac with Apple silicon (M1 or newer) and macOS 14 or newer.

1. Download `Aedile-Mac.zip` from the release page and unzip it.
2. Drag **Aedile** into your Applications folder.
3. Open it. The first time, macOS will say it cannot verify the app, because this is a hobby project without a paid Apple developer certificate. To allow it:
   - Open **System Settings**, go to **Privacy & Security**, scroll down to the message about Aedile and click **Open Anyway**.
   - On macOS 14 you can instead right-click the app and choose **Open**.

You only need to do this once.

### Windows

Needs 64-bit Windows 10 or 11 and a graphics card that supports DirectX 12.

1. Download `Aedile-Windows.zip` from the release page and unzip it anywhere, for example your Desktop.
2. Open the unzipped folder and run **Aedile.exe**.
3. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. The game is not signed with a paid certificate.
4. If the game offers to install Microsoft's Visual C++ runtime, say yes.
5. If Windows Firewall asks about network access, you can click **Cancel**. The game does not need the internet.

## Playing

Start with **New career**: the first mission is the tutorial. A few keys to get going:

| Key | Action |
|---|---|
| W A S D or arrow keys | Move the view |
| Q / E | Turn the view |
| Mouse wheel | Zoom |
| Space | Pause |
| Tab | Change speed |
| O | Cycle the overlays (water, food and more) |
| H | Show every key |
| Esc | Back, or the game menu (save, load, quit) |

## Where your saves are

- **Mac:** `~/Library/Containers/io.github.dinadur.aedile/Data/Library/Application Support/Epic/Aedile/Saved/SaveGames`
- **Windows:** inside the game's own folder, under `Aedile\Saved\SaveGames`. Keep that folder if you move or replace the game.

Saves from one beta may not load in a later one.

## Feedback

Found a bug, got stuck, or have an idea? [Open an issue](https://github.com/dinadur/aedile-game/issues) and say what happened and which mission you were playing. A screenshot or your save file helps a lot.

## About

Aedile is a non-commercial fan project. It is inspired by Caesar III but is not affiliated with or endorsed by that game's makers or rights holders, and it contains none of its code, art, sound or text. This repository holds releases only.

Aedile uses Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal® Engine, Copyright 1998 – 2026, Epic Games, Inc. All rights reserved.
