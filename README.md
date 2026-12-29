# NIGRAAN models

Trained model files for [NIGRAAN](https://github.com/anasisanas123-ux/NIGRAAN), a campus surveillance final-year project. They belong with the branch `better-recognition` (updated 29 December 2026).

## Install

1. Download the NIGRAAN project (the branch above) and this repository.
2. Copy this repository's `data` and `models` folders into the NIGRAAN project folder, so the files land in `data/models`, `data/custom_models` and `models`. On a computer that already has its own trained detectors, back up `data/custom_models` first: the `registry.json` files will be replaced.
3. In this repository's folder, check the download with `sha256sum -c SHA256SUMS` (Git Bash or Linux). Every line should say `OK`.
4. In the NIGRAAN folder, after installing its requirements, run `.\venv\Scripts\python.exe scripts\download_models.py` to get the original OSNet body model.
5. For better face recognition, also run `.\venv\Scripts\python.exe tools\prepare_face_model.py` once. It downloads and prepares the AdaFace model.

The face models and the search model are not here. AdaFace comes from step 5; without it NIGRAAN uses ArcFace. The others download by themselves the first time they are used.
Passwords, `.env` files, face data and the database are not here either; set those up on each computer.

## Files

| File | Purpose |
|---|---|
| `data/models/weapon_gun_knife_yolo11n.onnx` | Gun and knife detector in use (version 8, thresholds: gun 0.35, knife 0.55). It is a YOLO11s network; the older file name was kept |
| `data/models/weapon_gun_knife_yolo11n.pt` | The same detector, for further training |
| `data/models/weapon_gun_knife_yolo11n.dec26.onnx` | Older version of 26 December (thresholds: gun 0.45, knife 0.50) |
| `data/models/weapon_gun_knife_yolo11n.original.onnx` | Original downloaded detector |
| `data/models/violence_rwf2000_x3d_m.pt` | Original violence model |
| `data/custom_models/violence/` | Violence versions 1 to 4; version 4 is active (threshold 0.65) |
| `data/custom_models/fire-and-smoke-058b/` | Fire and smoke detector, versions 1 and 2; version 2 is active (threshold 0.35), switched off by default |
| `data/custom_models/hard-hat-detector-fd81/` | Hard hat detector, switched off by default |
| `data/models/person_nigraan_yolo11s.pt` | Person detector in use: YOLO11s fine-tuned for high cameras and crowds |
| `data/models/person_reid_vit_s.pt` | Main body-matching model: PersonViT-S fine-tuned on indoor multi-camera recordings |
| `models/osnet_nigraan_multicam.pth` | Second body-matching model: OSNet fine-tuned on indoor multi-camera recordings |
| `data/models/yolo*.pt` | Standard Ultralytics person, pose and starting models |

Switch detectors on or off in the dashboard under **Modules**.

## Limits and licences

These are student research models, not a certified safety system. A person must check every alert. Results on test videos kept out of training:

| Model | Found | False alerts |
|---|---|---|
| Weapons | 21 of 28 gun clips | 7 of 188 clips without a weapon |
| Violence, real CCTV | 31 of 35 fights | 0 of 45 normal videos |
| Violence, acted | 135 of 187 fights | 2 of 90 calm clips |
| Fire and smoke | 20 of 22 videos | 6 of 118 other videos |

Body matching puts the right person first on another camera in 82% of checks (72% before PersonViT was added). In five test scenes with 7 people each, the system gave about 8 unknown IDs, so one person can still get two.

Alert levels were chosen on many of these same tests, so expect lower results on new cameras. Small knives and distant weapons are often missed.

The YOLO models are based on Ultralytics YOLO (AGPL-3.0). The weapon training data includes **non-commercial** datasets (Simuletic CCTV knife detection, CC BY-NC-SA 4.0, and US Real-time gun detection in CCTV, CC BY-NC 4.0) and one share-alike dataset (University of Granada OD-WeaponDetection, CC BY-SA 4.0), so use the weapon models for non-commercial work only. Its other sources are listed in `data/models/weapon_gun_knife_yolo11n.json`. The person detector was trained on CrowdHuman, MOT17, MMPTracking and COCO pictures, and the body models on MMPTracking, starting from MSMT17 weights. Several of these are for research or non-commercial use only, so use these three models for non-commercial research only. PersonViT code is Apache-2.0. Check the original dataset terms before reusing any other model.
