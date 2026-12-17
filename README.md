# ZeroSave DAW

A portable, single-window DAW for Windows that never saves a project.

ZeroSave DAW is one `.exe`. There is no installer, no project file and no settings left behind. You open it, record, edit and mix, and the only thing that survives when you close it is the audio you render with **Edison**. Everything else (tracks, edits, automation, plugin settings) is gone the moment the window closes. It is built for quick sessions where you want to get an idea down and walk away with a WAV, not a folder of project files.

## Highlights

- **Zero persistence.** No project files, no registry entries, no config files. Close the window and the session is gone.
- **Portable.** A single `ZeroSaveDAW.exe`, runs from any folder or USB stick.
- **One window.** A Pro Tools style playlist: tracks, groups, inserts, sends and buses all live in the playlist. There is no separate mixer window.
- **Crash-proof VST3 hosting.** Every VST3 plugin runs in its own process. If a plugin crashes, only that plugin dies: its slot is bypassed and the DAW keeps playing.
- **UAD support.** UAD VST3 plugins load like any other VST3. Waves (WaveShell) is skipped on purpose, see below.
- **Shared audio.** Uses Windows Audio (WASAPI shared mode), so you can still hear your browser, player and other apps while the DAW is running.
- **Built-in stock plugins** with visual editors, inspired by the tools engineers already know.

## Playlist and editing

- Tracks and Group tracks in one playlist, with a bar/beat grid that follows the session tempo.
- Drag and drop audio files (WAV, AIFF, FLAC, MP3, OGG) or use **Import**.
- **Stacked sub-rows:** clips that overlap on the same track (for example two takes recorded over the same bars) are shown under each other instead of on top of each other. The track grows taller automatically and both clips still play.
- **Move (V):** drag clips. Dragging one selected clip moves every selected clip together.
- **Cut (C):** split a clip at the click point.
- **Select (S):** drag a box to select many clips at once across several tracks. Ctrl adds to the selection.
- **Ctrl+C / Ctrl+V** copy and paste clips. Paste lands at the **mouse cursor**, not the playhead, on the track under the cursor (grid snap applies, Alt to disable).
- **Ctrl+B** duplicates the selected clips right after the selection, back to back. Press it again to keep chaining copies.
- **Delete / Backspace** removes the selected clips (or the selected tracks if no clip is selected). **Ctrl+A** selects all clips.
- Hold **Alt** to disable grid snap (snap is 1/16 note).
- **Loop:** right-drag on the ruler to set a loop region, right-click the ruler to clear it.
- **Trim** (per track): removes silence at the start and end of clips and removes DC offset, so the audio starts right on the clip start.
- Waveforms, clip selection and multi-track selection with Ctrl / Shift on track headers.

## Transport, tempo and recording

- **Play / Pause** (Space).
- **Stop:** one click returns the playhead to where you last placed it. Double-click jumps to the loop start, or to the start of the song if there is no loop. **Home** goes to the very start.
- **BPM box** in FL Studio style: drag for 1 BPM steps, Ctrl / Shift / right-drag for 0.01 steps, mouse wheel, or double-click to type. **Tap** for tap tempo.
- **Metronome** with its own volume. It plays on the speakers only and is never recorded by Edison.
- **One-click recording:** press the red record/monitor button (●) on a track, then **Rec**. Input monitoring is per track.
- No master fader on purpose: the master output is exactly what your master inserts produce, so Edison and the loudness meter always see the same signal. Use the **Listen** knob to change how loud you monitor; it never affects the render.
- Stereo peak meter on the master and a level meter on every track.

## Mixing and routing

Every track has an **FX** window with:

1. **10 insert slots.** Each slot has its own Wet/Dry control, and every plugin gets In gain and Out gain. Scroll the mouse wheel over a slot to move its plugin up or down the chain.
2. **Sends** (post-fader) to Group tracks. Starts with one, add more with **+ Send**.
3. **Buses.** Route the whole track output into one or more Group tracks for shared processing. Empty means the track goes straight to Master. Add more with **+ Bus**.

The **Master FX** window also has a **loudness meter** (EBU R128 / ITU-R BS.1770) under the insert slots, measured on the master output: long-term (integrated, gated) LUFS, short-term (3 s) LUFS, momentary LUFS, and loudness range (LRA) in LU, with a -14 LUFS reference mark and a **Reset** button. It keeps measuring even when the window is closed.

Groups can send and bus to groups further down the list, so feedback loops are impossible. The Master has its own 10 insert slots (**Master FX**).

Each track header has Mute, Solo, input monitor / record arm, FX, Track/Group switch, Trim, Delete and a volume fader.

## Automation

- Draw volume automation directly on any track with **Points (P)** or **Draw (D)**.
- Automate **any control**: stock plugin knobs, insert Wet/Dry, In gain, Out gain, and parameters inside VST3 plugins (including UAD).
  1. Press **Learn**.
  2. Move the control you want to automate.
  3. Press **+ Automation**. A dedicated automation track appears under the track. Edit it with Points or Draw.

Automation plays back while the transport is running. When stopped, you can move the control freely.

## Undo and redo

Undo (Ctrl+Z) and Redo (Ctrl+Y) cover clip edits, cuts, moves, deletes, tracks, routing, automation, every stock plugin control, and parameter changes made inside VST3 plugin windows. One knob gesture, from press to release, is one undo step.

## Stock plugins

| Plugin | What it does |
|---|---|
| **Pro EQ** | Graphical parametric EQ in the style of FabFilter Pro-Q. Up to 12 bands: Bell, Low/High shelf, Low/High cut (12/24/48 dB/oct), Notch, Band pass. Per-band Stereo / Mid / Side, dynamic EQ (bands move with the signal), band solo, bypass, pre/post spectrum analyzer. Double-click to add a band, drag to move it, wheel for Q. |
| **Compressor** | Clean compressor with a Pro-C style scrolling level display, a separate gain reduction strip, draggable threshold and a transfer curve. Threshold, Ratio (4:1 by default), Attack, Release, Knee, Makeup. |
| **Limiter** | Lookahead brickwall limiter with a Pro-L style display: input, output, gain reduction history and In/Out/GR meters with peak hold. Gain, Output level (ceiling), Lookahead, Release. |
| **Gate / Expander** | Gate and expander in one, with a Pro-G style display. Low ratios expand, high ratios gate. Threshold, Ratio, Range, Attack, Release. |
| **De-esser** | Soft split-band de-esser inspired by Waves DeEsser. Everything above the chosen frequency is a dynamic band that gets turned down only when sibilance hits. Modes: Split band, Wide, Listen. Sidechain filter display, level and attenuation meters. |
| **Denoiser** | Real-time spectral noise reduction in the style of Bertom Denoiser Pro. No AI or neural networks: it learns the noise floor automatically and removes it per frequency. 6 bands with Bias (how hard to reduce) and Range (maximum reduction) faders, Low/High freq, low cut, high cut, AUTO (keep learning) / SLOW (adapt slowly), stereo link, and live per-band reduction display. Adds about 21 ms of latency. |
| **Saturator** | Analog-style saturation with Tape, Tube and Fuzz models, Drive, Tone, Mix and Output. |
| **Reverb** | Algorithmic reverb with Size, Damping, Width, Pre-delay and Mix. |
| **Delay** | Stereo delay with feedback, tone filter, ping-pong and **Sync to BPM** (1/1 to 1/16, dotted and triplet values). |
| **Chorus / Flanger** | Modulated delay for chorus through flanger sounds: Rate, Depth, Delay, Feedback, Mix. |
| **Stereo Widener** | Mid/side width control. |
| **Edison** | The only way to export. Put it on an insert (usually the last Master slot), press Record and Play. When you stop, it trims the silence at the start and end and asks where to save the 24-bit WAV. |

## How rendering works

There is no "Export" or "Bounce" dialog. Rendering is done by **Edison**, a recorder plugin:

1. Open **Master FX** and put **Edison** in the last slot.
2. Press **Record**, then **Play** the part of the song you want.
3. Press **Stop** in Edison.
4. Edison trims the silence at the start and end (below -60 dBFS), then asks where to save the WAV. Cancel to discard the take.

While recording, the take goes to a temporary file that is deleted as soon as you stop.

The WAV is the only file ZeroSave DAW ever writes for you.

## VST3 plugins

- Plugins are scanned from the standard VST3 folder (`C:\Program Files\Common Files\VST3`) every time the DAW starts. The scan runs in a separate process, so a plugin that crashes during scanning is skipped instead of taking the DAW down. Use **Rescan plugins** to scan again.
- Click an insert slot to open the plugin browser. Type to search by name, vendor or category (for example `waves comp`). Stock plugins are listed first.
- **Edit** opens the plugin's own window, detached from the main window.
- Each plugin runs in its own `ZeroSave DAW` process, so you will see several of them in Task Manager. That is expected.
- If a plugin crashes, its slot shows `[crashed - bypassed]` and the audio keeps going without it.

Notes:

- **Waves is not supported.** Any `WaveShell` file is skipped during the scan, so Waves plugins never appear in the browser. WaveShell behaves badly in many third-party hosts, and skipping it keeps scanning fast and stable.
- UAD-2 plugins need a connected Apollo or UAD DSP device. UADx (native) plugins work without hardware.
- VST2 and CLAP are not supported. Only VST3.

## Keyboard shortcuts

| Key | Action |
|---|---|
| Space | Play / Pause |
| Home | Go to start |
| V / C / P / D / S | Move / Cut / Points / Draw / Select tool |
| Alt (while dragging) | Disable grid snap |
| Ctrl + mouse wheel | Zoom the playlist in / out around the mouse |
| Mouse wheel over an insert slot | Move that plugin up / down the chain (FL Studio style) |
| Delete, Backspace | Delete selected clips (or tracks) |
| Ctrl+A | Select all clips |
| Ctrl+C | Copy selected clips |
| Ctrl+V | Paste at the mouse cursor (on the track under the cursor) |
| Ctrl+B | Duplicate the selection right after itself, back to back (FL Studio style) |
| Ctrl+Z | Undo |
| Ctrl+Y or Ctrl+Shift+Z | Redo |

## Requirements

- Windows 10 or 11, 64-bit.
- Any audio device that works with Windows Audio. Use **Audio...** to pick the input, output, sample rate and buffer size.

## Known limitations

- Imported audio is held in memory, so very long sessions use a lot of RAM.
- Changing the sample rate after importing audio makes existing clips play at the wrong speed. Set the sample rate first.
- Inserts on the Master can't be automated yet. Put the plugin on a Group track and bus your tracks into it.
- Undo restores VST3 parameter values, but not a full preset change inside a plugin.
- The VST3 plugin list is not saved (by design), so plugins are rescanned at every start.

## Building from source

The project is C++17 and uses [JUCE](https://juce.com) 7.0.12.

- **Windows (Visual Studio or MinGW):** configure with CMake and build the `ZeroSaveHost` target.
- **Cross-compiling from Linux:** use the included `toolchain.cmake` with `x86_64-w64-mingw32-g++-posix`. Linking is static, so the resulting `.exe` depends only on system DLLs.

```
cmake -S . -B build -G Ninja -DCMAKE_TOOLCHAIN_FILE=toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

JUCE must be placed in a `JUCE` folder next to `CMakeLists.txt`.

## License

This project uses JUCE under the GPLv3, so ZeroSave DAW is distributed under the GNU General Public License v3.

Waves, UAD, FabFilter, Pro-Q, Pro-C, Pro-L, Pro-G, Soundtoys, Decapitator, FL Studio, Edison and Pro Tools are trademarks of their respective owners. ZeroSave DAW is not affiliated with or endorsed by any of them; the names are used only to describe the style of the built-in tools.
