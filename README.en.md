# TLSR825x Telink OTA Fast Logger

Language: [中文](README.md) | English

This is a single-file WebBluetooth OTA tool for TLSR825x BLE SoCs / modules. The main HTML file is:

`TelinkOTA_TLSR825x_fast_logger.html`

It connects to a TLSR825x BLE device from Chrome or Edge, loads a Telink `bin` firmware file, performs OTA update, and records key logs, elapsed time, and throughput information during the update.

## Credits

The OTA protocol flow in this tool was implemented with reference to pvvx's Web Telink OTA tool:

<https://pvvx.github.io/ATC_MiThermometer/TelinkOTA.html>

Based on that reference, this version was organized and optimized with Codex assistance for TLSR825x OTA testing, including:

- A single HTML file that is easy to deploy through GitHub Pages or a local HTTPS server.
- An OTA log panel for saving browser-side test records.
- Adjustable throughput parameters for comparing write mode, block pacing, UI refresh interval, and read checkpoint behavior.
- A configurable BLE name-prefix filter for selecting target TLSR825x devices.
- Status display for elapsed time, speed, block count, and progress to help analyze OTA throughput.

This repository is not an official pvvx project and is not endorsed by pvvx. Before publishing or redistributing it, please check and follow the license requirements of the upstream project and any code included in this project.

## Browser Requirements

WebBluetooth requires both browser support and a secure page context:

- Use a recent version of Chrome or Edge.
- Open the page through `https://`.
- `http://localhost` is also allowed for local testing.
- Opening the file directly with `file://` usually will not work with WebBluetooth.

## Quick Start

1. Open the page.
2. Click `Connect`.
3. Select the target TLSR825x device from the browser BLE picker.
4. Select the Telink `bin` firmware file.
5. Adjust throughput parameters if needed.
6. Click `Start OTA`.
7. Save the page log after the update for later analysis.

The device name-prefix field is empty by default, matching the behavior of the pvvx tool. Its placeholder example is:

- `LYWSD03,ATC`

If you want to filter specific devices, enter one or more comma-separated BLE name prefixes.

## Recommended GitHub Layout

Create a clean small repository that only contains public files. Do not publish the entire `testLog` directory directly. It may contain packet captures, serial logs, device addresses, test records, or other information that should not be public.

GitHub does not automatically translate README files. A common pattern is:

- `README.md`: default README, here used for Chinese.
- `README.en.md`: English README.
- Add Markdown links at the top of both files so users can switch languages by clicking the blue links.

Recommended repository structure:

```text
tlsr825x-telink-ota-fast-logger/
├─ index.html
├─ README.md
└─ README.en.md
```

Where:

- Copy or rename `TelinkOTA_TLSR825x_fast_logger.html` to `index.html`.
- Place `README.md` and `README.en.md` in the repository root.

## GitHub Pages Deployment

On GitHub:

1. Create a new repository, for example `tlsr825x-telink-ota-fast-logger`.
2. Upload `index.html`, `README.md`, and `README.en.md`.
3. Open repository `Settings`.
4. Open `Pages`.
5. Set `Build and deployment` to `Deploy from a branch`.
6. Select branch `main` and folder `/root`.
7. Save and wait for GitHub Pages deployment to finish.

After deployment, the page URL usually looks like:

```text
https://<your-github-username>.github.io/tlsr825x-telink-ota-fast-logger/
```

## Command-Line Publishing Example

If Git is already installed and configured on this PC:

```powershell
mkdir tlsr825x-telink-ota-fast-logger
cd tlsr825x-telink-ota-fast-logger

copy "<tool-folder>\TelinkOTA_TLSR825x_fast_logger.html" index.html
copy "<tool-folder>\README.md" README.md
copy "<tool-folder>\README.en.md" README.en.md

& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" init
& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" add index.html README.md README.en.md
& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" commit -m "Add TLSR825x Telink OTA fast logger"
& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" branch -M main
& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" remote add origin https://github.com/<your-github-username>/tlsr825x-telink-ota-fast-logger.git
& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" push -u origin main
```

Then enable GitHub Pages using the steps above.

## Notes

- Make sure the power supply is stable before OTA.
- Make sure the selected firmware matches the target TLSR825x device.
- If the device is running actuator or valve tests, pause the test in firmware before OTA when possible.
- Aggressive throughput settings may cause OTA failure. Tune them gradually while checking browser logs, serial logs, and packet captures.
- Before publishing, remove packet captures, serial logs, temporary JSON files, firmware binaries, and anything else that should not be public.

## Scope

This tool is mainly intended for OTA retesting and throughput tuning on TLSR825x test firmware. Other Telink devices may require changes to the OTA Service UUID, Characteristic UUID, BLE name prefix, or firmware validation logic.
