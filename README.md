# ◉ Lighthouse

**Manage your 3DS's SD card from any web browser, without leaving AuroraOS.** By ThatGirlLeyley.

Open Lighthouse on your console, type the address it shows into a browser on your PC or phone, and your SD card shows up as a web page. No FTP app, no rebooting out of Aurora, no pulling the SD card.

**Latest version: 0.0.3** (test version)

## Features

- Browse folders and download files from any browser
- Upload by dragging files onto the page (several at once, with a progress bar)
- Make folders, rename and delete
- A new private access code in the address every time you open it
- A live activity log on the console

## Requirements

- AuroraOS Beta 8 or newer (apps listening for connections came with ARM11 core 127)
- 2.4 GHz Wi-Fi. Networks with a login page (school, hotel, guest) won't work; a phone hotspot does
- A PC or phone on the same Wi-Fi

## Install

1. Download `Lighthouse.bin` from [Releases](../../releases).
2. Copy it to `SD:/Aurora/Apps/C/`.
3. Open Lighthouse from the Aurora Home Menu.

## How to use

1. Open Lighthouse. It joins your Wi-Fi and shows an address like `http://192.168.1.20:8080/k7m2p/`.
2. On a PC or phone **on the same Wi-Fi**, type that address into a browser.
3. Click folders to open them and files to download them. Drag files onto the page (or press **Upload files**) to upload. The ✎ and 🗑 buttons rename and delete.
4. Press **START** on the console when you're done.

Keep the console's lid open while it's running.

## Good to know

- **One thing at a time.** An AuroraOS app gets a single network connection, so Lighthouse handles one request after another.
- **Why not FTP?** FTP needs two connections at once, which an Aurora app can't have. A web page works from any browser with one.
- **The code at the end of the address** changes every time you open Lighthouse, so other people on the same Wi-Fi can't browse your card.

## Safety

- Lighthouse won't delete or rename the card root, `Aurora`, `Aurora/Apps` or `Aurora/Apps/C`.
- Uploads are written to a `.part` file first, so a cut-off upload never leaves a broken file.

## Where things go on the SD card

| What | Where |
|---|---|
| C apps (`.bin`) | `Aurora/Apps/C/` |
| An app's own files | `Aurora/Apps/C/<App name>/` |
| Themes | `Aurora/themes/<Theme name>/` |
| Active theme | `Aurora/theme.txt` |

## Changelog

**0.0.3**
- Animated Home Menu banner

**0.0.2**
- Fixed pages arriving cut off (blank page in the browser)

**0.0.1**
- First version: browse, download, upload, new folder, rename, delete; access code in the address; activity log

## Credits

- AuroraOS by TeamAuroraOS
- [3dbrew](https://www.3dbrew.org/) for 3DS hardware documentation

Lighthouse is not affiliated with Nintendo.
