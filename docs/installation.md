---
title: Installation
permalink: /installation/
nav_order: 2
---

# Installation

## Windows

Download QCView from the [Microsoft Store](https://apps.microsoft.com/detail/9p4z15p5g805) for automatic updates:

<a href="https://apps.microsoft.com/detail/9p4z15p5g805?referrer=appbadge&mode=full" target="_blank" rel="noopener noreferrer">
  <img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" style="border: 1px solid #707070; border-radius: 4.5px;"/>
</a>

### Requirements

- Windows 10 version 1809 or later (10.0.17763.0), x64.
- A graphics card with DirectX 12 support and a current driver. Without one, QCView shows a "No compatible graphics card" message and exits; this can also happen in a virtual machine or a remote session with no GPU behind it.
- For HDR: an HDR monitor with Windows HDR turned on. QCView switches to its HDR surface by itself when the window is on that monitor; there is no mode to pick.

---

## macOS

Download the latest release [here](https://github.com/cbkow/QCView-Player/releases/latest/).

<a href="https://github.com/cbkow/QCView-Player/releases/latest/download/QCView-MacOS.dmg" target="_blank" rel="noopener noreferrer">
  <img src="https://qcview.app/images/download.png" width="200"/>
</a>

1. Open the `.dmg` file.
2. Drag **QCView** to your **Applications** folder.
3. Launch from Applications or Spotlight.

### Updates

Once installed in **Applications**, QCView keeps itself up to date — it checks once a day and offers to download and install new versions in place. You can also check any time from **About → Check for Updates…**, or turn automatic checks off in **Settings → Updates**. (In-place updates require running QCView from the Applications folder, not from the mounted disk image.)

### Requirements

- macOS 13.0 (Ventura) or later.
- Apple Silicon (arm64) — native Metal rendering, no Rosetta.
- EDR-capable display recommended for HDR workflows.

---

## Upgrading from QCView 2.x

QCView 3.0 is the same app to your system as 2.x, so it replaces 2.x in place: on Windows through the Microsoft Store, on macOS through the built-in updater or by dragging the new app over the old one in **Applications**. There is nothing to uninstall first.

What carries over, and what does not:

- **Projects open.** `.qcvproj` files saved by 2.x open in 3.0 as they are.
- **Notes stay.** The `.qcview` notes folders beside your media are read and written in the same format.
- **Settings start from defaults.** 3.0 does not import 2.x's preferences (window layout, language, performance and audio settings); set them again in **Settings**.
- **Colour presets you saved in 2.x are not imported.** 3.0 has its own preset list.
- **A 2.x project with a pinned Scene LUT** shows a notice when it opens. The LUT is not applied until the clip gets an OCIO chain; at that point 3.0 takes over the 2.x Input, Look, Scene LUT and Knee. Nothing in the project is erased.

---

## Add-ons

See the [QCBridge](/qcbridge/) page for installation and usage guides for the add-ons: Adobe After Effects and Premiere Pro, Blender, NDI® output and AJA SDI / HDMI output. They have their own separate installers.

---

## Version History

What's new in 3.0.9

- **Wide-gamut color on screen** — colors outside Rec.709 now reach the display. P3 and Rec.2020 pictures were held inside Rec.709 before, with color management on or off, so they looked less saturated than they are on a wide-gamut screen. OpenDRT, and AgX with its target gamut at Rec.709, still render inside Rec.709. Rec.709 clips look the same as before, and so do screenshots.
- **Wide-gamut color on HDR outputs** — the PQ and HLG outputs carry the colors outside Rec.709 too, limited only by the output's own primaries.

What's new in 3.0.8

- **Camera RAW clips, with QCRAW** — QCView opens camera RAW clips through [QCRAW](/qcraw/), a separate free player. With QCRAW installed, drop a `.braw`, `.r3d` or `.nev` clip on QCView like any other media: QCView starts QCRAW in the background and receives finished frames and sound from it. Without it, QCView says so and offers a button to the page.
- **RAW in the Project Panel and the Inspector** — these clips sit under their own **RAW** header. The Inspector's **Source** group shows the clip's facts and a **Decode size** row (Automatic, Full, Half, Quarter, Eighth); a **RAW** group holds the clip's own settings, each change shown at once, with **As shot** to put them back. With color management off, a **View** row picks Auto, Video or Linear.
- **Frames kept on the graphics card (Windows)** — frames from QCRAW can stay on the GPU on their way to the screen. Settings ▸ Performance ▸ "Keep frames from other programs on the GPU", on by default.
- **Compact Mode: more on the bar** — the glass bar gains the controls the other players' bars have.
- **Fixed: a crash on some files** — a file whose video stream has no decoder could end QCView while it was being opened.
- **Inspector** — no Range rows for sources that are read frame by frame.

What's new in 3.0.7

- **Compact Mode: the picture fills the window** — the strip under the picture is gone. Its controls (timecode, rewind, play / pause, fast-forward, the scrub line, the pin and exit) sit on a glass bar over the foot of the picture. The bar shows while the pointer moves over the window and fades when the pointer leaves or has rested for two seconds.
- **Compact Mode: the timecode stays** — while the bar is away, the timecode remains on a small plate at the bottom left. Click the timecode in the bar to turn that off or back on; the choice is remembered.
- **Compact Mode: the window** — on macOS the window keeps its rounded corners and edge line. On Windows it has a shadow and can be resized from its edges and corners. Dragging the picture moves the window, whatever the "Drag viewport to move window" setting says.

What's new in 3.0.6

- **Fixed: Quick Look previews were half size (macOS)** — on a Retina screen 3.0.5's previews of EXR and MXF files opened at half the width and height of the system's own. They now open at the picture's full size, fitted to the screen.
- **Windows** — this is the first Windows version with 3.0.5's Compact Mode buttons, grey EXR layers and scrolling dropdowns.

What's new in 3.0.5

- **Quick Look for EXR and MXF (macOS)** — press `Space` on an EXR or an MXF in Finder. An EXR shows with a layer picker and a Color picker (minColor's built-in presets); a choice carries to the next file in the folder, so the arrow keys step through a render on one layer. An MXF plays with sound, a playbar, timecode, mute, held rewind and fast-forward, and QCView's keys after a click on the picture. MXF files also get their first frame as their Finder icon. See [Quick Look](/quicklook/).
- **Compact Mode: rewind and fast-forward** — the strip has the transport row's two hold buttons either side of play (`J` and `L`).
- **EXR: layers without RGB** — a layer of one channel, such as depth or a matte, is shown in grey.
- **Long lists in a small window** — a dropdown that does not fit opens on the side with more room, stays inside the window and scrolls.

What's new in 3.0.4

- **ProRes RAW** — plays again (3.0 to 3.0.3 showed no picture), now with the color built on the GPU and the clip's own color data applied: levels, white balance, the camera's matrix and gain. The picture reaches the color chain as linear Rec.2020; a ProRes RAW clip with no chain of its own starts minColor with that input.
- **More cameras in minColor** — Apple Log and Apple Log 2, Canon Log 2 and Log 3, Blackmagic Film Gen 5 and DJI D-Log, each with its gamut and a built-in preset. They are listed with the other cameras.
- **Menu names** — the wide-gamut camera space and its log curve read *DWG* and *DWG Intermediate* in minColor's lists. Saved choices are unaffected.
- **Fixed: thumbnails of a turned clip** — after a clip with the same color tags and another rotation, a clip's thumbnails could keep the first clip's turn.

What's new in 3.0.3

- **Pen path** — a new drawing tool for notes: click for corners, drag for curves, click the first point to close; `Enter`, `Esc` or a right click ends a path. Four path tools appear beside it: select points, add a point, remove a point, and corner or curve.
- **Select several drawings** — with the pointer, drag a box or `Shift`-click to select more than one drawing. They move, are removed, and take a color or a width together.
- **Export to minNotes** — in the Export notes menu: choose a place, and minNotes 3.0.2 or later makes a note with the clip in it.
- **Audio files** — an audio file shows a plain tile with a sound icon. In a playlist each clip keeps its own audio routing.
- **Rotated clips** — a clip stored on its side (a phone's) is shown upright when Rotation is Auto, in the viewport and in thumbnails.
- **Blender 5.3 colour config** — replaces Blender 5.2; projects and presets that used 5.2 open with it unchanged.
- **Fixed: pixel aspect** — **Detected** now applies a pixel aspect kept in the file's container (anamorphic QuickTime clips stayed unstretched), and **Custom** shows its two value fields.
- **Fixed: freehand lines** — a fast stroke could run past where the pen lifted, and a stroke could look different in an export than on screen.
- **Fixed: very large frames** — a note on a frame wider than the graphics card's largest texture could end the app, and its card had no picture.
- **Fixed: difference mode** — the viewport's background shows outside the two pictures.
- **Notes panel** — the tools are slightly smaller and the panel opens at its smallest height.

What's new in 3.0.2

- **Audio files** — WAV, AIFF, MP3, FLAC, M4A and the other audio formats open and play, in the single view, as playlist clips and as dual view sides.
- **Waveform on the playbar** — it follows the timeline: a playlist's clips end to end, dual view's two sides overlaid in their colours.
- **Fixed: playlist audio** — a playlist played its first clip's sound under every clip.
- **Fixed: dual view background** — the dimmed area around the picture follows both pictures.
- **Fixed (Windows): hardware decoding switch** — turning it off now uses software decoding for ProRes, FFV1 and APV too.

What's new in 3.0.1 (Windows)

- **Fixed: file paths** — media paths are stored and shown plainly.

What's new in 3.0

- **Rebuilt** — QCView 3 is a new application under the same name: rewritten in Rust, with the picture and the interface both drawn on the GPU. It installs over 2.x through the same channels. 2.x projects and notes open as they are; settings start from their defaults.
- **Look** — a new interface: softer greys, rounded section tiles in the rails, less blue. The bottom of the window is one stack of three bands: a status strip, the transport, and the timeline scrubber.
- **Timeline** — one scrubber carries the ruler, the playhead, in / out, the cache line and a faded audio waveform. The overview bar is gone: double-click fits, middle-drag pans, `Ctrl/Cmd` + `=` and `-` zoom.
- **Editing** — no edit mode. Dual view and playlists are edited directly on thin clip bars under the scrubber, with a popover for exact values.
- **Playlists** — the loaded playlist's clips are a tree in the Media section: click to seek, drag to reorder, drop to add.
- **Color** — minColor is the default engine and OCIO the option. Each clip carries one whole chain; clips without one follow a project default, and **Apply to all clips** copies a chain across the project. Presets are starting points in one list for both engines: an edited chain becomes "Custom" and can be saved as a preset.
- **Color panel** — a drawer above the timeline, with the waveform inside it. `Ctrl + 3` toggles it; Notes (`Ctrl + 4`) opens in the same place.
- **Scene LUT and Export LUT** — on OCIO chains, a Scene LUT card takes a `.cube`, `.3dl` or `.csp` LUT or an ASC CDL (`.cc`, `.ccc`, `.cdl`, with a Correction ID). **Export LUT…** writes a clip's chain as a 65-point `.cube` from either engine.
- **Video gamma** — a toggle that shows a chain's SDR picture the way an unmanaged Rec.709 desktop does. It reaches the screen, the outputs, screenshots, note images, thumbnails and Export LUT; the waveform keeps reading the accurate picture.
- **HDR** — no display mode to pick. The picture uses the screen's HDR headroom when it has some; on an SDR screen a yellow pill says when highlights clip, and the Highlight Knee brings them in.
- **Windows** — a DirectX 12 renderer. SDR monitors get a 10-bit picture and HDR monitors a floating-point one, switching as the window moves between them. The title bar, menu row and rails are one dark surface. A machine with no usable graphics device gets a clear message instead of a blank window.
- **Scopes** — waveform only; the vectorscope is retired. In dual view, A and B overlay in the waveform.
- **Dual view** — the A / B chips, the mode buttons, the seam / gain slider and Save sit on the status strip. Save asks for a name. A is cyan and B a muted tan, on the chips and on the timeline lanes. Hover thumbnails come as a pair.
- **Live sources in dual view** — a live feed can be either side, against a file, a sequence or another live feed. A live side starts muted; its chip's speaker pill unmutes it.
- **Notes** — a drawer in the Color panel's slot. Violet markers on the scrubber show where notes are: filled for an open note, hollow for an addressed one; a click seeks. The HTML export is a synopsis table with a lightbox, and edits made in minNotes are merged while the panel is open.
- **Annotations** — fixes: undo no longer crosses clips, redo restores a new note whole, hit tests follow the drawn line, and the selection outline stays out of screenshots.
- **Screenshots** — named after the media. PNG 16-bit joins PNG, JPEG and TIFF 16-bit; alpha is kept when the media has it; an option draws the safety guides in.
- **Thumbnails** — every thumbnail goes through the clip's colour chain; the hover thumbnail follows the pointer.
- **Image sequences** — DPX, TGA and BMP sequences join EXR, TIFF, PNG and JPEG.
- **Inspector** — Linked Projects with Open / Copy / Reveal; pixel aspect and rotation pickers. Adobe project metadata is read from the file directly, without ExifTool.
- **Output** — one card per output with a status dot and a switch; the feed starts muted. Dual view sends audio to the outputs. For AJA, use QCBridgeA 0.0.2 or later, which plays back more smoothly.
- **Removed: Stream output** — the SRT / RTMP output card is gone; NDI covers it. SRT streams still open as sources (File ▸ Open Stream…).
- **Removed: view modes** — Minimal Mode, Show All Panels, the Status Bar toggle and View ▸ Timeline. Compact Mode and the rail and drawer toggles remain.
- **Removed: Display LUT** — and with it the display mode list and the OCIO Output column; QCView now picks the output for the screen it is on.
- **Shortcuts** — the Keyboard Shortcuts card has a filter.
- **Window** — dragging the picture moves the window, in Compact Mode too. A saved project shows its file name in the window title, with a • for unsaved changes.
- **Languages** — the same eleven languages besides English. Strings new in 3.0 are drafts in every language, not yet reviewed.
- **Licenses** — About ▸ Licenses… opens the full third-party notices, which now ship in both the Windows and the macOS package.
- **Under the hood** — FFmpeg 9.0.2, OpenColorIO 2.6 running as native shaders, a half-float working image.

What's new in 2.7.3

- **Shortcuts on Windows** — a `.lnk` shortcut to a clip, a still or any frame of an image sequence opens the clip it points to, from the Open and Add dialogs, a drop onto the viewport, a rail or the timeline, the command line and Explorer. The project lists the target, so recents and sidecars follow the real file. A shortcut whose target is gone says so in a toast.
- **Right rail** — the seam between the viewport and the right rail can be grabbed again. Its grab zone had shrunk to the one-pixel line itself (the rail was sitting on top of the rest), so a near miss landed on the viewport and dragged the window instead. Both rail seams and the Color panel's now take the press on either side of the line.

What's new in 2.7.2

- **Languages** — Russian and Ukrainian join the nine: pick either in Settings ▸ Interface ▸ Language. The Blender session strings from 2.7.0 and the file-type and unsupported-media messages from 2.7.1 are now in every language. All of it machine translated and reviewed by a second pass, not yet read by native speakers; corrections are welcome through the translations folder.

What's new in 2.7.1

- **File types** — one list of what QCView opens now governs the Open and Add dialogs, drops, recents and the command line. A folder or a file of another kind is refused at the door with a toast; a mixed drop reports how many were skipped and which kinds. The video list grew: MPEG-TS variants, MPEG-PS, 3GP, WMV, FLV, Ogg video, DV, Motion JPEG and DPX join the usual containers.
- **Unsupported media** — a file QCView cannot play (ARRIRAW, a stream that will not open, a file that is not media) no longer covers the viewport with a card. The viewport is left on its background, a toast says why, and the item's row in the Project panel carries a warning badge until a later load of it succeeds. Loading another file takes the toast down at once.
- **Windows: Always on Top** — with the pin on, the menus, context menus and tooltips could open underneath the window after leaving Compact Mode or after another app had been in front. They open above it now.
- **Windows: Compact Mode** — the strip's buttons sometimes needed two clicks, and the pin could read out of step with its state. One click, every time.

What's new in 2.7.0

- **QCBridge for Blender 0.4** — QCView is the listener now. Toggle **File ▸ Connect to Blender** on and start a session from the Blender host panel on this machine: the add-on hands QCView a card, QCView listens on the card's port, the replica streams to it, and the clip's chain follows the host's colour setup. Nothing is launched, and QCView does nothing for Blender until you toggle it, every launch. **Settings ▸ Blender sessions** is the same switch and shows the state and the host's red notes. A joining viewer gets a picture within a second.
- **Blender colour** — the stream is scene-referred, PQ with 100 nits at scene 1.0, converted from the file's real working space (Blender 5.2's per-file Working Space included). The clip gets the Input that decodes it (`Rec.2100-PQ Scene` on OCIO, `Rec.2020 · PQ 100` on minColor), colour management turns on if it was off, and a **Host display** pin renders the host's view transform for the host's Display Device, so QCView shows what the artist sees. A chip on the live strip shows it and switches it. The host's display and view only have to exist in your active config; the Blender 5.2 switch is offered when they do not.
- **Annotations** — a stroke may start or run off the picture; it keeps following the cursor, and only the part over the picture is drawn, saved and exported. A gesture that never touches the picture leaves nothing.
- **minColor** — the Rendering reel offers Un-tone-mapped; the OpenDRT looks stay underneath for chains that carry one.

What's new in 2.6.2

- **Windows** — on a PC set to light app mode, the title bar and window border were white around QCView's dark window. They are dark now, whatever the Windows setting.

What's new in 2.6.1

- **Type** — the interface is set in Geist and Geist Mono throughout: one sans for labels, one mono for timecode, frame counts and values.
- **Motion** — every hover now ramps rather than snaps: project bin rows, playlist clips, the Color panel's strips and LUT tiles, note cards and buttons, the A/B chips, spin-box arrows and the timeline wells join the buttons and menus that already did.
- **Playlists** — after seeking in a playlist, pressing play could leave the playhead frozen at the seek point while the picture ran on and the audio stuttered; seen with a clip carrying eight audio channels. Playback now follows the seek every time.

What's new in 2.6.0

- **Languages** — QCView speaks Chinese (Simplified), Japanese, Korean, German, French, Spanish, Portuguese (Brazil), Italian and Polish. Pick one in Settings ▸ Interface ▸ Language; it applies at once. These first catalogs are machine translated and reviewed, not yet read by native speakers, so they say so in the picker; corrections are welcome through the [translations folder](https://github.com/cbkow/QCView-Player/tree/main/translations).
- **Always on Top** — a pin on the transport row and in the Compact strip, or View ▸ Always on Top (⌥⌘T / Ctrl+Alt+T), keeps the window above others and is remembered.
- **Look** — softly rounded controls, cards and popups, buttons that ramp on hover and answer a press, popups that fade in. Text fields are proper wells with a border that lights on focus; the Open Stream dialog's fields no longer clip their text.
- **Remembered** — volume and mute persist across launches, as the language does.
- Menus draw their own rows on both platforms, so Windows in light mode shows them correctly.

What's new in 2.5.9

- **Windows** — the menu bar's labels are readable when Windows runs in light mode (they were black on the dark bar). Compact Mode on Windows 10 no longer shows a white border on the sides and bottom of the window.

What's new in 2.5.8

- **Windows** — Compact Mode's window is now drawn by Qt's expanded client area: the thin painted border that sat above the picture is gone, the window keeps the Windows 11 rounded corners and shadow, and the edges still resize and snap.

What's new in 2.5.7

- **AJA SDI / HDMI output** — with [QCBridgeA](https://github.com/cbkow/QCBridgeA/releases) installed, the Output section drives an AJA device (tested on a T-TAP Pro): the viewport and the mixed audio go out over SDI and HDMI as 10-bit RGB, at 1080p, 720p or UHD, at the source's frame rate. See [Output](/output/).
- **Transfer per output** — each output that carries it has a transfer: SDR Rec.709, PQ Rec.2100 or HLG Rec.2100. It is what the wire is told and signals; the picture goes out as the viewport shows it, so the display is chosen once in the colour panel (OCIO or minColor) and a PQ or HLG feed from Premiere Pro or After Effects passes straight through. PQ adds the mastering metadata a monitor reads: Rec.2020 or P3-D65 primaries, peak, MaxCLL and MaxFALL. Changing the transfer re-tags the running output without a stop and start.
- **Raster per output** — for a sink that leaves it to QCView: Auto sends UHD (3840×2160) for anything above 1080p and 1080p otherwise, switching when the source changes; 1080p and UHD fix it.
- **Output section** — one card per output and for the stream: the name, one word of state and Start / Stop in the header, a summary line while the card is closed, the controls behind a chevron. The feed mute and the guides and notes layers are a row of chips at the top.
- **Windows** — File ▸ Exit (Ctrl+Q); macOS keeps Quit in the application menu.
- **Fixes** — two QML binding loops in the Inspector (the card title and the chip-row label) no longer log on every launch.

What's new in 2.5.6

- **Stream output** — the Output section can send the viewport and the mixed audio to a review service such as Louper, or to any SRT listener or RTMP server, as H.264 + AAC encoded inside QCView by the hardware encoder (VideoToolbox on macOS, Media Foundation on Windows), with no OBS in between. URL and stream key, video bitrate, resolution, frame rate, Baseline or Main profile, audio bitrate and SRT latency, live counters while it runs, and a session that reconnects on its own if the connection drops. See [Output](/output/).
- **Output section** — Output moves out of Settings into its own collapsible section in the left rail, and the sink rows get a Start / Stop button like the stream's.
- **Notes on live feeds** — a note on a Premiere Pro, After Effects or SRT feed freezes the feed and captures the frame. Notes live in the project's `.qcview/streams/` folder under the item's name, stamped with the capture time and the host's timecode; an unsaved project shows a Save tile first. Space freezes the feed and brings it back, Escape returns to live, clicking a note shows its frame again for review, ← / → walk the notes, and the outputs show what the viewport shows. A LIVE / REVIEW pill in the Notes panel and the live strip say which you are looking at. Exports head stream notes with their capture time, and **Open in minNotes** hands the notes folder to minNotes 1.0.3.
- **Live audio** — Premiere Pro's audio no longer chops: the jitter buffer fills to its target before it plays and fills again after an underrun.
- **Live feeds and the transport** — the transport keys no longer pause or mute a live feed; M still mutes it. In dual view with a live side, stepping and shuttling while paused no longer silence the live side.
- **Projects** — Save As to another folder carries a stream's notes with it; the live strip gains a Notes panel button.

What's new in 2.5.5

- **Output on Windows** — the NDI feed from the D3D11 renderer no longer skipped every other frame, and a frame reaches the sink within milliseconds of the GPU finishing it instead of at the next draw: two frames behind the viewport at a receiver on the same machine, down from four. Dual view with a live side (a Premiere or After Effects feed) now publishes while QCView's own transport is paused, on both platforms.
- **Output frame rate** — a live feed tells the sink its real rate (a 23.976 Premiere sequence goes out as 23.976, not 25), so receivers pace it correctly.
- **Interface** — the view-mode buttons above the viewport use clearer icons for single, side-by-side, split wipe and difference; the Keyboard Shortcuts card keeps its spacing below the scopes with nothing loaded.
- **Diagnostics** — the live-feed reader's log line now counts frames it never took and duplicates it was handed, and `QCV_BRIDGE_TRACE=1` logs each one.

What's new in 2.5.4

- **Live audio from Premiere Pro** — with QCBridgeAE 0.3.1 and **Audio Stream** ticked for the device in Premiere's Playback preferences, the sequence's audio arrives beside the picture over the bridge: the Inspector's Audio card shows the stream's state, rate and channels with per-channel meters, **Listen in QCView** plays it (off by default — Premiere is playing it already), 5.1 and 7.1 fold to stereo by the same routing rules as files, **Mute scrub audio** applies to it, and an **A/V sync (Live)** offset per host application delays the audio or holds the picture. Live sides in dual view carry their audio into the mix.
- **Dual view** — the per-side mute on the A and B chips is a lit / recessed pill instead of a two-grey icon, and the Inspector's Audio card reads the inspected side's own source.
- **Output** (first step) — Settings ▸ Output lists installed output sinks. Switched on, QCView publishes what the viewport shows (splits, OCIO, guides and notes included) and the mixed audio to that sink as a separate application, only while it is attached, with a feed mute and a choice of included layers. The NDI® sink that uses it is a separate download, coming next; nothing is sent unless an output is on.

What's new in 2.5.3

- **Audio** — playback no longer pops or crackles as it keeps in sync with the picture. Every audio cut (pause, resume, seek, loop wrap, sync correction) is now a short fade, seeks land on the exact sample instead of up to a frame early, audio waits for the first picture after play or seek so it never runs ahead, and the sync servo corrects more gently and re-seeks far less often. A long-standing one-sample-per-block drop in the rate matcher that produced a faint crackle under every servo correction is also fixed. Applies to single clips, dual view and playlists.

- **Safety guides** — new **Meta Feed Vertical 4:5** guide (1080×1350, 250 px top and bottom), and the Meta Reels and Stories guides are now one **Meta 9:16** guide, following Meta's unified Reels / Stories safe zone (14% top, 35% bottom, 6% sides).

What's new in 2.5.2

- **minColor engine** — a second colour engine beside OCIO, built from the minColor core that also powers the minColorAE plugin. Pick **OCIO** or **minColor** in the Color panel's preset bar; the one On / Off switch covers both. The chain is **Input** (gamut + transfer, per clip) → **Highlight Knee** (per clip) → **AgX** → **Rendering** (Un-tone-mapped or OpenDRT) → **Display**. Per-clip pins, badges, presets, screenshots, LUT export and the scopes all work the same way as under OCIO, and each engine keeps its own settings and preset list when you switch.
- **minColor presets** — ACEScg, ACES 2065-1, Linear Rec.709 (with and without AgX), Linear Rec.2020 (with and without AgX) and P3 PQ, each to sRGB for SDR, to EDR P3 (macOS) and to Rec.2100 PQ (Windows). All are un-tone-mapped; OpenDRT is only ever a choice you make in the Rendering reel.
- **Highlight Knee** — a hand-set knee start now always bends smoothly without overshooting (the old curve could dip above the display peak with a late start).
- **Scopes** — a per-clip **Transfer** override pill on video, image sequences and stills for files whose transfer is untagged or wrong, live streams carry their own tags, and the waveform has manual scale chips (**Auto · % · nits**). SDR and scene-referred white sit at 100 nits on the nits scale.
- **Image sequences on Windows** — frame paths with non-Latin characters (CJK and others) load again (#6).
- **Compact Mode** — `Ctrl + Shift + C` (⇧⌘C): the window becomes the picture plus one slim strip with play / pause, the timecode, a scrub line and an exit button, and loses its title bar; drag the timecode to move it. `Esc`, the shortcut again or the strip's ✕ brings every panel back as it was. Minimal Mode (`Ctrl + 0`) is unchanged.
- **Transport bar** — the in and out point icons were the wrong way round.
- **Mercury Transmit** — a producer that quit without closing no longer leaves a stale frame ring behind.

What's new in 2.5.1

- **Dual view: frame stepping** — stepping with ←/→ (or Q/E) no longer re-decodes the whole GOP on the B-frame / long-GOP side on every press, and that side no longer flashes back to the keyframe while it catches up. Both sides land on the exact frame at once. Jumps hold the previous frame until the new one is ready instead of showing the run-up.
- **Project panel** — the loaded item is a rounded blue chip with an outline, the same as the current clip in the Inspector's playlist list; the left accent rule is gone.

What's new in 2.5.0

- **Colour per clip** — each clip now keeps its own Input, Look, Scene LUT and Highlight Knee (the Color panel's **Clip** group). The Output, View and Display LUT (the **View** group) stay shared by everything on screen. In dual view, A and B each render through their own chain; pick a side with the **A** / **B** tabs. Clip chains are saved with the project, and clips that have one show a badge in the project panel and on the A/B source chips.
- **Color panel layout** — three groups, left to right: **Setup** (presets and the OCIO config), **Clip** and **View**. It works the same in single and dual view. A preset sets both halves: its clip half on the selected clip, its view half on the View. ↺ on a clip column goes back to the default.
- **Bulk colour in the project panel** — right-click selected clips for **Input ›** (a searchable picker, with the inputs already used in the project on top), **Use Clip Chain of "…"** and **Reset Clip Chain**.
- **Scopes** — GPU **Vectorscope** and **Waveform** sections in the right rail. The waveform reads in nits on HDR sources (with 203-nit reference white), shows a **Frame · Max** peak readout, and in dual view reads each side from its own file.
- **Highlight Knee** — an optional chain step that compresses highlights above a chosen peak into the display's range, with an amber **KNEE** pill in the viewport while it is active. The Inspector shows the file's HDR metadata (MaxCLL / MaxFALL / mastering peak).
- **Viewer aids** — Exposure (in stops), Gamma and Channel view (RGB / R / G / B / A / luma) for inspecting the source. They are never saved in presets or baked into exports.
- **ASC CDL** — .cc, .ccc and .cdl files load in the Scene LUT slot, with a Correction ID field for collections.
- **Super-whites and sub-blacks kept** — values outside the legal video range now reach OCIO on every decode path (hardware, software and dual view) instead of being clipped. A range chart reads 109 % everywhere; before, software-decoded video and Windows dual view read 100 %.
- **Untagged video is BT.709 on every path** — untagged SD clips no longer decode as BT.601 on some paths and BT.709 on others.
- **Windows: 10-bit video levels** — 10- and 12-bit video no longer leans slightly green (the fix 2.4.1 made on macOS).
- **Windows: dual view** — full frame rate at 4K with far less CPU, and a fix for an intermittent 10–17 second freeze when entering dual view. Dual-view screenshots now capture the dual picture.
- **Menus take typing** — text typed in pop-up menus and pickers no longer triggers app shortcuts (Backspace and Delete could delete the selected project items).

What's new in 2.4.1

- **PQ P3-D65 masters** — a new **ST2084-P3-D65** input in the Blender 5.2 OCIO config for HDR deliverables mastered in P3-D65 with the PQ curve (e.g. Resolve's "P3-D65 ST2084"). Previously these could only be read as Rec.2100-PQ, which treats the P3 values as BT.2020 and oversaturates the greens. The ACES 2.0 config already carries it as `ST2084-P3-D65 - Display`.
- **ST2084-P3 presets** — five new Blender 5.2 presets for PQ P3-D65 masters: sRGB and Rec.1886 (SDR), EDR sRGB (macOS EDR and Windows scRGB), EDR P3 (macOS) and Rec.2100-PQ (Windows HDR10). They convert colorimetrically with no tonemap, so the master is shown as graded; the SDR presets clip above 100 nits.
- **Screenshots and note images in HDR modes** — screenshots, note thumbnails and exported reports taken while the viewport is in an EDR, scRGB or HDR10 mode are now saved as correct SDR sRGB images, using the SDR version of the active view (e.g. ACES 2.0 HDR 1000 nits → ACES 2.0 SDR). Before, they came out dark and clipped (EDR/scRGB) or flat and washed out (HDR10). Notes captured in an HDR mode before 2.4.1 keep their old images.
- **10-bit video levels (macOS)** — hardware-decoded 10-bit video now removes the video-range levels at 10-bit precision. Before, neutrals leaned slightly green, most visibly in HDR shadows.

What's new in 2.4.0

- **Live sources from After Effects and Premiere Pro** over Mercury Transmit with the [QCViewBridgeAE](/qcbridge/adobe/) add-on (separate download).
- The [QCViewBridge for Blender](/qcbridge/blender/) add-on has been upgraded with system tray apps and auto launching Blender on the server systems. (separate download. See the [link](qcbridge-blender.md) for more details.)
- **Live sources in dual view** — an SRT stream or an Adobe host can be either side, or both.
- **Dual view with empty sides** — refinement to dual view behavior so that it’s not longer dependent on having a single media-item loaded first. Dual View can be toggled when empty.
- **Drag the viewport to move the window** ( Can be disabled in Settings → "Drag viewport to move window").
- **Drag into viewport for Dual Views** - Added support to drag media from file browsers or the project bins into either side of the viewport when in Dual View modes.
- **Drag into timelines** - Added drop zones in the timeline tracks to drop media from file browsers or project bins.
- **Review speed** — can speed up or slow down playback.
- **Streaming File Sync Enhancements** — video items trigger a lightweight read-ahead to force streaming services, like LucidLink, to download frames ahead of the playhead.
- **Dual view fixes** — fixed playback after seeking for b-frame media when in a Dual View.
- **App Size** — Builds on macOS and Windows were pruned and file sizes are a bit smaller.

What's new in 2.3.3

- Fixed a regression bug in software decoding of intra-frame media.

What's new in 2.3.2

- Viewport background now shows the bounds of transparent media: the area outside the picture is tinted grey to create a letterbox/pillarbox shape around the media.

What’s new in 2.3.0

- Upgraded from FFmpeg 8.1.2 to 9.0.1 on both platforms
- Added ProRes RAW support
- Added animated WebP support
- Upgraded display path for higher-than-8-bit video sources.
- Improved software decoding of intra-frame Codecs.
- Improved software decoding in Dual View setups.
- Added Vulkan ProRes support in Dual View on Windows (huge performance boost for Windows)

What's new in 2.2.7

- **Avid DNx 4:4:4 levels** — untagged DNxHD/DNxHR 4:4:4 (RGB included)
  is now read as video-level (legal range) by default, matching how Avid
  and After Effects interpret it, so Avid RGB exports come up with true
  black without touching the Range pill. Explicit container tags still
  win, and the Inspector's Range-tag row now shows the container's tag
  separately from what the decoder reported.

What's new in 2.2.6

- **Container & codec detail in the Inspector** — the File card now names
  the container (QuickTime, MP4, MXF…) and, for MXF, the operational
  pattern (**OP1a** vs **OP-Atom**), plus the authoring tool recorded in
  the file.
- **Avid DNx flavors** — DNxHD/DNxHR clips show their real bandwidth name
  (DNxHD 36 / 115 / 145 / 175 / 220, the **x** 10-bit variants, DNxHD 444,
  DNxHR LB / SQ / HQ / HQX / 444) instead of a generic "DNXHD".
- **Bitrate row** — video-stream bitrate (or DNxHD's fixed nominal) with
  the whole-file average alongside, for every container.
- Existing projects pick the new fields up automatically on open via a
  quick header re-probe — no re-import needed.
- **Avid DNxHR 444 fix (macOS)** — DNxHR 444 12/10-bit files written by
  the Avid codec (After Effects / Media Composer) with the adaptive
  colour transform enabled decoded with green/magenta macroblock
  speckle. QCView's FFmpeg now decodes them correctly.
- **Range pill for RGB sources** — Auto now tells you what it resolved
  to (tag, or the assumed convention: YCbCr → limited, RGB → full/as
  stored), the Color card shows the container's range tag, and
  **Limited** expands video-level RGB (16–235) for RGB codecs such as
  DNxHR 444 RGB. MXF RGB essence now reads its range from the
  descriptor.

What's new in 2.2.5

- **Pointer tool for annotations** — select any stroke to move it, scale it
  from the corner handles, or delete it. Full undo support. Opening the
  Notes panel now arms the freehand pen automatically.
- **Go to frame / timecode** — click the frame or timecode readout above
  the transport bar, type a target, and jump straight there. Accepts
  drop-frame timecode and bare digits (`1000` → `00:00:10:00`).
- **Window memory** — QCView now remembers its window size and position
  across launches, with safe recovery when displays change. View ▸
  Default Size & Position resets it.
- Oval annotations can now be erased anywhere on their outline, not just
  near two spots.
- Reopening a video from the bin returns it to the top of Open Recent.
- The timeline toolbar divider no longer cuts across the side margins.

What’s new in 2.2.4
- SRT streaming improvements
- Upgraded the Blender OCIO profile to 5.2 (Includes EDR improvements and several camera profiles to bring it closer to parity with ACES studio packages)

What’s new in 2.2.3
- Added framework to support SRT streaming

What’s new in 2.2.2
- Added a setting to disable audio when scrubbing
- Added a metadata field in the Inspector to show codec specifics such as "ProRes 422 LT"
- Margin tweaks on a few panels
- Added left/right arrow as ALT keyboard shortcuts for previous/next frame

What’s new in 2.2.1
- Automatically rotates mobile videos with portrait orientation metadata
- Added a new option in the inspector panel to manually rotate videos

What’s new in 2.2.0
- added a thumbnail contact sheet to the EXR layer picker in the Inspector panel
- fixed a few bugs around EXR loading and playback
- added a waveform audio visual to the timeline and a setting to toggle it

What’s new in 2.1.10
- UI tweaks and bug fixes

What’s new in 2.1.9
- Improved audio scrubbing. It still pitch-shifts when slower than 1x speed, but no longer pitch-shifts when faster than 1x
- Minimized latency when scrubbing
- Fixed a bug when loading a solitary EXR image.

What’s new in 2.1.8
- Improved audio sync and added pitch-shifting audio for scrubbing + FF/RW 

What’s new in 2.1.5
- tighted up the UI in the timeline, tracks and other elements are less tall
- sidebar rails now fully close
- there is a new setting to always load the app in minimal mode
- a new tooltip and modal system is added, and more tooltips are included

What’s new in 2.1.4

- fixed an issue with odd-width videos with the software scrubbing path on Windows
- added triangle markers on the timeline for notes

What’s new in 2.1.3

- Moved screenshot exporting to its own thread.
- Added options for screenshot exports in settings: PNG, TIFF, and JPEG
- Added messaging on the bottom toolbar for screenshot progress

What’s new in 2.1.1/2.10

- Improved scrubbing for MP4s and other B-frame media
- This release is v2.1.1 on MacOS and v2.1.0 for Windows. Windows didn't need the last-minute regression fix. We will get back in sync for the next release.

What’s new in 2.0.9

- Added track identifiers to the left of the timeline; this is mainly to keep the playhead and grab handles of the zoom/pan tool away from the app’s edges.
- Fixed persistence on image sequence FPS when switching to other media and back.
- Added a dual-view panel for saving dual-view sessions and moved dual-views out of the media panel
- Made the entire surface of collapsed sidebars a trigger to open the rails.
- Removed the max size from the media bin—-eliminating dual scroller contention
- Fixed a glitch where the minimal mode menu option hid the frame counter row
- Added detection for ARRI RAW mxfs and a message to guide users to Resolve or other apps
- Added video range overrides to the scrub decoders (single and dual media flows)
- Added a dark background behind the MacOS icon for light-mode users.

What’s new in 2.08

- Editing in dual-view and playlist modes has better viewport feedback with slips and trims.
- Added a difference mode option for dual-views
- MacOS now checks for and optionally installs updates

What's new in 2.06
- UI tweaks for better panel and selection legibility
- UI tweaks to the playhead in dual-view and playlist edit modes
- Better scrubbing in dual-view modes with video sources
- Added grab handles to the timeline's zoom/pan tool
- Fixed an edge-case crash in playlist mode with thumbnails
- Added a height limit to the thumbnails so vertical videos don't occupy so much viewport space
- Added a loading spinner--especially helpful for large projects that take a moment to load

What's new in 2.04
- Slight UI change to playhead when a timeline track is in edit mode.
- Fixed a bug where thumbnails didn't respect clip edits in dual-view mode.

What's new in 2.03
- Fixed issues in dual view mode when two clips with different FPS were compared.
- Fixed issues with dual view when two ProRes clips were loaded in systems with NVIDIA gpus.

What's new in 2.02
- fixed glitches with windows resizing.
- fixed glitches with the playhead flickering on seek operations.

What's new in 2.01
- new UI and backend - a complete rewrite of the frontend.
- stereo audio mixing for 5.1 SMTPE broadcast master video review.
- added extended linear sRGB as an HDR option for Windows.
- OCIO default presets are now based on app display mode.
- vulkan HW accelerated decoding for ProRes in Windows.
- new dual view and playlist flows. new edit modes for both.
