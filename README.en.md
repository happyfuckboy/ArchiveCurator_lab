# Archive Curator

**A Windows app that removes duplicates from your pile of videos, sorts them, and lets you watch them right away.**

[Download](https://github.com/happyfuckboy/ArchiveCurator_lab/releases/latest) · [한국어](README.md)

![Watch](images/en/watch.jpg)

## Five tabs
| Tab | What it does |
|---|---|
| [Watch](#watch) | Play the videos you kept |
| [Skim](#skim) | Decide whether to keep or trash new videos |
| [Compare](#compare) | Clean up duplicates |
| [Intake](#intake) | Choose folders and move |
| [Library](#library) | Manage everything in one table |

**Two common ways to use it**
- **Just watch:** add a folder in Library → Manage → open the Watch tab → pick a video.
- **Clean up duplicates:** add a folder in Library → Manage → Scan the library in the Compare tab → Pick to keep, Drop to remove.

For new downloads: Skim → Intake → Library → Watch.

In the app, the **?** button at the top shows the steps for the current tab.

## Watch
![Watch](images/en/watch.jpg)

1. Use **Sort** on the left (tags, actor, genre, rating) to narrow things down.
2. Click a card to play it. You can also search with the box above the list.
3. Right-click the video to save a scene, then replay it from the scene strip below.

| Mouse (on the video) | Action |
|---|---|
| Left click | Jump to that position |
| Double click | Favorite |
| Middle button | Next video |
| Right click | Save scene |
| Hold the right edge | 2x speed |
| Wheel | Volume |
| Ctrl+wheel · horizontal wheel | Zoom in · out |
| Both buttons | Fullscreen |

Buttons: scope (list / library) · play mode (random / in order / repeat one) · previous · play · next · trash · undo · close · speed · subtitles (CC) · fullscreen

**Make Korean subtitles** (2.1): choose it from the subtitle (CC) button and the app listens to the speech and writes a Korean subtitle file. Japanese, English and Chinese speech only. It downloads about 2 GB once, then runs entirely on your PC. Needs an NVIDIA graphics card (4 GB+ video memory). Not tested on AMD.

**Turn on-screen text into tags** (2.1): click a tag line of the video that is playing and text burned into the picture shows up as suggestions.

Hold **Alt and drag up or down** on the video to move the subtitles.

## Skim

![Skim](images/en/review.jpg)

1. Press **＋** to load new video files or folders. For a folder you use often, **Set Folder** once and then **Refresh**.
2. **Drag the video right to keep it** (it goes to Intake), **drag left to send it to the temporary trash**.
3. Sent it the wrong way? Right-click or press the undo button.

| Mouse (on the video) | Action |
|---|---|
| Drag → | Keep |
| Drag ← | Temporary trash |
| Click | Jump to that position |
| Right click | Undo |
| Hold the right edge | 2x speed |
| Wheel | Volume |

## Compare
![Compare](images/en/compare.jpg)

1. Choose what to compare (library, files or a folder) and press **Scan**.
2. Matching videos are grouped, and the better one is marked **★ Best**.
3. **Pick** keeps a video, **Drop** sends it to the temporary trash.

| Button | Action |
|---|---|
| Keep Both | Keep the whole group and go to the next |
| Auto Clean | Clean up everything by the recommendation |
| Undo | Cancel your last choice |
| Play All | Play the group side by side (Space pauses, ← → 10 s) |
| Audio Check | Compare the sound too |

## Intake
![Intake](images/en/sort.jpg)

1. **Duplicate Check** filters out videos already in your library.
2. Select a video, type a folder name in **Where To** or pick a suggestion, then press **Enter**.
3. Move them all at once with the buttons at the bottom. Subtitle files with the same name move too.

## Library
![Library](images/en/library.jpg)

- Find videos with the status filter and search.
- **Check New Files** registers videos you added to your folders.
- **Problem Videos** lists broken or unreadable files.
- **Manage** holds library folders and data tools.

## Shortcuts (changeable in Settings)
| Key | Action |
|---|---|
| Space | Play / pause |
| N | Next video (Watch) |
| ← → | Skip (Watch) |
| F11 / Esc | Fullscreen / exit |
| M | Mute |
| C · X · Z | Speed +0.1 · −0.1 · 1x |
| &lt; · &gt; | Subtitle sync −0.5 s · +0.5 s |

## Are my files safe?
- Removed videos are not deleted right away. They go to a temporary trash folder (`임시휴지통`) on the same drive, and you can undo.
- The database and settings are stored only on your PC, in `%APPDATA%\ArchiveCurator`.

## Install
1. Download the zip from [Releases](https://github.com/happyfuckboy/ArchiveCurator_lab/releases/latest) and unzip it anywhere. Keep the folder together.
2. Run `ArchiveCurator.exe`.
3. If **"Windows protected your PC"** appears, click **More info → Run anyway**. This is an unsigned personal app, so it asks once.
4. **The app starts in Korean.** Close the first window, click the gear → **일반** → **언어** → **English** → **확인**. The app restarts in English.
5. Add your video folder in **Library → Manage**.

Windows 10/11 64-bit · no installer · to remove it, delete the program folder and `%APPDATA%\ArchiveCurator`

## Bugs · Support
- Bugs and ideas: [Issues](https://github.com/happyfuckboy/ArchiveCurator_lab/issues)
- Support: [Ko-fi](https://ko-fi.com/greatgut)

## Included
mpv (LGPL) · FFmpeg (LGPL) · Galmuri11 · NanumGothic (OFL). Full license texts are in each folder and in Settings → About.
