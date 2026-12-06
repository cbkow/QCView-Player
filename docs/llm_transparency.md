---
title: LLM Transparency
permalink: /llm/
nav_order: 18
---

## Full Disclosure:

Simply put: Yes, I use LLM's on QCView. Many previous iterations of this app, under various names like ump and umpv (note that this is not to be confused with mpv's umpv but a coincidentally named QCView predecessor), predate heavy LLM usage, and many of their architectural choices still live in QCView. 

I realize this may be uncomfortable for some, but I can share that this app has been a personal windmill of mine for several years, creating a video player/image-sequence flipbook that meets my specific needs. Maybe that makes a difference. 

### Specifics:

I use Claude Code heavily for QCView. But not with any proprietary headers or private camera-vendor APIs in QCRAW. Private SDK headers and API work is completely isolated from Claude or other online LLMs and lives in locally hosted islands with local LLMs. Claude doesn't have access to this data, and nothing leaks to the main repos or QCview/QCRAW development.

![Don Quixote fighting windmills](images/Don_Quixote_fighting_windmills.jpg)
Image source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Don_Quixote_fighting_windmills.jpg)