<p align="center">
  <img src="images/banner.png" alt="Clipo, a clip cutter for gameplay recordings, for Windows">
</p>

<p align="center">
  <a href="https://github.com/PxalFPS/clipo/releases/latest"><img src="https://img.shields.io/badge/Download_for_Windows-F4F4F6?style=for-the-badge" height="42" alt="Download Clipo for Windows"></a>
</p>

<p align="center">Windows 10 and 11, 64-bit · about 203 MB · no administrator rights needed</p>

![Clipo with three clips marked on the timeline of a GTA V recording](images/clipo.jpg)

Clipo cuts the good parts out of long recordings. Drop one in, press <kbd>A</kbd> where a clip starts and <kbd>D</kbd> where it ends, then export. A plain cut copies the video instead of rendering it again, so it takes moments and looks the same as the recording.

## What it does

- **Many clips at once.** Each clip gets its own colour on the timeline. Export them separately, merged into one video, or both.
- **Smooth motion blur.** Clipo makes extra in-between frames on your graphics card and blends them, so fast movement streaks instead of ghosting.
- **Frame rate without stutter.** Export at up to 240 fps. When the numbers don't divide evenly, Clipo makes new frames rather than dropping some at random.
- **File size limit.** Pick a size from 10 MB to 999 MB, or type your own. Clips over the limit are compressed to fit, and smaller ones are left alone.
- **Joined recordings.** Drop another video onto an open one to add it to the end of the timeline.
- **Your files stay safe.** New clips never replace an earlier export. The original is kept unless you turn on *Delete original*, which moves it to the Recycle Bin.
- **Automatic updates.** Clipo downloads new versions from GitHub by itself. Press **Update** when it appears, or the update installs when you close Clipo. You can turn this off in Settings.

<p align="center">
  <img src="images/export.jpg" width="560" alt="Clipo's export screen, with motion blur, frame rate, max file size, audio and saving options">
</p>

## Install

1. Open the [latest release](https://github.com/PxalFPS/clipo/releases/latest) and download **Clipo-Setup**.
2. Open it. Clipo isn't code signed, so Windows may say **Windows protected your PC**. Select **More info**, then **Run anyway**.
3. Clipo installs and opens by itself.

From 1.8.0, Clipo keeps itself up to date. If you have an older version, install the newest one once. Your settings are kept. To remove Clipo, use **Settings → Apps** in Windows.

<details>
<summary>Check your download</summary>

Run this in PowerShell from the folder with the file:

```powershell
Get-FileHash .\Clipo-Setup-1.8.0.exe
```

It should show:

```
0e865b07da1e0bc92b3ce12aefe1b63f430824f7879c058236f6f5b39f6987c2
```

</details>

## When a clip is rendered again

| Export setting | What happens to the video |
| --- | --- |
| Plain cut | Copied as it is |
| Motion blur on | Rendered again |
| Frame rate different from the recording | Rendered again |
| Clip is over the max file size | Rendered again to fit |

Frame rate is set to 60 fps by default. If you record at 120 fps and want a plain copy, turn it off on the export screen.

## Shortcuts

| Key | Action |
| --- | --- |
| <kbd>A</kbd> / <kbd>D</kbd> | Mark the start / end of a clip |
| <kbd>Shift</kbd> <kbd>+</kbd> | Add another clip |
| <kbd>B</kbd> | Split the clip at the playhead |
| <kbd>Space</kbd> | Play or pause |
| <kbd>,</kbd> / <kbd>.</kbd> | Back / forward one frame |
| <kbd>C</kbd> | Save the current frame as a picture |
| <kbd>E</kbd> | Export |
| <kbd>Ctrl</kbd> <kbd>Z</kbd> | Undo |

You can change them all in Settings.

Found a problem? [Open an issue](https://github.com/PxalFPS/clipo/issues) and say which version of Windows you use.

## Credits and licence

Clipo is a modified version of [LosslessCut](https://github.com/mifi/lossless-cut) by Mikael Finstad and its contributors, who built the cutting engine it runs on. It isn't affiliated with or supported by LosslessCut, so please don't report Clipo problems there.

- Clipo is licensed under [GPL-2.0](LICENSE), the same as LosslessCut. The source code of each version is available to anyone who asks: [open an issue](https://github.com/PxalFPS/clipo/issues).
- Motion blur runs [blur](https://github.com/f0e/blur) by f0e, a separate program licensed under GPL-3.0. It includes SVPflow by SVP-Team, which is free for personal, non-commercial use only.
- Video work is done by [FFmpeg](https://ffmpeg.org).
