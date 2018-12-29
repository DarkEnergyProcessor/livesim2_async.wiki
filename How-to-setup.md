How To Setup
============

This page will guide you step-by-step how to run DEPLS2 for the first time. The key of getting DEPLS2 run is not hard, but not easy either.

System Requirements
-------------------

Before you proceed, make sure your device comply these requirements

* At least 1.3GHz dual core. Beatmap with many notes on-screen requires more power and RAM

* At least 384MB of free RAM.

* OpenGL 2.1 or OpenGLES 2 capable graphics card.

* Windows: Windows Vista or above.

* Ubuntu: Ubuntu 14.04 - 16.10

* Mac OS X: Mac OS X v10.7 or above.

* Android: Android 4.1 or above.

* **iOS: Not supported!** (there's plan to support this in the future).

Download
--------

For Windows and Android, just grab the [latest release](https://github.com/MikuAuahDark/livesim2/releases/latest).

For Linux and macOS, see below.

Getting LOVE2D (advanced)
-------------------------

If your device comply with requirements above, then proceed.

This process is not required for Windows and Android version, where you can just grab [latest release](https://github.com/MikuAuahDark/livesim2/releases/latest) for such platform, but if you want to test the `master` branch, you need LOVE 0.10.0 or later. LOVE 11.2 is strongly recommended.

### Windows

1. Clone this repository with git or download it as zip. Make sure you extract the zip.

2. Download LOVE [here](https://love2d.org/). Zip file is recommended.

3. Extract it somewhere and open command prompt in location where you extracted LOVE.

4. Now, type `lovec <livesim2 folder>`. If it works correctly, you'll see Live Simulator: 2 main menu.

> `lovec` is available in LOVE 0.10.2 and later. It's not hard to create one for older version if you have VS command prompt. To create `lovec`, run `copy love.exe lovec.exe && editbin /SUBSYSTEM:CONSOLE lovec.exe` in VS command prompt.

### Ubuntu

1. Clone this repository with git or download it as zip. Make sure you extract the zip.

2. Add [this PPA](https://launchpad.net/~bartbes/+archive/love-stable) to your apt repository.

3. Type `sudo apt-get update` and `sudo apt-get install love`.

4. Type `love <DEPLS2 folder>`. If it works correctly, you'll see DEPLS2 main menu

### macOS

*TODO: Add macOS instructions*

R/W directory
-------------

Windows-specific: You can add beatmaps in the Live Simulator: 2 installation directory. Just create new folder named `beatmap` and place your beatmaps there. No need to travel to `%APPDATA%`.

It's necessary so that you can add beatmaps. If you're under Windows, Ubuntu, or Mac OS X, look at the terminal output (in Windows, use `lovec` instead of `love`). It will write `R/W Directory: <livesim2 R/W directory>`. Example in Windows: `R/W Directory: C:/Users/User/AppData/Roaming/LOVE/DEPLS`.

If you're under Android, most of the time it's in `/sdcard/Android/data/com.npdep.livesim2/files/save/DEPLS` (assume you grab APK from release). If you didn't see that folder, open a new issue specifying your device. It is because if you run it for the first time, it will create it's own R/W directory, and **guaranteed** to be created.

Adding beatmaps
---------------

Live Simulator: 2 supports these beatmap formats:

* DEPLS beatmap folder. It combines CBF format and raw SIF format. Additionaly with storyboard support.

* LS2 beatmap file. This is new DEPLS2 binary beatmap file format which allows single LS2 file to contain storyboard, custom unit data, and such. Currently there's no encoder, but the file structure is available.

* Raw SIF beatmap, without score information. Stripped from SIF response data. This is beatmap format internally used by DEPLS, without any modification. The extension is `.json` (captured ones is also supported, with score information)

* Custom Beatmap Festival project folder.

* Specialized MIDI file. The extension is `.mid`. Must use odd-numbr of lanes (max 9) when mapping.

* LLPractice beatmap. The extension is `.llp` (make sure to rename it to prevent confusion)

* SIFTrain beatmap. The extension is `.rs`.

Live Simulator: 2 supports these audio formats natively:

* Raw PCM in WAV container

* Vorbis in OGG container

* MPEG Audio Layer 3/MP3

Other formats were supported by using libav extensions (more on this later).

Live Simulator: 2 also uses that order to load audio files. So if you have `beatmap.ogg` and `beatmap.wav`, `beatmap.wav` will be loaded because it has higher priority.

Add the beatmap file/folder in `<livesim2 R/W directory>/beatmap` and the optionally the audio in `<livesim2 R/W directory>/audio`. The audio name must same with the beatmap name, or specified in the beatmap.
