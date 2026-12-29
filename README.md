# ReedTracker

A music tracker for Windows in the style of Impulse Tracker and Schism Tracker: the same keys,
colours and IT effects, without the old limits. Sample-based instruments, a separate voice and
mixer bus for each track, built-in EQ, compressor, bitcrusher, delay and reverb, and .IT import.

### [Download for Windows](https://github.com/mitchvreed/ReedTracker-Download/releases/latest)

Free, for Windows 10 and 11. Get the zip file under *Assets*, unzip it and run `ReedTracker.exe`.

![Auto-Chop on the instrument screen: a drum loop cut into 8 chops, one key each](images/auto-chop.png)

*Auto-Chop splits a loop into 4 or 8 pieces across the keyboard, or place the chops yourself.*

## Download

Get the latest version from the **[Releases page](../../releases/latest)**: download
`ReedTracker-<version>-win64.zip`, unzip it anywhere and run `ReedTracker.exe`.
Nothing needs installing.

**Needs:** Windows 10 or 11, 64-bit.

## Screenshots

**Pattern editor (F2)**, with a 1990s .IT module loaded

![The pattern editor](images/pattern-editor.png)

**Sample list (F3)**

![The sample list and waveform](images/samples.png)

## First run

- Windows may say *"Windows protected your PC"* because the program isn't code-signed.
  Click **More info**, then **Run anyway**.
- Pick your sound card on the Preferences screen (**Shift-F5**). ReedTracker uses Windows
  audio (WASAPI or DirectSound).
- Press **F1** on any screen for that screen's keys.

## Files

- Settings are kept in `%APPDATA%\ReedTracker`.
- Songs save as `.rtk`. Impulse Tracker `.it` songs, samples (WAV, AIFF, FLAC, MP3 and more) and
  instruments (`.iti`, `.xi`) can be loaded.

## Feedback

Found a bug or have an idea? Open an issue on this repository.
