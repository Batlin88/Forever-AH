# Forever AH

Auction house prices, crafting profit and disenchant value for **WoW Forever**, right in the game.

Two pieces work together:

- **Forever AH Sync**: a small Windows app that sits in your system tray and downloads the latest auction prices every 20 minutes.
- **ForeverAH addon**: shows those prices in game (`/fah`, item tooltips, the profession window) and lets you scan, buy and sell at the auction house. The sync app installs and updates the addon for you.

## Install

1. Open **[Releases](../../releases/latest)** and download **ForeverAHSync.exe**.
2. Run it. Windows may show **"Windows protected your PC"** because the app isn't code-signed: click **More info**, then **Run anyway**.
3. Click through the setup (it installs just for you, no admin needed). Leave **Open Forever AH Sync now** ticked on the last page.
4. In the app, paste your **key** and check that the WoW Forever folder is right, then click **Sync**.
5. In game, type `/reload`. Then `/fah` opens Forever AH.

The app starts with Windows and keeps running in the tray (bottom right, near the clock). Click its icon to open it.

## Getting a key

Prices only download with a personal key. Ask Batlin for one. Keep it to yourself: it's tied to you.

## In game

| Command | What it does |
|---|---|
| `/fah` | Open or close the Forever AH window |
| `/fah scale 90` | Window size in percent, 50 to 150 (default 80) |

- **Tooltips** show the lowest price at each auction house, and disenchant value for gear. Hold **Shift** for the price of the whole stack.
- **Scan AH** (at the auction house) reads every current auction for up-to-the-minute prices.
- In a **profession window**, each recipe shows material cost, sale price and profit. **Search AH** looks up live prices and puts the materials on the Buy tab.

New prices from the sync show up in game after `/reload` or your next login.

## Updating

Download the newest **ForeverAHSync.exe** from [Releases](../../releases/latest), run it and click **Update**. Your key and settings are kept. The app updates the addon on its next sync, then `/reload` in game.

## Installing the addon by hand (optional)

You don't need this if you use the sync app. Otherwise, unzip **ForeverAH-addon-x.y.z.zip** from Releases into
`World of Warcraft\_forever_\Interface\AddOns\` so you end up with `AddOns\ForeverAH\ForeverAH.toc`. Without the sync app the addon has no synced prices, only what you scan yourself.

## Uninstalling

Windows **Settings → Apps → Installed apps → Forever AH Sync → Uninstall**. It asks whether to delete your settings too. To remove the addon, delete the `AddOns\ForeverAH` folder.
