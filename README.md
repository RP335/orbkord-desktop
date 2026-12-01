# OrbKord for desktop

OrbKord for macOS, Windows and Linux. Free, no account, everything included.

**[Download the latest version](https://github.com/RP335/orbkord-desktop/releases/latest)**

![OrbKord listening to a piano recording: the chord reads B flat over D and the notes are lit on the keyboard](img/listen.png)

## What you get

Everything in OrbKord Pro: chord detection and names, Harmonise, the sequencer, Study mode with its lessons, microtonal tunings, notation, the fretboard, video capture and export.

Two things that only the desktop app does:

- **Listen.** Play piano music in Spotify, YouTube, a DAW or any other app. OrbKord transcribes it as it plays: notes, how hard each one was played, and the sustain pedal, with the chords named live. Press Record MIDI to keep a take and save it as a MIDI file.
- **Audio to MIDI on your computer.** Turn a piano recording into MIDI without credits or uploads.

Solo piano works best. Piano in a full mix (drums, bass, vocals) is coming in an update. [OrbKord Web](https://app.orbkord.net) can do it now.

## Install

**macOS** (Apple Silicon, macOS 13 or later; Listen needs macOS 14.2 or later)
1. Download the `.dmg`, open it and drag OrbKord to Applications.
2. Open OrbKord. macOS says it cannot check the app for malicious software, because this version is not notarized by Apple yet.
3. Open System Settings > Privacy & Security, scroll down and click Open Anyway next to OrbKord. You only do this once per version.
4. The first time you use Listen, macOS asks to let OrbKord record system audio. Click Allow.

**Windows** (Windows 10 or 11, 64-bit)
1. Download the `-setup.exe` and run it.
2. If Windows shows "Windows protected your PC", click More info, then Run anyway. The installer is not signed yet.

**Linux** (64-bit)
- The `.deb` installs with `sudo apt install ./OrbKord-*.deb`.
- The `.AppImage` runs as is (`chmod +x` first). On Ubuntu 24.04 and later, if it does not open, use the `.deb` or start it with `--no-sandbox`.

Each release lists SHA-256 checksums next to the files.

## Listen, good to know

- Pick "All computer audio" or one app: macOS 14.2 or later, or Windows 11 / Windows 10 build 20348 or later. On Linux it listens to all computer audio.
- Notes show up about half a second after you hear them.
- Listening keeps the computer busy. On a Mac with Apple Silicon it is light. On other computers, plug in a laptop for long sessions.
- You can also pick a microphone or audio interface and play a real piano into it.
- On Windows and Linux, Listen is newer and less tested than on a Mac. If it does not pick up your audio, open an issue here.

## Updates

OrbKord checks this page for new versions and tells you when one is out. Download it here and install it over the old one.

## Credits

The piano transcription model is by Qiuqiang Kong, Bochen Li, Xuchen Song, Yuan Wan and Yuxuan Wang: "High-resolution Piano Transcription with Pedals by Regressing Onset and Offset Times" (2020). Weights from [Zenodo 4034264](https://zenodo.org/records/4034264), CC BY 4.0, converted to ONNX. Inference code [piano_transcription_inference](https://github.com/qiuqiangkong/piano_transcription_inference), MIT. Built with Electron and ONNX Runtime.

This repository holds the releases. Questions and bugs: open an issue here.
