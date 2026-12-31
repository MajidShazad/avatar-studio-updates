# avatar-studio-updates

Updates for Avatar Studio. The studio reads `live.json` here every ten minutes and offers what is newer than the installed version.

- `live.json`: the newest update for each installed setup, with its size and SHA-256.
- `VERSION-for-SETUP.avatar-update`: an update. `tools/live.py` in the source repository makes both.

This repository has to be **public**, or the studio cannot read it. Whoever can write here can change the studio on every computer that uses it.
