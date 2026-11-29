# Signal Room

Signal Room is a browser-based sound designer for dark ambience, Foley, and UI effects. Use it to make corridor hums, concrete footsteps, terminal clicks, and other sounds for visual novels and games. It synthesizes audio locally with the Web Audio API and runs offline from a single HTML file.

## Quick start

1. Open `procedural-sound-designer.html` in a browser with Web Audio support.
2. Click a preset. It loads its settings and plays immediately.
3. Adjust the controls and click **Прослушать** (Play) again. Edits take effect on the next playback. Double-click a slider or numeric field to restore that control to the selected preset's value.
4. Click **Mutate** to hear a variation, or **Скачать WAV** (Download WAV) to export the current settings. The export includes release, reverb, and delay tails.
5. Use the waveform to check the attack and tail. Use the spectrum to see where a sound might compete with music or dialogue.

The file format is stereo **16-bit PCM WAV at 44.1 kHz**. The interface labels are in Russian. The **Пространство · Reverb и Delay** panel contains the room and echo controls.

## Pick a starting point

| Preset | Use it for |
| --- | --- |
| Fluorescent Hum | A persistent electrical tone in a corridor or office |
| Distant Night Wind | Drafts behind windows and distant outdoor air |
| Subway / Industrial Drone | Underground machinery or tension beneath a scene |
| Heavy Footstep / Thud | Concrete footsteps, dull impacts, and heavy objects |
| CRT / Terminal Click | Text ticks, menu actions, and terminal input |
| Psychological Tension Sting | A short accent at a reveal or sudden scene change |
| Static / VHS Glitch | Broken transmissions, tape noise, and interface glitches |

## How the controls shape the sound

| Controls | What to change |
| --- | --- |
| Oscillators and sub | Choose a wave, level, semitone offset, and **Detune** for each of the three oscillators. The sub sits an octave below the base pitch. A short downward pitch sweep gives impacts weight. |
| Noise | White noise gives a bright crackle, pink noise gives a softer hiss, and brown noise emphasizes the low end. Use the separate noise envelope and choose a steady layer, gusts, a scuff, or dropouts. |
| ADSR | **Attack** controls how quickly a sound enters, **Decay** how it settles, **Sustain** the held level, and **Release** how it fades. The hold time sets when release starts. |
| Filters and LFO | Two filters run in series. Use **Lowpass** to dull the top, **Highpass** to clear the lows, **Bandpass** to isolate a range, and **Notch** to remove a narrow band. **Q** changes the resonance or width. A slow **LFO** can move the cutoff or pitch. |
| Saturation and Bitcrusher | Light saturation adds harmonics and thickens simple waves. Lower the crusher's bit depth or sample rate for gritty radios and VHS effects. **Bitcrusher %** blends the effect into the signal. |
| Reverb and delay | **Room Size** changes the early reflections, **Decay** controls how long they linger, and **Reverb Wet** sets their level. Longer delay times separate the repeats, while **Feedback** makes them last longer. |

## Five ways to make the sounds your own

1. **Detune the layers before turning them up.** For an electrical hum, keep the main oscillator steady and try offsets of roughly −7 and +11 cents on the quieter layers. Add 10–25% saturation and listen for the slow beating between them.
2. **Filter for distance.** For a hum behind a wall, try a lowpass cutoff around 650–1,200 Hz and 10–20% reverb wet. For a close terminal click, keep the room send low and leave enough top end for the attack to read. Judge both sounds against dialogue at game volume.
3. **Make a small set from one patch.** Tune a footstep, click, or rustle, then click **Mutate** and export. Repeat until you have three or four usable takes. Each click starts from the same base patch until you edit a control or select a preset. Mutate changes pitch, filter cutoffs, detuning, timing, and seed. Change **Seed** alone when you want a different noise and reverb texture with the same control values. Record both the seed and settings to recreate a take.
4. **Give each layer a job.** In Audacity, place a click and a low drone on separate tracks. Bring the drone in 30–100 ms first and start with it about 10 dB quieter. In a game, use separate audio channels or players so the ambience can continue under one-shot effects.
5. **Keep each location consistent.** Start with a small room and short, quiet reverb for a booth. Use a longer decay for a concrete stairwell or enclosed alley. Keep outdoor reverb subtle in open spaces. Reuse the room settings across footsteps, doors, and props in the same location.

## Use the WAV files in your game

In **Ren'Py**, save your variations under `game/audio/` and choose one at each footstep cue.

```renpy
define concrete_steps = [
    "audio/concrete_step_01.wav",
    "audio/concrete_step_02.wav",
    "audio/concrete_step_03.wav",
    "audio/concrete_step_04.wav",
]

label corridor:
    $ renpy.sound.play(renpy.random.choice(concrete_steps))
    "A footstep echoed down the corridor."
    return
```

In **Godot**, copy the WAV files into the project and assign them to an `AudioStreamPlayer`. Use separate players for ambience and effects when they need to overlap.

For a looping ambience bed, trim to a steady section and crossfade the loop seam in an audio editor. Signal Room exports a complete sound with its attack and tail.
