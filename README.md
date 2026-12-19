# Ephemera

A portable, single-window DAW for Windows that never saves a project.

The name says it: a session in Ephemera is fleeting. Ephemera is one `.exe`. There is no installer, no project file and no settings left behind. You open it, record, edit and mix, and the only thing that survives when you close it is the audio you render with the **Recorder**. Tracks, edits, automation and plugin settings are gone the moment the window closes. It is built for quick sessions where you want to get an idea down and walk away with a WAV, not a folder of project files.

## Highlights

- **Zero persistence.** No project files, no registry entries, no config files. Close the window and the session is gone.
- **Portable.** A single `Ephemera.exe` that runs from any folder or USB stick and depends only on Windows system libraries.
- **One window.** A playlist where tracks, groups, automation, inserts, sends and buses are all reached from the playlist. There is no separate mixer window.
- **Crash-proof VST3 hosting.** Every VST3 plugin runs in its own process. If a plugin crashes, only that plugin dies: its slot is bypassed and the DAW keeps playing.
- **Shared audio.** Uses Windows Audio (WASAPI shared mode), so your browser, player and other apps keep playing while the DAW is open.
- **Automatic latency compensation.** Plugins that delay the sound are lined up across every track, send and bus, and recordings are moved back so they land on the beat you played to.
- **External sidechain** for the stock Compressor, Gate / Expander, the dynamic bands of the Parametric EQ and any VST3 with a sidechain input: click the Sidechain box and pick which track drives it. Latency compensated.
- **Analog look that stays light.** Brushed and bead-blasted metal panels, wrinkle and hammertone paint, glossy and soft-touch knobs, glass displays with segment digits and LED meters. Every texture and knob body is drawn once and reused, so the interface costs no more CPU than a flat one and runs on old computers.
- **Automate anything.** Any knob of any plugin, built-in or VST3, with Learn and a dedicated automation lane.
- **Full undo and redo**, including knob moves inside VST3 plugin windows.
- **17 built-in plugins** with visual editors: two EQs, a low / high cut filter, compressor, limiter, gate / expander, de-esser, denoiser, a live pitch tuner, saturator, reverb, delay, a reverb + delay unit, chorus / flanger, a one-knob stereo effects unit, stereo widener and the Recorder.

## Quick start

1. Run `Ephemera.exe`. It opens with **Track 1** and **Group 1**, using your default Windows playback and recording devices.
2. Drag audio files into the window (or use **Import**). Each file gets its own track.
3. Press **Space** to play and pause. Click the ruler to place the playhead. Press **Space twice quickly** to stop and jump back to where you placed it.
4. Click **FX** on a track to add plugins. Click a slot to pick a plugin, **Edit** to open it.
5. To export: open **Master FX**, put **Recorder** in the last slot, press **Record** in the Recorder, then **Play**. Press **Stop** in the Recorder and choose where to save the WAV.

## The main window

### Toolbar

| Control | What it does |
|---|---|
| **Play / Pause** | Starts and pauses playback (also **Space**). Playback keeps going through silence until you stop it. **Space twice quickly**: stop and jump back to the spot where you last put the playhead by hand (by clicking the timeline, or with Home). Buttons and knobs never take the keyboard, so Space always means play / pause. |
| **Stop** | One click: stop and return to where you last placed the playhead. Double-click: jump to the loop start, or to the start of the song if there is no loop. |
| **Rec** | Records the audio input. See [Recording](#recording). |
| Time display | Bar.beat and minutes:seconds of the playhead, on a segment display. |
| **Move (V), Cut (C), Points (P), Draw (D), Select (S)** | Playlist tools. See [Editing](#editing). |
| **+ / -** | Zoom out and in (also **Ctrl + mouse wheel**). |
| **BPM** | Session tempo, 20 to 300. Drag up/down for 1 BPM steps, Ctrl / Shift / right-drag for 0.01 steps, mouse wheel for 1 BPM (Ctrl: 0.1), double-click to type. |
| **Tap** | Tap tempo: click it in time with the music. |
| **Metronome** + knob | Click on every beat, accented on the first beat of the bar, with its own volume. It is heard on the speakers only and is never recorded. It goes quiet while you tap the tempo and comes back 1.5 s after the last tap. |
| **+ Track / + Group** | Adds an audio track or a group track. |
| **Import** | Opens audio files (WAV, AIFF, FLAC, MP3, OGG). |
| **Master FX** | The master inserts and the loudness meter. |
| Undo / Redo arrows | See [Undo and redo](#undo-and-redo). |
| **Learn / + Automation** | Creates automation for any control. See [Automation](#automation). |
| **Listen** knob | Your monitoring volume only. It never changes what the Recorder records. |
| Master meter | Left/right peak meter with peak hold and the peak value in dB. Click it to reset the hold. |
| **Audio...** | Choose the input and output device, sample rate and buffer size. |
| **Rescan plugins** | Scans the VST3 folder again. |

The status bar at the bottom shows what the DAW is doing (plugin scan progress, what Learn caught, why something didn't happen). The Ephemera logo sits at its right end; when the window is wide enough, a larger logo also appears at the right of the toolbar.

There is deliberately **no master fader**. The master output is exactly what your master inserts produce, so the Recorder and the loudness meter always see the signal you will export. Use **Listen** to change how loud you hear it.

### Track headers

Each track header has:

- **Name** (click to rename).
- **M** mute and **S** solo. Solo silences the other audio tracks but never the groups, so soloed tracks are still heard through their groups.
- **●** input monitor and record arm (red when on).
- **FX** opens the track's inserts, sends and buses.
- **Clr A** clears all automation on the track: the volume automation and the points of every automation lane (the empty lanes stay; delete them with their **x**). Ctrl+Z brings it back.
- **Track / Group** switch.
- **Trim** removes silence and DC offset from the track's clips (see below).
- **Delete** removes the track.
- Volume fader (double-click resets) and a level meter.

Click a header to select the track. Ctrl-click adds tracks to the selection, Shift-click selects a range.

**Group tracks** have no clips of their own. They receive audio from other tracks through sends and buses, process it with their own inserts, and pass it on.

## Editing

| Tool | How it works |
|---|---|
| **Move (V)** | Click a clip to select it, drag to move. Every selected clip moves together, keeping the gaps between them. Drag up or down to move clips to another track; they then play through that track's plugins and routing. Clips can't be dropped on Group tracks. Ctrl-click adds or removes a clip from the selection. Dragging on empty space draws a selection box. |
| **Cut (C)** | Click a clip to split it at that point. |
| **Points (P)** | Click on a track or automation lane to add a point, drag a point to move it, right-click a point to delete it. The point handles are shown only while this tool is active; with the other tools, automation is just a line. |
| **Draw (D)** | Hold the mouse and draw an automation curve freehand. It is drawn as a plain line while you draw; when you let go, hand jitter is smoothed out and extra points are removed, so you get a clean, smooth curve. |
| **Select (S)** | Drag a box to select every clip it touches, across as many tracks as you like. Ctrl keeps the clips already selected. |

- The grid follows the BPM: bars and beats on the ruler, snapping to 1/16 notes. Hold **Alt** to place things freely.
- **Ctrl+C** copies the selected clips. **Ctrl+V** pastes them at the **mouse cursor** (not at the playhead), starting on the track under the cursor. If the mouse is not over the playlist, they are pasted at the playhead.
- **Ctrl+B** duplicates the selection right after itself, back to back. Press it again to keep chaining copies.
- **Delete / Backspace** removes the selected clips, or the selected tracks if no clip is selected. **Ctrl+A** selects all clips.
- **Loop:** right-drag on the ruler to set a loop region, right-click the ruler to clear it.
- **Overlapping clips** on the same track (for example two takes over the same bars) are stacked under each other in sub-rows instead of on top of each other. The track grows taller automatically. Every clip still plays; the sub-rows only change how they are shown.
- **Trim** (track header): removes silence below -50 dBFS at the start and end of the selected clips on that track (or all its clips if none are selected) and removes DC offset. The clip stays where it is on the timeline and the sound now starts right at the clip start. Very short fades prevent clicks.
- **Zoom:** Ctrl + mouse wheel zooms around the mouse. The mouse wheel alone scrolls.

## Recording

1. Choose your input in **Audio...** if the default device is not the one you want.
2. Press the **●** button on the track(s) you want to record on. You hear the input through the track, with its plugins.
3. Press **Rec**. Playback starts from the playhead and recording begins.
4. Press **Rec** again or **Stop** to finish. The take appears as a clip on every armed track.

If no track is armed, **Rec** records onto the selected track and arms it. While recording, the take is written to a temporary file that is deleted as soon as the clip is loaded.

The take is placed where you played it: it is moved back by the plugin delay compensation and your audio interface's latency. See [Latency compensation](#latency-compensation).

## Mixing and routing

Click **FX** on a track to open its window. From top to bottom:

1. **10 insert slots.** Slots with a plugin in them are highlighted. Click a slot to choose a plugin, **Edit** to open it, and use the slider on the right for that slot's Wet / Dry. A plugin at **Wet / Dry 0** is bypassed: it is not run and adds no latency. Scroll the mouse wheel over a slot to move its plugin up or down the chain (the mouse follows the plugin). Every plugin also has **In gain** and **Out gain**.
   Under the slots, **Channel latency** shows how much delay this channel's plugins add; click it to see each plugin's latency.
2. **Sends** (post-fader) to Group tracks, each with its own level. Starts with one, add more with **+ Send**.
3. **Bus**: where the whole track output goes. A track feeds exactly one bus (a Group track) or, when empty, the Master. Buses can feed other buses, so you can chain them, for example lead vocal -> vocal bus -> mix bus -> Master. Use sends when you want to feed several effects at once.
4. **Clone track** adds a copy of the track right under it, with all its plugins and their settings, In / Out gain, Wet / Dry, sends, bus, volume and automation, but without any audio. VST3 plugins in the copy load in their own new processes and take over the same parameter values once loaded.

Group tracks can send and bus only to groups further down the track list, so feedback loops are impossible. For a chain like vocal bus -> mix bus, put the mix bus below the vocal bus.

### External sidechain

The Compressor, Gate / Expander and Parametric EQ have a **Sidechain** box at the top of their window. Click it and pick any track or group: its signal now drives the detector (when to compress, open, or move a dynamic EQ band), while the plugin still processes its own track. Example: put a Compressor on the bass, choose the kick track as Sidechain, and the bass ducks on every kick. **Off (own signal)** goes back to normal. In the Parametric EQ the choice applies to the dynamic bands whose **Ext SC** button is on; each band listens to the chosen track filtered at its own frequency, in its own Stereo / Mid / Side mode. Works on tracks, groups and Master FX.

**VST3 plugins** that have a sidechain input (most compressors, gates, dynamic EQs and ducking tools do) get a **Sidechain** box right under their slot in the FX panel, once the plugin has loaded. Pick a track there and it is fed into the plugin's sidechain input (stereo, or mixed to mono if the plugin wants mono). Then switch the sidechain on inside the plugin itself, the way that plugin does it (often a button called SC, Ext or Side). With Off, the plugin's sidechain input gets silence.

- The sidechain signal is the source track's output after its plugins and its volume fader (post-fader), so muting or turning down the source turns down the sidechain too.
- Any track can be the source, in any order in the list: sources are always processed first.
- If you build a circle (A sidechains B and B sidechains A), it still works, one side just reacts to the other one block later. No crashes, no feedback.
- The sidechain is latency compensated, also in chains with buses and in Master FX. If the plugin sits later in time than the source (for example a latency plugin before it on its track), the sidechain is delayed to match. If the source is the later one (for example a 100 ms plugin on the kick), the track with the sidechained plugin is delayed instead, so the ducking lands exactly on the hit. This can add a bit to the total compensation shown as **PDC**. Only sidechain circles cannot be aligned and stay as described above.
- The choice is undoable and is copied by Clone track. If the source track is deleted, the box goes back to Off.

### Master FX and loudness

**Master FX** has 10 insert slots and, under them, a **loudness meter** (EBU R128 / ITU-R BS.1770) measured on the master output:

- **Long-term** (integrated, gated) loudness in LUFS.
- **Short-term** (3 s) loudness in LUFS, also shown as an LED meter from -40 to 0 LUFS with a printed scale and a -14 LUFS reference mark.
- **Momentary** (0.4 s) loudness.
- **Dynamic range** (LRA) in LU.
- **Reset** starts a new measurement. The meter keeps measuring even when the window is closed.

## Automation

**Volume automation** is drawn directly on each track with **Points** or **Draw**.

**Any other control** can be automated: stock plugin knobs, insert Wet / Dry, In gain, Out gain, and parameters inside VST3 plugins.

1. Press **Learn** (it turns red).
2. Move the control you want to automate. The status bar shows what was caught.
3. Press **+ Automation**. An automation lane appears under the track, showing the control's name and current value.
4. Edit the lane with **Points** or **Draw**. Click **x** on the lane header to delete it.

To erase all automation of a track at once, press **Clr A** in its header (undoable).

Automation plays while the transport is running. When stopped, you can move the control freely. Open stock plugin windows show their knobs moving with the automation.

## Latency compensation

Some plugins delay the sound: the Denoiser (about 21 ms), the Live Tuner (about 3.8 ms), the Limiter (its lookahead), and many VST3s. Ephemera compensates automatically:

- Every plugin reports its delay, including VST3 plugins running in their own processes.
- Every path to the master (tracks, sends, buses, chains of buses, master inserts) is delayed so all of them line up with the slowest one. Example: three tracks whose plugins add 100 ms, 200 ms and 0 ms get 100 ms, nothing and 200 ms added, so all three arrive together. Wet / Dry inside a slot is aligned too, so blending a delayed plugin never sounds like a flanger.
- A plugin with **Wet / Dry at 0** is bypassed: it is not run at all and adds no latency.
- Under the inserts in each **FX** window, **Channel latency** shows how much delay that channel's plugins add. Click it to see each plugin's latency.
- The toolbar shows the total delay (for example **PDC 100.0 ms**). The playhead and the metronome follow what you actually hear.
- **Recording is compensated too.** Because everything you hear is late by that amount (plus your audio interface's own latency), you perform late against the timeline. When you stop, the take is moved back by exactly that amount, so it lands on the beat you played to.

## Undo and redo

The arrow buttons in the toolbar, **Ctrl+Z** and **Ctrl+Y** (or **Ctrl+Shift+Z**) undo and redo:

- clip edits: moves, cuts, pastes, duplicates, deletes, trims, imports and recordings;
- tracks, track type, mute, solo, volume, sends and buses;
- automation points, drawn curves and automation lanes;
- adding, removing and reordering plugins, every stock plugin control, In / Out gain and Wet / Dry;
- parameter changes made inside VST3 plugin windows.

One knob gesture, from press to release, is one undo step. Controls that are being moved by automation during playback do not fill the history.

## The look

Ephemera is styled like studio hardware, not like a flat app:

- **Materials.** Brushed and polished metal (the toolbar, track headers, buttons, many plugin panels), bead-blasted satin metal, wrinkle and hammertone paint, smooth plastic, soft-touch rubber, and a little walnut on the Channel EQ. Each stock plugin has its own panel finish.
- **Knobs.** Steel knurled skirts with soft-touch rubber caps, glossy black or coloured plastic caps, and machined aluminium for the big knobs, each with a printed scale and a lit arc that shows the value.
- **Displays.** Recessed glass screens for graphs, segment digits for time, BPM and loudness, LED meters for levels.
- **Light.** Reflections on metal come from a few fixed "lamps", so neighbouring parts share the same highlight. Shadows and gradients are short and quiet; crisp hairlines and square frames give the rounded controls something straight to sit against.
- **Colours.** Cool graphite and steel, off-white lettering, amber lamps, phosphor-green displays.
- **Performance.** Textures, panels, display backgrounds and knob bodies are rendered once (at your screen's scaling) and then only copied. While playing, only the thin strip around the playhead is redrawn, not the whole playlist. The audio clips in the playlist are kept flat and simple on purpose.
- **Icon.** The Ephemera logo (a short burst of sound dissolving into fading echoes) is the program icon in the taskbar and the window title, with a simplified version for the smallest sizes.

## Stock plugins

All stock plugins open in their own windows. Every plugin has **In gain**, **Out gain** and **Wet / Dry** (at 0 the plugin is bypassed). Knobs: drag up/down, double-click resets. Every control can be automated.

| Plugin | What it does |
|---|---|
| **Parametric EQ** | Graphical parametric EQ with up to 12 bands: Bell, Low/High shelf, Low/High cut (12/24/48 dB/oct), Notch, Band pass. Per-band Stereo / Mid / Side, **Dynamic** mode (the band moves with the signal and the curve shows it) with per-band **Dyn thresh**, **Dyn range**, **Dyn attack** (0.1 to 200 ms, default 5) and **Dyn release** (5 to 2000 ms, default 80), **Sidechain** box at the top plus a per-band **Ext SC** button (on by default, shown for dynamic bands): dynamic bands with Ext SC on react to the chosen track instead of their own signal, for example a dip around 2 to 4 kHz in the guitars only while the vocal sings; band **Solo**, **Bypass**, pre/post spectrum analyzer. Double-click the graph to add a band, drag to move it, mouse wheel for Q, right-click to delete. Under the graph, the selected band's main controls sit in the first row; the second row holds Dyn attack / release, the band buttons (Dynamic, Ext SC, Solo, Bypass, Delete band) and In / Out gain and Wet / Dry. The analyzer is drawn as a smooth curve. |
| **Channel EQ** | Four-band channel-strip EQ: **HP** (16-350 Hz) and **LP** (1-20 kHz) filters with a **Filters** on/off button (at the ends of their ranges, 16 Hz and 20 kHz, they are off), **LF** shelf (30-450 Hz, **Bell** button turns it into a bell), **LMF** bell (0.2-2.5 kHz) and **HMF** bell (0.6-7 kHz) with Q, **HF** shelf (1.5-16 kHz, **Bell** button), In / Out gain and an **IN** button. While you hold a band's frequency knob, that band is soloed so you hear exactly what you are picking. |
| **Low / High Cut** | Two knobs: **Low cut** (20 Hz to 1 kHz) and **High cut** (1 to 20 kHz), both 24 dB/oct. At the ends of their ranges (20 Hz and 20 kHz) the filters are off. |
| **Compressor** | Clean compressor with a scrolling display: input/output levels, a separate gain reduction strip under them, a draggable threshold line and a transfer curve with the current level. Threshold, Ratio, Attack, Release, Knee, Makeup. Defaults: Threshold -18 dB, Ratio 4:1, Attack 2.5 ms, Release 10 ms, Knee 6 dB, Makeup 0 dB. **Sidechain** box: let another track drive it (ducking). |
| **Limiter** | Lookahead brickwall limiter. The display shows input and output history, a separate gain reduction strip, a draggable output level line, and In / Out / GR meters with peak hold (double-click the graph to reset them). Gain, Output level (ceiling), Lookahead, Release. |
| **Gate / Expander** | Gate and expander in one, with a scrolling level display, a draggable threshold, a separate gain reduction strip and a transfer curve. Low ratios expand, high ratios gate. Threshold, Ratio, Range, Attack, Release. **Sidechain** box: open the gate from another track (for example, a kick-triggered gate on a pad). |
| **De-esser** | Soft split-band de-esser. Everything above the chosen frequency becomes a dynamic band that is turned down only when sibilance hits. Modes: **Split band**, **Wide** (turns the whole signal down), **Listen** (hear the sidechain band). Drag the frequency on the graph, drag the threshold on the level meter. Defaults: Split band, 2 kHz, Threshold -32 dB, Ratio 10:1, Max reduction 24 dB. |
| **Denoiser** | Real-time spectral noise reduction with no AI or neural networks (an OM-LSA estimator: optimally modified log-spectral amplitude with speech presence probability). It learns the noise in every one of 513 frequency bins and decides, bin by bin and moment by moment, how likely it is that the voice is there. That is the difference from a gate: noise is removed also *while* the voice plays, in the bins between its harmonics, while the bins that carry the voice keep their level and tone. In the pauses everything goes down to Range. 6 **Bias** faders (how much the noise estimate is raised per band: more = cleaner but harder on quiet details) and 6 **Range** faders (maximum reduction, down to -48 dB). The diamond handles left of each row move all six bands together. The mouse wheel moves a fader (or, over a diamond handle, all six) in 0.5 dB steps. The green bars show how much noise is being removed right now. **AUTO** keeps learning the noise while playing (off freezes the learned profile), **SLOW** adapts slowly for steady hiss. Knobs: **Ratio** (how strictly uncertain bins are treated as noise: 1-2 gentle, higher harder), **Hysteresis** (once the signal has opened up, pauses are recognised a little later, so word endings are not clipped), **Voice protect** (how much the bins that carry the voice are spared), **Attack** and **Release** (how fast the reduction lets go when the voice starts and comes back after it), **St.link**. The six bands always cover the whole spectrum (20 Hz to 20 kHz). Defaults: Bias +1 dB, Range -48 dB, Ratio 3, Hysteresis 100%, Voice protect 90%, Attack 0.1 ms, Release 2 ms, St.link 0%. Adds about 21 ms of latency. Measured against a carefully tuned gate on a voice in noise: the gate leaves the noise under the voice untouched (and loses 1-2 dB there in loud noise), the Denoiser improves the voice-to-noise ratio under the voice by 3 to 8 dB and takes the pauses down 20 to 35 dB further. |
| **Live Tuner** | Real-time pitch correction (A4 = 440 Hz by default) with about **3.8 ms** of latency, built for live use and tracking. **Key** (C to B) and **Scale** (Chromatic, Major, Minor, Harmonic minor, Melodic minor, Dorian, Phrygian, Lydian, Mixolydian, Major pentatonic, Minor pentatonic, Blues): the voice is pulled only to notes of that scale; a sung note outside it goes to the nearest note that is in it. Chromatic (the default) uses every semitone. **Detune** moves the whole note grid smoothly by up to one semitone up or down, for beats that aren't tuned to A4 = 440 Hz (for example 432 Hz). Under it the tuner shows every conversion at once: A4 in Hz, cents, semitones, the frequency ratio and how many Hz above or below 440. You can also type the value: cents (`-31.8`), semitones (`-0.3 st`) or just the A4 frequency (`432`). Double-click returns to 440 Hz. Two main knobs. **Speed**: how fast the pitch is pulled to the nearest note of the scale, from a slow, gentle glide (about 0.8 s) to an instant, hard snap. **Naturalness**: what gets corrected. At 0% the exact pitch at every moment is corrected, so vibrato and small wobbles are flattened (robotic). At 100% only the centre of the note is corrected, so vibrato and natural inflection pass through while the note still lands in tune. Fast + 0% = hard robotic effect; slow + 100% = transparent tuning. Correction is always active (there is no hidden mode that switches it off by distance to the note). Breaths, noise and consonants are recognised as unpitched and pass through untouched. A display shows the target note, how far off you sing and how much is being corrected. |
| **Saturator** | Analog-style saturation with Tape, Tube and Fuzz models: Drive, Tone, Mix, Output. |
| **Reverb** | Algorithmic reverb: Size, Damping, Width, Pre-delay, Mix. |
| **Delay** | Stereo delay with Feedback, Tone, Mix, **Ping-pong** and **Sync to BPM** (1/1 to 1/16, dotted and triplet values; 1/8 by default). Choose **Off** to set the time in milliseconds. |
| **Space** | Reverb and delay in one. **Reverb** and **Delay** amount knobs, **Dry** level, **Time** (reverb decay in seconds, drag the box), **Rate** (delay synced to the BPM, 1/1 to 1/16 including dotted and triplet) with **Ping-pong**, **VRB DUCK** and **DLY DUCK** (turn the reverb or delay down while the dry signal plays, so the vocal stays clear), and a **tone slider** under it (left darker, right brighter) for both effects. **Low cut** (20 Hz to 1 kHz) and **High cut** (1 to 20 kHz) filter only the reverb and delay, never the dry signal; at the ends of their ranges they are off. In / Duck / Out meters for each effect, In / Out gain. |
| **Chorus / Flanger** | Modulated delay from chorus to flanger: Rate, Depth, Delay, Feedback, Mix. |
| **Stereo FX** | One-knob stereo effects. Pick a mode with the arrows, then turn the big **SFX** knob: **Pitch Widener** (left a little higher, right a little lower, for width), **Chorus** (three voices across the stereo field), **Mega Mod** (deep stereo flanging with slow auto-pan), **Phaser** (6-stage stereo phaser), **Unison** (four detuned voices). The left and right sides are modulated as mirror images, so the effect is wide but never leans to one side. SFX is at 1.00 by default. In / Out gain and meters. |
| **Stereo Widener** | Mid/side width control. |
| **Recorder** | Records whatever reaches its slot to a WAV file. This is how you export. See below. |

## Exporting with the Recorder

There is no "Export" or "Bounce" dialog. Exporting is done by the **Recorder**, a plugin that records whatever reaches its slot:

1. Open **Master FX** and put **Recorder** in the last slot.
2. Press **Record** in the Recorder, then **Play** the part of the song you want.
3. Press **Stop** in the Recorder.
4. The Recorder trims the silence at the start and end (below -60 dBFS, keeping 2 ms before the first sound and 50 ms after the last one so reverb tails are not cut), then asks where to save the 24-bit WAV. Cancel discards the take.

The take is written to a temporary file while recording and deleted as soon as you stop. The WAV you save is the only file Ephemera leaves behind. The metronome and the **Listen** knob never affect it.

The Recorder can also sit on a single track or a group to record just that part of the mix.

## VST3 plugins

- At every start, the DAW scans the standard VST3 folder (`C:\Program Files\Common Files\VST3`). The scan runs in separate processes: found plugins appear in the browser while it runs, and a plugin that crashes the scan is skipped instead of taking the DAW down. **Rescan plugins** scans again.
- Click an insert slot to open the plugin browser. Type to search by name, vendor or category; several words narrow the search (for example `comp eq`). Stock plugins (vendor "Ephemera") are listed first, in amber and in alphabetical order, followed by third-party plugins, also A-Z. The list updates live while the scan is running, so newly found plugins appear without reopening it. Enter or double-click inserts the plugin, **Remove plugin** empties the slot.
- **Edit** opens the plugin's own window, detached from the main window. Closing it only hides it; the plugin keeps running.
- Each VST3 plugin runs in its own `Ephemera` process, so you will see several of them in Task Manager. That is expected.
- A slot shows `[loading...]` while the plugin starts, `[failed: ...]` if it could not load, and `[crashed - bypassed]` if it crashed. The audio keeps going without it.

Notes:

- **Shell containers** (`WaveShell` files, which hold many plugins in one file, also when the container is a bundle folder with the library inside) are supported, and every plugin inside them shows up in the browser. After the normal scan, each container is scanned on its own, in a separate process with a hard 30-second limit. Only the container's list of plugins is read (the plugins are not started one by one), so even a container with hundreds of plugins is listed in seconds. If a container hangs, crashes or returns a broken list, only that process is killed; the rest of the scan is not affected. Every plugin found in a container is checked before it is listed (it needs a name, a plugin ID, a sane channel count, the right file, and must not be listed twice). Bad entries or whole containers are skipped, and the reason is shown in the status bar when the scan finishes (for example `WaveShell1-VST3.vst3 skipped: timed out after 30 s`).
- A plugin from a container is loaded by its exact plugin ID and name, so you always get the plugin you picked, not the first one in the container. Its process keeps the container loaded for as long as the plugin runs. If it fails to load, its slot shows `[failed: ...]`; if it hangs while loading (more than 20 s) or crashes later, the slot shows `[failed: loading timed out]` or `[crashed - bypassed]`. The audio engine keeps running either way.
- Plugins that run on external DSP hardware need that hardware connected; native versions work without it.
- Only VST3 is supported. VST2 and CLAP are not.

## Keyboard and mouse shortcuts

| Key | Action |
|---|---|
| Space | Play / Pause |
| Space twice quickly | Stop and jump back to where you last placed the playhead |
| Home | Go to the start |
| V / C / P / D / S | Move / Cut / Points / Draw / Select tool |
| Alt (while placing or dragging) | Disable grid snap |
| Right-drag on the ruler | Set a loop region (right-click clears it) |
| Ctrl + mouse wheel | Zoom the playlist around the mouse |
| Mouse wheel over an insert slot | Move that plugin up or down the chain |
| Mouse wheel over a Denoiser fader or diamond handle | 0.5 dB steps |
| Delete, Backspace | Delete the selected clips (or tracks) |
| Ctrl+A | Select all clips |
| Ctrl+C | Copy the selected clips |
| Ctrl+V | Paste at the mouse cursor |
| Ctrl+B | Duplicate the selection right after itself |
| Ctrl+Z | Undo |
| Ctrl+Y or Ctrl+Shift+Z | Redo |
| Double-click a knob or fader | Reset it |
| Double-click Stop | Jump to the loop start or the song start |

## Requirements

- Windows 10 or 11, 64-bit.
- Any audio device that works with Windows Audio.

## Known limitations

- Input monitoring through a track also goes through the compensation delay, so heavy-latency plugins on the session make live monitoring late. Bypass them while recording if that bothers you.
- **Master inserts can't be automated yet.** Put the plugin on a Group track and bus your tracks into it.
- Imported and recorded audio is held in memory, so very long sessions use a lot of RAM.
- Changing the sample rate after importing audio makes existing clips play at the wrong speed. Set the sample rate first.
- Overlapping clips on a track all play at once; there is no take / comp lane switching yet.
- Undo restores VST3 parameter values, but not a full preset change inside a plugin.
- The VST3 plugin list is not saved (by design), so plugins are rescanned at every start.
- Not built yet: clip fades and crossfades, a graphical note / pitch editor, a multiband compressor. External sidechain works in the stock Compressor, Gate / Expander and Parametric EQ and in VST3 plugins that have a sidechain input; other stock plugins have none.

## Building from source

The project is C++17 and uses [JUCE](https://juce.com) 7.0.12. Put JUCE in a `JUCE` folder next to `CMakeLists.txt`.

- **Windows (Visual Studio or MinGW):** configure with CMake and build the `ZeroSaveHost` target (it produces `Ephemera.exe`).
- **Cross-compiling from Linux:** use the included `toolchain.cmake` with `x86_64-w64-mingw32-g++-posix`. Linking is static, so the resulting `.exe` depends only on Windows system DLLs.

```
cmake -S . -B build -G Ninja -DCMAKE_TOOLCHAIN_FILE=toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Source files:

| File | Contents |
|---|---|
| `App.cpp` | Main window, playlist, track headers, FX window, plugin browser, toolbar |
| `zs_skin.h` | The analog look: materials, panels, keys, displays, meters, segment digits, logo |
| `zs_engine.h` | Audio engine, routing, automation, loudness meter, undo history |
| `zs_stock.h` | Stock plugin DSP |
| `zs_stock2.h` | Channel EQ, Space, Stereo FX and Live Tuner DSP |
| `zs_plugui.h` | Stock plugin editors |
| `zs_plugui2.h` | Channel EQ, Space, Stereo FX and Live Tuner editors |
| `zs_denoise.h` | Denoiser spectral engine |
| `zs_tune.h` | Live Tuner pitch detection and shifting engine |
| `zs_remote.h` | Out-of-process VST3 hosting and plugin scanning |
| `zs_common.h` | Shared types: parameters, filters |
| `shm.cpp`, `shm.h` | Windows shared memory and events |
| `juce-patches/` | Small changes to JUCE's VST3 loader (`juce_VST3PluginFormat.cpp` and `.h`): pick a plugin inside a container by ID as well as name, and a quick lister that reads a container's plugin list without starting every plugin. Copy both files over `JUCE/modules/juce_audio_processors/format_types/` before building. |
| `fonts/` | The embedded typeface (see License) |
| `icon/` | Program icon images (512 px and a simplified 32 px version) |

## License

This project uses JUCE under the GPLv3, so Ephemera is distributed under the GNU General Public License v3.

The interface typeface is TeX Gyre Heros (regular, bold and condensed), embedded in the program as a subset under the GUST Font License. The embedded copies are renamed "ZS Heros" as the license asks for modified versions; the original license notice is in `fonts/README-TeX-Gyre-Heros.txt`.
