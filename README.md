# avatar-studio-updates

Updates for Avatar Studio. The studio reads `live.json` here every ten minutes and offers what is newer than the installed version.

- `live.json`: the newest update for each installed setup, with its size and SHA-256.
- `VERSION-for-SETUP.avatar-update`: an update. `tools/live.py` in the source repository makes both.
- `films/windows.json`: the 3D templates with every file they need and its SHA-256. The studio looks here when its page 3D Templates is opened and loads what changed. `tools/film_publish.py` in the source repository makes it.
- `films/files/`: these files, compressed with gzip and named after the SHA-256 of their content.

The template programs are made with [Bloodshot](https://github.com/anomalyco/bloodshot) (MIT) and come with the LGPL build of [FFmpeg](https://ffmpeg.org) as separate DLL files. The licences are among the files of the list (`bin/*LICENSE*`, `bin/*NOTICES*`, `bin/OFL-*`). This FFmpeg build is n8.1.3-1018-g945159fc5b of https://github.com/FFmpeg-Builds/FFmpeg-Builds (release autobuild-2026-11-30-12-45); its source is https://github.com/FFmpeg/FFmpeg at commit 945159fc5b.

This repository has to be **public**, or the studio cannot read it. Whoever can write here can change the studio on every computer that uses it.
