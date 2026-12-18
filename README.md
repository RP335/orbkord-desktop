# OrbKord for desktop

OrbKord for macOS, Windows and Linux. Piano transcription, chords and harmony, all on your computer.

**[Buy OrbKord ($9.99 once, on Gumroad)](https://bleuorb.gumroad.com/l/nelasq)** · [Latest version](https://github.com/RP335/orbkord-desktop/releases/latest)

![OrbKord listening to a piano recording: the chord reads B flat over D and the notes are lit on the keyboard](img/listen.png)

## What you get

Everything in OrbKord Pro: chord detection and names, Harmonise, the sequencer, Study mode with its lessons, microtonal tunings, notation, the fretboard, video capture and export.

Plus what only the desktop app does:

- **Listen.** Play piano music in Spotify, YouTube, a DAW or any other app. OrbKord transcribes it as it plays: the notes, how hard each one was played, and the sustain pedal, with the chords named live. Press Record MIDI to keep a take.
- **Video to MIDI.** Paste a YouTube or Instagram link, or open a video. OrbKord transcribes the piano and plays the video next to the notes, in step with them. You can loop a passage, slow it down, cut a clip and export the MIDI.
- **Audio to MIDI on your computer,** solo piano or piano in a full mix, with no credits and no upload.

## Install

1. Buy a license key on [Gumroad](https://bleuorb.gumroad.com/l/nelasq) ($9.99, one time). It is in your receipt email and your Gumroad library. One key works on up to 3 computers.
2. Download the installer for your computer from the [latest release](https://github.com/RP335/orbkord-desktop/releases/latest).
3. Open OrbKord and enter the key. It activates this computer and works offline after that.

**macOS** (Apple Silicon or Intel, macOS 13.4 or later; Listen needs 14.2 or later)
- Pick `-mac-arm64` for Apple Silicon or `-mac-x64` for Intel. Open the `.dmg` and drag OrbKord to Applications.
- The first time, macOS says it can't check the app, because it isn't notarized yet. Open System Settings > Privacy & Security and click **Open Anyway**.

**Windows** (10 or 11, 64-bit)
- Run the `-setup.exe`. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**. The installer isn't signed yet.

**Linux** (64-bit)
- The `.AppImage` runs as is: `chmod +x` it first.
- Or install the `.deb` with `sudo apt install ./OrbKord-*.deb`.

Each release lists SHA-256 checksums.

## Updates

- **1.1 and later** update themselves: OrbKord downloads an update in the background and installs it when you quit. Your key, settings, models and projects stay. Updates are free for the life of your license.
- **1.0:** download the new version here and install it over the old one. Your activation carries over.

## Help

- **Lost your key:** it is in your Gumroad library, or use OrbKord > License… > Find My License Key.
- **Moving to a new computer:** OrbKord > License… > Deactivate This Computer, then activate on the new one.
- **Bugs and questions:** open an issue here.

## Credits

- **Piano transcription:**
  - Kong et al. 2020 (weights CC BY 4.0);
  - Transkun V2 by Yan, Cwitkowitz and Duan, NeurIPS 2021 (MIT).
- **Separation:** Demucs by Rouard, Massa and Défossez, ICASSP 2023 (MIT).
- **Video:** FFmpeg (GPL, run as a separate program), yt-dlp (Unlicense) and Deno (MIT).
- **Built with:** Electron and ONNX Runtime.

The full list ships with the app in THIRD_PARTY_NOTICES.md.
