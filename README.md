# NIGRAAN models

Trained model files for [NIGRAAN](https://github.com/anasisanas123-ux/NIGRAAN), a campus surveillance final-year project. They belong with the branch `accuracy-fixes-and-new-weapon-model`.

## Install

1. Download the NIGRAAN project (the branch above) and this repository.
2. Copy this repository's `data` folder into the NIGRAAN project folder, so the files land in `data/models` and `data/custom_models`. On a computer that already has its own trained detectors, back up `data/custom_models` first: the `registry.json` files will be replaced.
3. In this repository's folder, check the download with `sha256sum -c SHA256SUMS` (Git Bash or Linux). Every line should say `OK`.
4. In the NIGRAAN folder, after installing its requirements, run `.\venv\Scripts\python.exe scripts\download_models.py` to get the person re-identification model.

The face models and the search model (about 600 MB) are not here. They download by themselves the first time they are used.
Passwords, `.env` files, face data and the database are not here either; set those up on each computer.

## Files

| File | Purpose |
|---|---|
| `data/models/weapon_gun_knife_yolo11n.onnx` | Gun and knife detector in use. It is a YOLO11s network; the older file name was kept |
| `data/models/weapon_gun_knife_yolo11n.pt` | The same detector, for further training |
| `data/models/weapon_gun_knife_yolo11n.dec26.onnx` | Previous version (thresholds: gun 0.45, knife 0.50) |
| `data/models/weapon_gun_knife_yolo11n.original.onnx` | Original downloaded detector |
| `data/models/violence_rwf2000_x3d_m.pt` | Original violence model |
| `data/custom_models/violence/` | Violence versions 1 and 2; version 2 is active |
| `data/custom_models/fire-and-smoke-058b/` | Fire and smoke detector, switched off by default |
| `data/custom_models/hard-hat-detector-fd81/` | Hard hat detector, switched off by default |
| `data/models/yolo*.pt` | Standard Ultralytics person, pose and starting models |

Switch detectors on or off in the dashboard under **Modules**.

## Limits and licences

These are student research models, not a certified safety system. The weapon detector still misses most weapons in CCTV-style video: it marked the weapon correctly in 7 of 26 armed test clips. A person must check every alert.

The YOLO models are based on Ultralytics YOLO (AGPL-3.0). The weapon training data includes a **non-commercial** dataset (Simuletic CCTV knife detection, CC BY-NC-SA 4.0), so use the weapon models for non-commercial work only. Its other sources are listed in `data/models/weapon_gun_knife_yolo11n.json`. Check the original dataset terms before reusing any other model.
