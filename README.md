# FLX.AI Windows Companion — Updated Builder

This repository builds the local Windows companion EXE for the separate `flx-ai-demo` website repository.

## Repository contents

- `companion.py` — local allow-listed Windows command service.
- `companion-requirements.txt` — Python dependencies, including the WinRT radio API.
- `.github/workflows/build-windows-exe.yml` — GitHub Actions workflow that builds the EXE.
- `FLXAI_DEBUG_INSTALL_NOTES.txt` — deployment and testing notes.
- `FLXAI_radio_dependency.txt` — reference for the additional radio dependency.

## Build the EXE

1. Upload/replace these files in the root of `flx.ai_windows_companion_api`.
2. Keep `.github/workflows/build-windows-exe.yml` at exactly that path.
3. Open the repository's **Actions** tab.
4. Select **Build FLX.AI Windows Companion** and run the workflow.
5. Wait for the run to complete successfully.
6. Download the `FLXAI-Companion-Windows` artifact and extract `FLXAI-Companion.exe`.

## Test

Run `FLXAI-Companion.exe` on the Windows PC where FLX.AI will be used.

Open `http://127.0.0.1:8765/health` in a browser on that same PC. The response should report that the companion is healthy.

Then open the hosted FLX.AI website on the same PC and test commands.

## Important separation

This repository is only for the Windows companion. Do not put the website's `app.py` or `templates/index.html` here. Those remain in the separate `flx-ai-demo` repository and are deployed through Render.

## Dependencies and volume control

`psutil` is required for CPU, memory, battery, disk, process, and network information. Pycaw and comtypes are used for playback volume; COM is initialized per request thread by the companion.

## Radio behaviour

The companion uses the Windows radio API for Wi-Fi and Bluetooth. It must not disable network or Plug-and-Play adapters as a fallback. If Windows denies radio access or the radio is unavailable, the companion reports the issue and opens the relevant Settings page.
