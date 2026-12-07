# RuneBox

## New installations

1. [Download RuneBox for Windows x64](https://github.com/NovathJenkins/RuneForge-Offline/releases/download/runeforge-v1.26.6/RuneBox-1.26.6-Windows-x64.zip) and choose **Extract All**.
2. Open the extracted **RuneBox** folder and run **Update RuneBox.cmd** to install [version 1.26.8](https://github.com/NovathJenkins/RuneForge-Offline/releases/tag/runeforge-v1.26.8).
3. Run **RuneBox.cmd** and choose **Creative** or **Ironman**.

**Already installed?** Close the game and run **Update RuneBox.cmd** in your current folder. Version 1.26.8 adjusts Verzik P2 timing and adds shared attacks and live HP percentages to Maiden practice.

First launch handles setup. Approve the Windows administrator prompt for the offline network lock. A **RuneBox** desktop shortcut is added for next time. No account, Java installation, or command-line steps are needed.

Close the game with **X** to save and stop the local server. **Log out** to return to the character chooser. Keep the extracted folder to preserve your progress; do not play from inside the ZIP.

## Updating an existing installation

Run **Update RuneBox.cmd** in your existing game folder. Older installations use **Update RuneForge.cmd** for the first update to RuneBox. The updater saves and closes the game, downloads changed files, verifies checksums and keeps your Creative and Ironman saves and plugin settings. Backups remain under `.offline/update-backups`. If a copy is interrupted, run the updater again before playing.

If your installation has no updater, download **[the RuneBox updater](https://github.com/NovathJenkins/RuneForge-Offline/releases/download/runeforge-v1.26.6/RuneBox-Updater.zip)** and extract it into your existing game folder, beside `Play Offline Game.cmd`. Run **Update RuneBox.cmd** from that folder to keep your progress.

Only the manually launched updater contacts GitHub. Gameplay remains network-blocked. Updates do not require a GitHub login, Python, Git, or another runtime download.

Java, Node, game cache and dependencies are included. No RuneScape account is required. Gameplay uses localhost only; the dedicated runtimes are blocked from external networks. Both modes start with fresh local saves and plugin settings. Your regular RuneLite is separate.

Creative includes maxed skills, gear/catalogue controls, boss/raid/wave practice, phase checkpoints and optional testing aids. Ironman is a separate progression save. This is a community emulator; content and mechanics can differ from the live game.

The release ZIP includes corresponding application sources at its root and RSProx sources under `SOURCE/rsprox`, plus their licenses. Retain the license notices. This project is not affiliated with Jagex or RuneLite.

Checksums are attached to the release. The private development repository and personal saves/settings are not published here.
