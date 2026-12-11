# Coodsz AD1259

Client launcher and dedicated server tool for playing Mount & Blade II: Bannerlord with **Anno Domini 1259** and Coop.

I made these tools for ease of access. I am not affiliated with the AD1259 team. They are here so hosting and playing AD1259 with friends is easier.

Works with Bannerlord **1.5.7**, AD1259 **1.5.7**, Coop **0.1.8** from Coop's GitHub release and RBM **4.8.1**. Bannerlord **1.4.8** with AD1259 **1.4.6**, Workshop Coop **0.1.7** (or 0.1.6) and RBM **4.5.4** still works like before. The tools read which Bannerlord you have and check for the mods that go with it.

## What it looks like

![Coodsz AD1259 Server Tool dashboard](images/server-tool-dashboard.png)

The Server Tool dashboard. Start the server here and see the mods, versions and the addresses your friends can use.

![Coodsz AD1259 Client Launcher Play page](images/client-launcher-play.png)

The Client Launcher Play page. It checks Bannerlord, AD1259, RBM and Coop, says what to fix, then joins the server.

![Coodsz AD1259 Server Tool Mods page](images/server-tool-mods.png)

The Server Tool Mods page, with the load order and how each mod works in Coop.

Pick a **Background** at the top of either tool. Royal Court is the default, and **Original** keeps the old castle. Each tool remembers its own pick.

Download the programs from the [latest release](https://github.com/Coodsz/Coodsz-AD1259/releases/latest).

- Everyone downloads `Coodsz-AD1259-Tools-vX.Y.Z.zip` from the latest release. It holds both programs.
- Players run `Coodsz AD1259 Client Launcher.exe`
- The person hosting also runs `Coodsz AD1259 Server Tool.exe`

The X.Y.Z is the version number of the latest release. Always take the newest file. The other two zips on the release page are only used by older versions to update themselves.

Both are single programs, no install needed. Unzip the zip to its own folder and run the exe. Later updates show an **Install update** button inside the tool.

## Thanks

The AD1259 coop fixes are by **SkyApolo**, bundled with permission:

- **AD1259 - Coop Compatibility** (server): builds a fresh AD1259 world on the dedicated server, fixes the map's travel distances, and keeps RBM's economy off.
- **AD1259 - Coop Client Stability** (players): stops a map crash caused by AD1259's custom terrain.

Players never install either one by hand. The tools do it.

## Mods

Every player and the host need exactly these mods and versions, from the column for their Bannerlord. They are not included here: get them from the Steam Workshop, Nexus Mods or Coop's GitHub release. The client launcher checks every one and has a **Get it** button next to anything missing.

| Mod | Bannerlord 1.5.7 | Bannerlord 1.4.8 | Where |
| --- | --- | --- | --- |
| Harmony | 2.4.2.248 | 2.4.2.248 | [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2859188632) |
| ButterLib | 2.12.0 | 2.12.0 | [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2859232415) |
| UIExtenderEx | 3.0.3 | 3.0.3 | [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2859222409) |
| Mod Configuration Menu v5 | 5.13.1 (5.12.3 also works) | 5.13.1 (5.12.3 also works) | [Nexus](https://www.nexusmods.com/mountandblade2bannerlord/mods/612) |
| Realistic Battle Mod | 4.8.1 | 4.5.4 | 1.5.7 [Nexus](https://www.nexusmods.com/mountandblade2bannerlord/mods/791), 1.4.8 [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2859251492) |
| Expanded Armoury | e1.5.2 + the FIX file | e1.5.2 + the FIX file | [Nexus](https://www.nexusmods.com/mountandblade2bannerlord/mods/11487) |
| Swadian Armoury | 1.0.0 | 1.0.0 | [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2875090166) |
| Open Source Armory | 2.0.0 (2.1.0 also works) | 2.0.0 | [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3011479883) |
| Open Source Saddlery | 2.0.0 (2.1.0 also works) | 2.0.0 | [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3010990914) |
| Open Source Weaponry | 2.0.1 (2.1.0 also works) | 2.0.1 | [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3010984416) |
| Templar Armor + Templar Equipment | 1.0.3 | 1.0.3 | [Nexus](https://www.nexusmods.com/mountandblade2bannerlord/mods/4736) (not the NBR version) |
| Settlement Icons - Redesign | 1.1.5 (1.1.4 also works) | 1.1.4 | [Nexus](https://www.nexusmods.com/mountandblade2bannerlord/mods/2717) |
| Anno Domini 1259 | 1.5.7 (1.5.7.1 also works) | 1.4.6 | [Nexus](https://www.nexusmods.com/mountandblade2bannerlord/mods/6723) |
| Bannerlord Coop | 0.1.8 | 0.1.7 (0.1.6 also works) | 1.5.7 [GitHub](https://github.com/Bannerlord-Coop-Team/BannerlordCoop/releases/tag/v0.1.8), 1.4.8 [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3770450698) |

Nexus mods go in the game's `Modules` folder. For Expanded Armoury, also download the file called **FIX** from its Files tab and copy it over `Modules\ExpandedArmouryBL`.

Coop 0.1.8 is not on the Steam Workshop. Move any other Coop folder out of the game's `Modules` folder first. Then unzip the Coop zip from Coop's GitHub release into the `Modules` folder, so it becomes `Modules\Coop`. Coop 0.1.9 is taken too, but nobody has tested it with AD1259 yet, and the tools say so. The Coop nightly doesn't work with the AD1259 tools.

## The first start takes a long time

The first time the game starts with AD1259 it builds shaders and downloads the server's large world. It can take **20 minutes or more**, and the game window can go white or say **Not Responding**. That is normal. After **Connect**, the launcher shows a box that says the game is still loading and still working. Do not close the game while that box says it is still working. Later starts are much faster.

If the game closes while starting, click **Connect** again. A second start usually gets past it.

## Known issues

- On some NVIDIA RTX 50 series cards (5070 / 5080 / 5090) the campaign map ground can look black. Towns, trees and water still show. It happens in AD1259 singleplayer too, so it is not caused by Coop or these tools.
- Keep RBM's **Campaign** part off on the server and every player. RBM's economy empties town shops and stops workshops on a Coop server. Both tools turn it off by default.

How to install, join and host is in `Coodsz-AD1259-Instructions.txt`.


## License

These tools are free to use for playing and hosting Bannerlord Coop with your friends and community. All rights reserved by Coodsz.

Without written permission you may not use them to make money (paid servers, server rental, paid or donation locked access, selling or bundling), decompile or copy how they work to make a similar tool, upload them anywhere other than these GitHub releases, or share changed copies. To ask, contact Coodsz on Discord (Coodsz) or on GitHub (github.com/Coodsz).

The full text is in [LICENSE.txt](LICENSE.txt). Code from other people keeps its own license (see THIRD-PARTY-NOTICES.md where present), and bundled mods stay under their authors' terms.
