# LIVEMIX

**LIVEMIX is a live video switcher for Windows and Mac: mix your cameras, videos, slides and titles, then stream, record and show them on any screen.** For events, churches, sports, schools and online shows.

## [Download the newest version](https://github.com/jushualugo2/LIVEMIX-releases/releases/latest)

On that page, under **Assets**, choose the file for your computer:

| Your computer | File that ends in |
| --- | --- |
| Windows | **.exe** |
| Mac with Apple silicon (M1 or newer) | **mac-arm64.dmg** |
| Mac with Intel | **mac-x64.dmg** |

- **Windows** may show a SmartScreen warning, because the installer is not code-signed: More info → Run anyway.
- **On a Mac**, macOS may ask you to confirm the first time, because the app is not notarized by Apple: System Settings → Privacy & Security → Open Anyway.
- **Updates:** on Windows, LIVEMIX downloads them by itself and installs them when you choose to restart. On a Mac, download the new file from the same page.

**On a Mac, for now:** The newest version is out for Windows, and the Mac version follows. Until then, download [LIVEMIX 1.10.1](https://github.com/jushualugo2/LIVEMIX-releases/releases/tag/v1.10.1).

## What LIVEMIX does

**Bring in anything**
- Cameras, capture cards, screens and windows, videos, pictures, microphones
- A captured window on Windows with only its own sound, or only the sound of an open app: a game without your music or calls
- NDI cameras and sources, also a phone as a camera over Wi-Fi, OMT, SRT, RTMP, RTSP and HLS streams
- PowerPoint and PDF slides, photo folders, video playlists, countdowns and clocks
- Videos and playlists in slow or fast motion, from 25 to 200 %
- Web pages and YouTube in up to 60 pictures a second: find the video in a small browser inside LIVEMIX, viewers see only the page
- Remote guests: they join from a browser on a phone or computer, on the same network or over a VPN

**Switch like a pro**
- Preview and Program, with Cut, Fade, Wipe, Slide, Zoom, Merge and a T-bar you can move by hand
- 72 ready-made stingers with your own colours, words, logo and background, a designer to change them or make your own, or your own video as a stinger
- Picture in picture, split screens and grids, and up to eight things on top of the show at once, with the numbers 1–8 under every input
- Instant replay in slow motion from up to four cameras, with saved clips and a highlights reel
- Shows from 720p to 4K, upright or in a size of your own, for example for an LED wall

**Titles and graphics**
- 105 ready-made titles: lower thirds, tickers, song words, scoreboards, line-ups, countdowns, e-sports and more
- Title Designer with layers, gradients and In / Out animations
- Open Photoshop files (PSD) with texts that stay editable, and layouts from Photoshop or SVG files
- GIFs, animated PNG and WebP, and rows of numbered pictures, with their see-through parts
- Fill titles from a CSV file, Google Sheets or Excel
- Scoreboard reader: LIVEMIX reads the score and the clock from a camera picture, on Windows also names and words, and writes them into your title
- Game Data for Mobile Legends: draft, names, score, gold and kills read from the picture of the match, for ready-made overlays in four looks or your own from Photoshop

**Picture and sound**
- Adjust each input like in a photo editor: double-click it for a big picture with colour, looks, size, crop, shadow and blur beside it, as sliders or typed numbers
- Green screen and blue screen
- Audio mixer in percent, with levels, equalizer, noise reduction, noise gate, compressor and delay, and a mute button on every input
- Stereo, mono, or only the left or right side of an input, and stereo or mono for each sound output
- Music and sound effects that get quieter by themselves while somebody talks
- Separate sound mixes for the stage, another room or a translation

**Send it everywhere**
- Stream to up to five places at once: YouTube, Facebook, Twitch or your own server
- Record in MP4, and each input in a file of its own for editing later
- Displays, LED walls, TVs and projectors, with a multiview for the operator
- Several displays as one wide picture, and slices: any piece of the picture anywhere on a display, turned, with pulled corners or cut to a shape, for LED walls in parts
- NDI, OMT and SRT: the show, or any single input with its own sound, to another PC, over NDI and OMT also with a transparent background
- A web page for phones, tablets and TVs on your network, live with almost no delay
- LIVEMIX Virtual Camera: other programs use your show as a camera (Windows 11; on Windows 10 with OBS Studio installed)

**Run the show your way**
- Control it from a phone or tablet, with an on-air light for your camera operators
- Cameras with a light of their own (tally) get it by themselves over NDI and OMT, and SRT camera apps that ask vMix for it: red on air, green when next
- Keyboard, MIDI and Stream Deck (through Bitfocus Companion), macros, and a rundown with times
- PTZ cameras over NDI or VISCA, with presets
- Warnings when something goes wrong: no sound, a lost stream, a full disk, and how busy the processor and the graphics card are (Windows)
- Your show is saved by itself, and everything is there again when you open LIVEMIX. After a crash it opens again by itself
- Inputs in groups with names and colours, and guide lines on Preview that only you see
- Four colour themes, or your own colour for each part of the window

## What you need

- Windows (64-bit), or a Mac with Apple silicon or Intel. A computer with its own graphics card is best for many cameras or several streams.
- An activation key. The first time you open LIVEMIX it shows a computer ID: send it to the person who gave you LIVEMIX, and you get a key back.
- For NDI: NDI Tools from ndi.video, free.
- For names and words in the scoreboard reader (Windows): Microsoft's Visual C++ Runtime, free. Many PCs have it already, and LIVEMIX offers the download when it is missing.
- For PowerPoint files: PowerPoint or LibreOffice on the same computer. PDF files work without them.

## Good to know on a Mac

- Streaming and recording need FFmpeg. With Homebrew, open Terminal and run: **brew install ffmpeg**.
- LIVEMIX 1.10.1 was tested on a Mac with Apple silicon and macOS 26, with test pictures, not with real cameras. The Intel version could only be tested in part: try it before a show.
- OMT comes with LIVEMIX. Its makers promise it for macOS 15 or newer on Apple silicon. On an older Mac or one with Intel, try it before a show.
- macOS 15 and newer asks once whether LIVEMIX may find devices on your local network: allow it, or NDI and OMT cameras are not found.
- Only in the Windows version: the virtual camera, names and words in the scoreboard reader, and the sound of one program alone.
- SRT outputs need an FFmpeg that was built with SRT. The one from Homebrew may not be.

What changed in each version: [all releases](https://github.com/jushualugo2/LIVEMIX-releases/releases)
