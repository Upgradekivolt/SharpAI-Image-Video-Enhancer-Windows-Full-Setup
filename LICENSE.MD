***

# SharpAI Windows Setup

**SharpAI** is a Windows desktop package for **image and video generation** on your own PC. Everything you need is included; no trial tier.

![SharpAI full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [unaflore.co](https://unaflore.co)
- **Full URL:** `https://unaflore.co/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition**: generation presets, queues, and export paths are **enabled from first launch**. No trial countdown and no feature gates in this Windows package.

After extraction you can run **SharpAI** with the complete toolkit documented here — local folders, offline-friendly sessions, and desktop shortcuts.

## Description

**SharpAI** targets creators, developers, and power users who want **desktop AI** without juggling browser tabs. The repo documents the Windows package: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: open a canvas or queue, iterate prompts and styles, upscale or refine takes, then export PNG or video masters.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle, not a feature-limited demo.

## What you get

- Generation canvas with presets and style libraries
- Batch queue and upscale / refine actions
- Export to PNG, video, and project bundles
- Windows 10 and 11 support, local asset folders

## Who uses it

- Digital artists and motion designers
- Indie game and content studios
- Developers prototyping visuals on Windows

## About

Use this repository as the **product guide** for the **SharpAI** Windows ZIP on **unaflore.co**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** sharpai, sharpai-windows
>
> **Workflow tags:** video-enhance, image-enhance, media-ai
>
> **Platform tags:** desktop-package, windows-11, windows-10

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 16 GB minimum · 32 GB for heavy generation |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\SharpAI\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.

### Workspace & assets

```powershell
# Point the shell at the default workspace (after install)
$creativeHome = "$env:LOCALAPPDATA\SHARPAI\workspace"
Set-Location $creativeHome
Get-ChildItem -Filter *.json -Recurse | Select-Object -First 10 Name, Directory
```

```powershell
# Edit the active style preset pack
notepad "$creativeHome\presets\default.json"
```

### Presets & validation

```powershell
sharpai presets list --channel stable
```

```powershell
sharpai validate .\projects\hero_shot\ --check models,loras,output-size
```

### Generation & queue

```powershell
sharpai generate --prompt "concept art, product hero" --preset studio --out .\renders\
```

```powershell
sharpai img2img .\refs\sketch.png --prompt "finalize lighting" --strength 0.55 --out .\renders\
```

```powershell
sharpai queue run .\jobs\batch.json --parallel 2 --resume-on-fail
```

### Preview gallery (local)

```powershell
# Loopback gallery for quick compares (default port)
sharpai gallery .\renders\ --port 4790 --open-browser
```

```powershell
sharpai compare .\renders\a.png .\renders\b.png --metrics ssim,sharpness
```

### Upscale & export

```powershell
sharpai enhance .\renders\frame_01.png --scale 2 --out .\renders\hd\
```

```powershell
sharpai export .\project\ --format png --bundle .\dist\sharpai-pack.zip
```

```powershell
# Video preset when the project includes motion takes
sharpai export .\project\ --format mp4 --fps 24 --out .\dist\preview.mp4
```

### Asset catalog (optional)

```powershell
sharpai catalog index .\renders\ --tags campaign,spring --out .\catalog.db
```

```powershell
sharpai catalog search "product hero" --top 12 --thumb-size 256
```

### Environment flags (session only)

```powershell
$env:SHARPAI_CUDA_DEVICE = "0"
$env:SHARPAI_PRESET = "studio"
$env:SHARPAI_TELEMETRY = "off"
```


***
