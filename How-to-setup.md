#How To Setup

This page will guide you step-by-step how to run DEPLS for the first time. The key of getting DEPLS run is not hard, but not easy either.

##System Requirements

Before you proceed, make sure your device comply these requirements

* At least 1.3GHz dual core. More complex storyboard system requires more power and RAM

* At least 256MB of free RAM.

* OpenGL 2.1 (or OpenGLES 2 for Android) capable graphics card

* Windows: Windows Vista or above

* Ubuntu: Ubuntu 14.04 - 16.10

* Mac OS X: Mac OS X v10.7 or above.

* Android: Android v2.3 or above.

* **iOS: Not supported!**

##Getting LOVE2D and run DEPLS

If your device comply with requirements above, then proceed. DEPLS depends on LOVE2D v0.10.0 or above. Below are steps to get LOVE2D installed.

###Windows

1. Clone this repository with git or download it as zip. Make sure you extract the zip.

2. Download LOVE2D [here](https://love2d.org/). Zip file is recommended.

3. Extract it somewhere and open command prompt in location where you extracted LOVE2D.

4. Now, type `lovec <path/to/depls/folder>`. If it works correctly, you'll see black window telling you to specify beatmap in command-line.

###Ubuntu

1. Clone this repository with git or download it as zip. Make sure you extract the zip.

2. Add [this PPA](https://launchpad.net/~bartbes/+archive/love-stable) to your apt repository.

3. Type `sudo apt-get update` and `sudo apt-get install love`.

4. Type `love <path/to/depls/folder>`. If it works correctly, you'll see black window telling you to specify beatmap in command-line.

###Mac OS X

*TODO: Add Mac OS X instructions*

###Android

1. Clone this repository or download zip. Push all files to somewhere in your phone in `DEPLS-master` folder if you download it as ZIP, or simply push all files to your phone except .git folder.

2. Download the APK from [LOVE2D](https://love2d.org/) website, or from Play Store.

3. Find DEPLS main.lua in your phone, and open it with LOVE2D

4. If it works, you'll see blank window telling you to specify beatmap **in command-line**. Well, you can't pass the beatmap name in command-line because there is no such thing, so special steps is required for Android.

##Determining DEPLS R/W directory

It's necessary so that you can add beatmaps. If you're under Windows, Ubuntu, or Mac OS X, look at the terminal output. It will write `R/W Directory: <DEPLS R/W directory>`. Example in Windows: `R/W Directory: C:/Users/user/AppData/Roaming/LOVE/DEPLS`.

If you're under Android, most of the time it's in `/sdcard/Android/data/org.love2d.android/files/save/DEPLS`. If you didn't see that folder, don't create it. Instead, create a new issue. It is because if you run it for the first time, DEPLS will create it's own R/W directory, and guaranteed to be created.

##Adding beatmaps

DEPLS supports these beatmap formats:

* DEPLS beatmap folder. It combines CBF format and raw SIF format.

* raw SIF beatmap, without score information. Stripped from SIF response data. This is beatmap format internally used by DEPLS, without any modification. The extension is `.json`

* yuyu live simulator beatmap, the one with `.txt` extension. SifSimu to SIF beatmap conversion will be done.

* Custom Beatmap Festival project folder. CBF to SIF beatmap conversion will be done, and actually converts it to DEPLS beatmap folder.

Supports for another beatmap is planned, like LLP and SIFTrain.

DEPLS supports these audio formats

* Raw PCM in WAV container.

* Vorbis in OGG container.

DEPLS also uses that order to load audio files. So if you have `beatmap.ogg` and `beatmap.wav`, `beatmap.wav` will be loaded because it has higher priority.

Please note that MP3 is not suppoted, because it's impossible to determine the sample padding which is the reason why MP3 audio gives little delay. But I might consider adding MP3 support later.

Add the beatmap file/folder in `<DEPLS R/W directory>/beatmap` and the optionally the audio in `<DEPLS R/W directory>/audio`. The audio name must same with the beatmap name, or explictly specify the used audio in the command-line (discussed later).

##Starting beatmap

Note: Beatmap name and audio file is relative to `<DEPLS R/W dir>/beatmap/` and `<DEPLS R/W dir>/audio/` folder respectively. Specifying audio file argument is optional, and DEPLS will try to load audio in beatmap folder (if it's DEPLS/CBF beatmap folder) or in audio folder with the audio filename same as the beatmap name (and will try to load WAV or OGG audio).

###Android

In Android, write file named `command_line.txt` in DEPLS R/W directory with this contents

    beatmap name without extension
    used audio with extension (optional)

Then start DEPLS like the way described above.

###Desktop (Windows, Ubuntu, Mac OS X)

Start LOVE2D with this command-line arguments

    love <beatmap name without extension> [audio filename with extension (optional)]

Note: in windows, use `lovec` instead of `love` to keep the terminal waits for love to exits.

##Example Beatmap

[Click Here for list of example beatmap](https://drive.google.com/drive/folders/0B_b5QBR6jboZRU40Nk9MQWkzNVk?usp=sharing). If it's zipped, extract the contents in the `<DEPLS R/W dir>/beatmap/` folder.
