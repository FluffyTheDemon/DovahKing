<p align="center">
  <img src="assets/banner.webp" alt="DovahKing banner" width="100%">
</p>

<h1 align="center">DovahKing</h1>
<p align="center"><b>A warm, lived-in Skyrim, 1000+ mods, one click with Wabbajack.</b></p>

<p align="center">
  <a href="https://drive.google.com/file/d/1_AdQrTesoUdvNKUgXkzlAJ_X1Wq9aB0Z/view?usp=sharing"><img src="https://img.shields.io/badge/Download-DovahKing.wabbajack-4285F4?logo=googledrive&logoColor=white" alt="Download"></a>
  <a href="https://discord.gg/X7WnTVTSHM"><img src="https://img.shields.io/badge/Discord-Join%20us-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <img src="https://img.shields.io/badge/Skyrim-1.6.1170-1f6feb" alt="Skyrim 1.6.1170">
  <img src="https://img.shields.io/badge/Mods-1000%2B-2ea043" alt="1000+ mods">
  <img src="https://img.shields.io/badge/Download-107%20GB-d29922" alt="107 GB download">
  <img src="https://img.shields.io/badge/Install-177%20GB-d29922" alt="177 GB install">
  <img src="https://img.shields.io/badge/Wabbajack-ready-8957e5" alt="Wabbajack">
  <img src="https://img.shields.io/badge/Controller-supported-f0883e" alt="Controller">
</p>

<p align="center"><a href="https://drive.google.com/file/d/1_AdQrTesoUdvNKUgXkzlAJ_X1Wq9aB0Z/view?usp=sharing"><b>⬇️ Download DovahKing.wabbajack (Google Drive)</b></a></p>

---

## ✨ What is DovahKing?

DovahKing is a Skyrim Special Edition modlist by **FluffyTheDemon** that keeps the Skyrim you love and makes it richer. It has warm, natural Tabula Rasa visuals, hundreds of new armors and weapons, livelier cities and dialogue, and combat that's fun and fair without being punishing. It's fully set up for controller, with profiles from 1080p all the way to ultrawide.

## 📋 Requirements

- **Skyrim Special Edition** on Steam, version **1.6.1170**, with the **Anniversary Edition** content. Steam now auto-updates Skyrim to **1.7**, and Wabbajack will fail if your Steam install isn't on 1.6.1170.
- A **Nexus Mods** account (Premium makes downloads automatic; free works with manual clicks)
- [Wabbajack](https://www.wabbajack.org/)
- **Disk space:** about a **107 GB download** and a **177 GB install**, so plan for roughly **285 GB free** if you keep the downloads. The `.wabbajack` file itself is about **14 GB**. An SSD is strongly recommended.
- A clean, unmodded Steam install. DovahKing uses its own **Stock Game** folder, so your Steam files stay untouched after install. Wabbajack still reads that Steam copy during installation, though, so it has to be 1.6.1170.
- 🐧 **Linux:** the `.wabbajack` file installs fine with [Jackify](https://github.com/Omni-guides/Jackify), but run MO2 with **GE-Proton** (installable via [ProtonUp-Qt](https://davidotek.github.io/protonup-qt/)).

If Steam already updated you to 1.7, downgrade before installing. Open the Steam console (`Win + R`, then `steam://open/console`) and run these one at a time, waiting for each to finish:

```
download_depot 489830 489831 8442952117333549665
download_depot 489830 489832 8042843504692938467
download_depot 489830 489833 1914580699073641964
```

Copy the contents of `depot_489831`, `depot_489832` and `depot_489833` from `Steam\steamapps\content\app_489830` into your Skyrim Special Edition folder and overwrite when asked. Then, in Steam, set Skyrim's updates to **Only update this game when I launch it**, and launch the list through SKSE in MO2, not Steam's Play button. A full walkthrough is in this [Nexus downgrade guide](https://www.nexusmods.com/skyrimspecialedition/articles/12471).

## 🧰 Before you install

Most SKSE plugins need Microsoft's C++ runtimes, so grab these first:

- [Visual C++ Redistributable 2015–2022 (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)
- [Visual C++ Redistributable 2015–2022 (x86)](https://aka.ms/vs/17/release/vc_redist.x86.exe)

Also recommended:

- Launch Skyrim once from Steam so it creates its settings files, then close it.
- Add your DovahKing install and downloads folders to your antivirus exclusions. Windows Defender can slow down or block Wabbajack.
- Set your Windows page file to at least **20 GB**, or leave it on "System managed". Large lists need it to avoid crashes.

## 🛠️ Installation

1. Download and run [Wabbajack](https://www.wabbajack.org/).
2. Download [`DovahKing.wabbajack`](https://drive.google.com/file/d/1_AdQrTesoUdvNKUgXkzlAJ_X1Wq9aB0Z/view?usp=sharing) from Google Drive and open it in Wabbajack with **Install from disk**.
3. Pick an install folder (for example `C:\DovahKing`) and a downloads folder. Avoid Program Files and the desktop.
4. Click **Install**. When Wabbajack pauses for **Modern Stagger Lock**, download `Modern.Stagger.Lock-v1.07a.-.AE.-.VR.7z` from the GitHub page it opens, and it'll carry on. It works the same way for **RootBuilder 5.1.1**: download `rootbuilder.5.1.1.zip` from the [ModOrganizer-Plugins releases page](https://github.com/Kezyma/ModOrganizer-Plugins/releases).
5. Open `ModOrganizer.exe` in your install folder, pick your profile, and launch **SKSE**.

## 📥 Manual downloads

Wabbajack will ask for these two during install. You can also grab them ahead of time and drop them into your downloads folder:

| Mod | File | Download |
|---|---|---|
| Modern Stagger Lock v1.07a (AE/VR) | `Modern.Stagger.Lock-v1.07a.-.AE.-.VR.7z` | [GitHub release](https://github.com/SkyHorizon3/ModernStaggerLock/releases/tag/v1.07a) |
| RootBuilder 5.1.1 | `rootbuilder.5.1.1.zip` | [GitHub releases](https://github.com/Kezyma/ModOrganizer-Plugins/releases) |

## 🖥️ Profiles

Pick the profile that matches your monitor. All five use the same full-resolution textures.

| Profile | Resolution |
|---|---|
| 1080p | 1920×1080 |
| 1440p | 2560×1440 |
| 4K | 3840×2160 |
| Ultrawide 2560x1080 | 2560×1080 |
| Ultrawide 3440x1440 | 3440×1440 |

## 🎨 Highlights

- **Visuals:** Community Shaders with a warmer, slightly brighter Tabula Rasa preset, Obsidian Weathers, and lighting from Lux, Lux Orbis and Lux Via. The forests are huge, thanks to Fabled Forests and Forest Fragments, plus Happy Little Trees. Terrain, object and tree LOD and a grass cache come pre-built.
- **Perk system:** A massive perk tree built around Vokriinator Black, which brings Ordinator, Vokrii, Adamant, Path of Sorcery and SPERG together, plus Subclasses of Skyrim 2, Wintersun and Experience. Magic is just as big, with Apocalypse, Odin, Mysticism and Triumvirate.
- **World:** JK's city, interior and outskirts overhauls, Interesting NPCs (3DNPC), new homes like JK's Riverfall Cottage, and Honed Metal for commissioning crafts.
- **Gear:** hundreds of new armors and weapons that fit the world, including Immersive Armors, Skyrim Weapons Expansion and Cloaks of Skyrim.
- **Combat:** fun and responsive, without being punishing. For Honor and Additional Attack combos (on the Left Bumper) sit alongside Valhalla Combat and Precision.
- **Characters:** fully voiced followers including Recorder, Inigo, Lucien and Kaidan 2, with vampire and werewolf overhauls from Sacrosanct and Growl.
- **Controller and UI:** Nordic UI, and a Wheeler radial menu on D-pad Left. The full button map, including the Left Bumper combos, is in the [Controller layout](#controller-layout) section below.

## 🎮 First launch

- MCM settings come preconfigured. On a **new game**, **MCM Recorder** plays the *Author's Choice* recording about 30 seconds after character creation. Let it finish before opening menus.
- Always launch **SKSE** from MO2, never from Steam.

## ⚠️ Please don't

- **Don't ever press Unlock no matter what!**
- Run LOOT or change the load order. It's hand-tuned.
- Update Skyrim past 1.6.1170. Steam will try to auto-update it to 1.7.
- Remove the `DovahKing - ` patch mods. They hold the list's custom fixes.

## 🎮 Controller layout

DovahKing is built for controller. Here's the full layout, including combos and menu controls:

<p align="center">
  <img src="assets/controller-layout.png" alt="DovahKing controller layout" width="100%">
</p>

## 💬 Support

Questions, bugs or screenshots? Come say hi on **[Discord](https://discord.gg/X7WnTVTSHM)**.

## ❤️ Credits

DovahKing would be nothing without the incredible mod authors of the Skyrim community. All mods belong to their creators, so please endorse the ones you enjoy on Nexus Mods.
