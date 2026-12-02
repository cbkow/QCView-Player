---
title: QCRAW
permalink: /qcraw/
nav_order: 2.5
---

# QCRAW

**QCRAW** is a free player for camera RAW clips on Windows and macOS. It is compatible with Blackmagic Design Blackmagic RAW and plays `.r3d` and `.nev` clips, with plans to support more. It also lets [QCView](/) open the same clips, which QCView cannot decode itself.

![QCView with a RAW clip open: the clip under RAW in the Project Panel, and the Inspector's Source and RAW groups](images/qcraw_001.png)

## With QCView

- **Open a RAW clip in QCView**: QCView starts QCRAW in the background, pulls frames from it, and shuts it down when QCView quits.
- **The clips appear under RAW** in the Project Panel.
- **The Inspector gains a RAW group** with exposure and white balance settings.
- For supported media, **Decode size** in the Inspector picks full, half, or quarter size. `.r3d` clips start at a quarter, which plays smoothly; raise it to check detail.

## Without QCView

![QCRAW playing a clip, with its View and RAW settings panel open](images/qcraw_002.png)

QCRAW is a complete player on its own: open a clip, play, scrub and change its RAW settings.

## What this means

QCRAW and QCView are two programs with one narrow connection between them.

- **All decoding happens in QCRAW.** QCView doesn't touch camera makers' proprietary code.
- **Only finished pictures and sound cross over.** QCView asks for a frame by its number and receives decoded pixels, audio samples, timecode and a short list of the clip's facts, such as its size and frame rate. The settings in the Inspector travel as plain names and numbers.
- **Nothing proprietary travels with them.** The connection carries no maker's file data, formats or interfaces. It is our own design; it names no camera maker, and it is [published in the open](https://github.com/cbkow/minplatform/blob/main/crates/min-framelink/PROTOCOL.md).
- **QCView stays open source.** It works the same with or without QCRAW installed.

## Get QCRAW

**macOS:** download the disk image from the [latest release](https://github.com/cbkow/QCRAW/releases/latest), open it and drag **QCRAW** to **Applications**. QCRAW keeps itself up to date.

**Windows:** QCRAW is on its way to the Microsoft Store. The link appears here when the listing is approved.

## Requirements

| | Windows | macOS |
|---|---|---|
| **System** | Windows 10 version 1809 or later, x64 | macOS 13.0 or later, Apple Silicon |
| **Graphics** | NVIDIA GPU with 11GB of memory or more. | Any Apple Silicon Mac (Metal) |
| **Formats** | `.braw`, `.r3d`, `.nev` | the same |
| **QCView** | 3.0.8 or later | the same |

More cameras are planned.

---

QCRAW is free to use and closed source. Its [license](https://github.com/cbkow/QCRAW/blob/main/LICENSE.txt) and the notices of the components it contains are under **About** in the program.

Blackmagic Design and Blackmagic RAW are trademarks of Blackmagic Design Pty. Ltd. All other names are trademarks of their owners. QCRAW is not certified or endorsed by any camera maker. The pictures on this page show a test pattern, not camera footage.
