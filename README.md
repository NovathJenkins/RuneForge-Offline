# RuneForge Offline

Download **[RuneForge Offline 1.21.0 for Windows x64](https://github.com/NovathJenkins/RuneForge-Offline/releases/download/runeforge-v1.21.0/RuneForge-Offline-1.21.0-Windows-x64.zip)**.

1. Extract the whole ZIP to a permanent folder.
2. Run **Enable Offline Network Lock.cmd** once and accept Windows administrator setup.
3. Run **Play Offline Game.cmd**, then choose **Creative** or **Ironman**.
4. Use **Stop Offline Game.cmd** to save and exit.

## Updating an existing installation

Run **Update RuneForge.cmd** in your existing game folder. It saves/closes the game, downloads only the changed files for each missed release, verifies checksums and keeps your Creative/Ironman saves and plugin settings. Application and user-data backups are retained under `.offline/update-backups`. If a copy is interrupted, run the updater again to recover before playing.

Already on 1.0.0? Download **[the small updater ZIP](https://github.com/NovathJenkins/RuneForge-Offline/releases/download/runeforge-v1.21.0/RuneForge-Updater.zip)** and extract its contents into your existing `RuneForge-Offline` folder, beside `Play Offline Game.cmd`. Then run **Update RuneForge.cmd**. Do not replace your installation with a new empty game folder.

Only the manually launched updater contacts GitHub. Gameplay remains network-blocked. Updates do not require a GitHub login, Python, Git, or another runtime download.

Java, Node, game cache and dependencies are included. No RuneScape account is required. Gameplay uses localhost only; the dedicated runtimes are blocked from external networks. Both modes start with fresh local saves and plugin settings. Your regular RuneLite is separate.

Creative includes maxed skills, gear/catalogue controls, boss/raid/wave practice, phase checkpoints and optional testing aids. Ironman is a separate progression save. This is a community emulator; content and mechanics can differ from the live game.

The release ZIP includes corresponding application sources at its root and RSProx sources under `SOURCE/rsprox`, plus their licenses. Retain the license notices. This project is not affiliated with Jagex or RuneLite.

Checksums are attached to the release. The private development repository and personal saves/settings are not published here.
