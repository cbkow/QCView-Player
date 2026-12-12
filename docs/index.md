---
# The home page. Everything shown on it is in this front matter; the frame is _layouts/landing.html
# and the styling assets/landing/landing.css. A line of text may use Markdown bold and `code`.
# `version` appears twice on the page: set it at each release.
layout: landing
title: QCView
head_title: "QCView: a color-managed review player for macOS and Windows"
description: "QCView is a media player and reviewer for video, OpenEXR and image sequences, with color management per clip, HDR, dual-view comparison and notes drawn on the frame."
permalink: /
nav_exclude: true
search_exclude: true

version: "3.0.8"
logo: /images/qcview_logo.png
manual_url: /features/

hero:
  title: "A media player and reviewer for video, EXR and image sequences."
  sub: "Built for artists and post-production teams who need accurate, color-managed playback on macOS and Windows."
  fine: "Free and open source (GPL-3). macOS 13 or later on Apple Silicon · Windows 10 or later with DirectX 12 · [Installation notes](/installation/)"
  image: /images/landing/qcv3_001.jpg
  width: 2000
  height: 1250
  alt: "The QCView main window with a clip loaded"

download:
  mac: "https://github.com/cbkow/QCView-Player/releases/latest/download/QCView-MacOS.dmg"
  windows: "https://apps.microsoft.com/detail/9p4z15p5g805"
  text: "Free software under the GPL-3. Updates come through the app on macOS and through the Microsoft Store on Windows."
  mac_requirements: "macOS 13 (Ventura) or later, Apple Silicon. An EDR display is recommended for HDR work."
  windows_requirements: "Windows 10 version 1809 or later, x64, with a DirectX 12 graphics card. For HDR, an HDR monitor with Windows HDR on."

formats: ["VIDEO", "OPENEXR", "DPX", "TIFF", "PNG", "JPEG", "TGA", "BMP", "AUDIO", "CAMERA RAW WITH QCRAW"]

features:
  - id: color
    label: "Color"
    title: "Color management per clip"
    text: "Two color engines, with one color chain per clip and per side of a dual view."
    points:
      - "**minColor**: Input → Highlight Knee → Rendering, with no config file"
      - "**OCIO** with ACES 2.0, ACES 1.3 and Blender configs bundled, or your own"
      - "**HDR with no mode to pick**: EDR on macOS, an HDR surface on Windows"
      - "**Waveform** in percent on SDR and in nits on HDR, with a peak readout"
      - "**Export LUT** writes a clip's chain out as a `.cube`"
    link: /color/
    link_text: "Color in the manual"
    image: /images/landing/qcv3_031.jpg
    width: 2000
    height: 1250
    alt: "Dual view with the Color drawer open"

  - id: compare
    label: "Compare"
    title: "Dual-view comparison"
    text: "Two clips in one window, each with its own color chain."
    points:
      - "**Side by side**, or a **split wipe** you drag across the picture"
      - "**Difference mode** with gain"
      - "**A live feed on either side**, against a file on the other"
    link: /dual-view/
    link_text: "Dual view in the manual"
    image: /images/landing/qcv3_042.jpg
    width: 2000
    height: 1250
    alt: "A split wipe between two versions of a shot"

  - id: notes
    label: "Notes"
    title: "Annotations and notes"
    text: "A note holds its frame, a drawing and text, and shows as a marker on the timeline."
    points:
      - "**Freehand, pen path, rectangle, oval, arrow and line** tools"
      - "**Markers on the timeline**, with timecode and text on hover"
      - "**Export** as Markdown, HTML, PDF or DOCX"
    link: /annotations/
    link_text: "Notes in the manual"
    image: /images/landing/qcv3_036.jpg
    width: 2000
    height: 1250
    alt: "The Notes drawer open above the transport row"

  - id: live
    label: "QCBridge"
    nav: "Live"
    title: "Live feeds and output"
    text: "Live sources come in through the QCBridge add-ons, and the corrected viewport goes out to a monitor."
    points:
      - "**In**: After Effects and Premiere Pro, Blender, and SRT streams"
      - "**Notes on a live feed**: freeze the frame, draw, review it later"
      - "**Out**: NDI®, or SDI and HDMI through an AJA device, in SDR, PQ or HLG"
    link: /qcbridge/
    link_text: "QCBridge in the manual"
    image: /images/landing/qcv3_045.jpg
    width: 2000
    height: 1250
    alt: "A dual view with a live feed on A against a file on B"

more:
  label: "More"
  title: "Other features"
  cards:
    - title: "Playlists"
      text: "Seek across clips, trim each clip's in and out on the timeline, hover for thumbnails."
    - title: "EXR layers"
      text: "Multichannel and multipart OpenEXR, with the layers listed in the Inspector."
    - title: "Frame accuracy"
      text: "Step by frame, hold to fast-forward or rewind, embedded timecode with a selectable origin."
    - title: "Audio"
      text: "A Mix picker for 5.1 and 8-channel deliveries, and an A/V sync trim."
    - title: "Safety guides"
      text: "Title-safe guides for broadcast and social deliverables, and backgrounds for checking alpha."
    - title: "Compact Mode"
      text: "The window becomes the picture alone, with glass controls under the pointer. `Ctrl` `Shift` `C`"
    - title: "Project links"
      text: "Reads the After Effects or Premiere project a file was rendered from, and opens it."
    - title: "Twelve languages"
      text: "The interface in English and eleven other languages."

band:
  label: "Camera RAW"
  title: "Camera RAW with QCRAW"
  text: "QCRAW is a free player for camera RAW clips. With it installed, QCView opens the same clips, with exposure and white balance settings in the Inspector."
  link: /qcraw/
  link_text: "About QCRAW"
  image: /images/landing/qcraw_001.jpg
  width: 2000
  height: 1146
  alt: "QCView with a RAW clip open"

footer:
  - { text: "Manual", url: /features/ }
  - { text: "Installation", url: /installation/ }
  - { text: "Privacy", url: /privacy/ }
  - { text: "LLM transparency", url: /llm/ }
  - { text: "GitHub", url: "https://github.com/cbkow/QCView-Player" }
---
