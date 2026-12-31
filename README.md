# EvoFox Beat Sync

**Kick-focused RGB synchronization for the EvoFox Phantom 2 gaming mouse on Windows 11.**

EvoFox Beat Sync is an independent desktop utility that listens to your computer's playback audio and flashes the mouse on prominent low-frequency drum impacts. It uses adaptive spectral flux in the 25–150 Hz range. Snare detection is disabled. Bass instruments and unusually low vocals can still produce false triggers, and some kicks can be missed.

The project was developed by inspecting the mouse's USB HID traffic, testing live commands on the Phantom 2 and refining detection against real music.

## Features

- Start/Stop without restarting the application
- Calibrated, Strict, Fast and personal kick presets
- Blue, red, pink and yellow, with sequential and random colour modes
- Adjustable threshold, flash duration and cooldown
- 40-flash, 200-flash and optional continuous sessions
- Playback output selection and preview-only mode
- Mouse reconnection and system tray controls
- Saved preferences and optional launch at Windows sign-in

## Compatibility

| Item | Requirement |
| --- | --- |
| OS | Windows 11 |
| Mouse | EvoFox Phantom 2 (VID 30FA, PID 1440) |
| Connection | USB, one matching mouse |
| Audio | Windows playback output with WASAPI loopback |
| Source build | Python 3.12 recommended, with Tkinter |

Close the official EvoFox software, including its tray process, before starting synchronization. This project was tested on one Phantom 2 configuration. Other hardware revisions and operating systems are unverified. The four colour mappings can depend on the selected DPI stage and firmware.

## Run the Windows executable

1. Download the executable from a verified release, or build it using the instructions below.
2. Launch it and check the mouse connection status.
3. Play music and select **Calibrated**.
4. Click **Start sync**. Allow roughly two seconds for calibration.
5. Click **Stop** to end synchronization. Close the app before opening the official mouse utility.

Continuous mode is optional. The live 0x13 and 0x14 reports were observed during the official software's Music Sync operation. Long-term firmware write behaviour is not manufacturer verified. Stop if the mouse behaves unexpectedly. The app requests the observed LED ON state on exit; it does not restore the entire original lighting profile. Use the official configuration software to restore your preferred profile if needed.

Photosensitivity notice: rapid flashing lights may cause discomfort or trigger symptoms in susceptible people. Use a longer cooldown or avoid flashing effects.

## Run from source

From the project directory in PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe .\evofox_gui_v13.py
```

If you already have a working virtual environment, use its Python executable instead. No microphone is required. Audio is processed locally in memory and is not recorded to disk or sent to a server by this application.

## Build the Windows executable

Open PowerShell in the extracted release folder:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

The policy setting applies to that PowerShell process only. The script creates a local virtual environment if necessary, installs dependencies there, runs software-only tests, builds the executable using PyInstaller, and records the executable SHA-256 checksum and dependency versions.

If an existing environment is missing packages, pass `-InstallDependencies`. To use the same Python that already ran V1.3 successfully:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -PythonPath "C:\Users\USER\Desktop\EvoFoxBeatSync\.venv\Scripts\python.exe"
```

The resulting files are in `dist/`:

- `EvoFox-Beat-Sync-v1.3.exe`
- `SHA256SUMS.txt`
- `build-environment.txt`

The executable is unsigned unless you independently sign it. Do not dismiss security warnings for executables from untrusted sources. Build from inspected source or verify the SHA-256 against a trusted release.

## Kick presets

| Preset | Threshold | Flash duration | Cooldown |
| --- | ---: | ---: | ---: |
| Calibrated | 5.5 | 60 ms | 300 ms |
| Strict | 6.5 | 60 ms | 330 ms |
| Fast | 4.8 | 60 ms | 220 ms |

Calibrated is the tested baseline from development. Strict and Fast are experimental alternatives. A higher threshold demands a stronger bass transient. A longer cooldown suppresses closely spaced detections. Save a personal preset in Settings to reuse your own tuning.

## Settings, troubleshooting and uninstalling

- If the app cannot hear music, select the playback endpoint in Settings, then Stop and Start.
- If the mouse is missing, reconnect it and close the official software. Check whether a previous app version is still running in the tray.
- If vocals trigger extra flashes, use Calibrated or Strict and increase the threshold gradually.
- If beats are missed, reduce the threshold or cooldown in small increments. Faster settings may produce extra triggers.
- Optional Windows startup is available in the executable. Enable it in Settings. It opens an idle tray app and does not start flashing automatically.
- To uninstall, disable Windows startup in Settings, exit the app, and delete the executable. Preferences and the custom preset are under `%LOCALAPPDATA%\EvoFoxBeatSync`. Delete that folder only if you want to clear your settings.

## Automated checks and releases

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

The included GitHub Actions workflow can build the Windows executable manually from the Actions tab or when a matching v1.3 tag is pushed. It uploads a build artifact and checksum, without creating a public release automatically. Hardware tests are still required on Windows with the real mouse.

See [RELEASE_NOTES.md](RELEASE_NOTES.md) for the proposed v1.3 release description and [PUBLISHING.md](PUBLISHING.md) for publishing instructions.

## Project and licensing

Independent community project. Not affiliated with EvoFox or its manufacturer.

The project was informed by USB captures from the author's own mouse and community protocol research in [SathiyaSenpai/evofox-phantom2-linux](https://github.com/SathiyaSenpai/evofox-phantom2-linux). Dependency packages retain their respective licenses. No project-wide open-source license has been selected in this package. Review licensing before permitting redistribution or modification of the project.
