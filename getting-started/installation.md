---
layout: default
title: Installation
parent: Getting Started
nav_order: 1
---

# Installation

QUI **5.6.0-alpha2** targets **World of Warcraft Midnight 12.2.0 PTR**
and experimental **WoW Forever 1.60.1 PTR** in one archive (interfaces
**120200** and **16001**).
See the [Alpha release notes](../changelog) for client-specific details.

## Fastest Option: Addon Manager

For most players, the easiest path is an addon manager.

1. Open the **CurseForge** or **WoWUp** application.
2. Search for **"QUI Community Edition"**.
3. Select the **Alpha** release channel for your target client and click **Install**.
4. The app handles updates automatically. If it does not list **5.6.0-alpha2**
   for your client, use the GitHub ZIP below.

## Manual Install

1. Download **5.6.0-alpha2** from the
   [GitHub Release](https://github.com/zol-wow/QUI/releases/tag/v5.6.0-alpha2).
   You can also check the [CurseForge files](https://www.curseforge.com/wow/addons/qui-community-edition/files/all) for this version.
2. Extract the downloaded zip file.
3. Copy every top-level `QUI*` folder from the zip into the target client's `Interface\AddOns\` directory. Use the installation folder for the PTR or Forever client you will launch.
4. Make sure the folder structure is correct -- `QUI.toc` should be directly inside `Interface\AddOns\QUI\`, `QUI_Options.toc` should be directly inside `Interface\AddOns\QUI_Options\`, and the other `QUI_*` folders should sit beside them.

{: .important }
QUI is a multi-folder addon suite. If you manually copy only `QUI`, the options panel and feature modules will be missing.

## Confirm It Loaded Correctly

1. Launch World of Warcraft.
2. On the character select screen, click **AddOns** in the lower-left corner.
3. Confirm that **QUI** and its `QUI_*` modules appear together in the addon list and are enabled as desired.
4. Log in to a character and type `/rl` to reload the UI.
5. Type `/qui` to open the options panel and confirm QUI is running.

## If Something Looks Wrong

- If QUI does not appear in the addon list, check that the folders are not nested twice.
- If `/qui` does nothing, confirm `QUI_Options` is installed and enabled, then reload once and try again.
- If the addon loads but the screen looks unfinished, continue to [First Setup](first-setup) before assuming anything is broken.

Compatible integrations are detected automatically when they are present, but QUI does not need extra addons to work.

## Alpha Upgrade Safety

Before installing an alpha build, back up your `WTF` folder. QUI takes automatic profile backups for some schema migrations, but a full `WTF` backup is still the safest rollback path.

{: .warning }
**Upgrading from alpha8 on Forever:** alpha9 and later retain account-wide storage for
QUI profiles and tracked data. Alpha8's character-local data is **not
automatically migrated back**. Before updating, export any profile settings you
want to keep and back up your `WTF` folder. You can import the same-client
profile export afterward; it does not include tracked data in `QUI_StorageDB`,
so keep the full backup. Retail continues to use normal account-wide storage.
See [Profiles](profiles) for details.
