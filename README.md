<h1 align="center">Izotope Stutter Edit 3 - Glitch and Stutter Effects Plugin for Windows 10/11</h1>

<p align="center"><i>Izotope Stutter Edit 3 is a real-time glitch and stutter effects plugin built for electronic music production and live performance. It lets producers and performers trigger rhythmic repeats, gate patterns and parameter curves from MIDI controllers while the track plays. The plugin is aimed at anyone working in a DAW who wants tempo-locked glitch textures without editing audio by hand.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0969da?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Izotope Stutter Edit 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://katherinemehta.github.io/izotope-stutter-edit-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Izotope Stutter Edit 3

Izotope Stutter Edit 3 is an audio effects plugin from iZotope that slices incoming audio into gestures and replays those slices in rhythmic patterns. Unlike a simple beat repeat or delay, it bundles buffer repeats, gate sequencing, curve-based automation and MIDI performance control into one performance surface that syncs to the host tempo. That combination is what separates it from stock glitch tools and from one-trick stutter plugins.

It was built for the studio desk and the stage booth alike. Inside a DAW it runs as a VST3, VST2 or AAX insert on a track or bus, processing live audio from a synth, drum machine, vocal or full mix. On Windows it loads next to your existing chain of EQ, compression and reverb plugins, sits in the same project file, and follows the transport clock. Gestures can be fired from the keyboard, from automation lanes, or from a hardware MIDI controller mapped to its gesture engine.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or equivalent | Intel Core i7 / Ryzen 7 or better |
| RAM | 4 GB | 8 GB or more |
| GPU | Not required | Not required |
| Storage | 500 MB free space | 1 GB free space on an SSD |
| Host | VST3, VST2 or AAX compatible DAW | 64-bit DAW with MIDI controller support |

## What It Does

* Slices incoming audio into short buffers and replays them in tempo-locked rhythmic patterns.
* Triggers stutter gestures in real time from a MIDI controller, keyboard or DAW automation.
* Applies rhythmic gate patterns that chop the signal into on and off pulses synced to the project tempo.
* Automates plugin parameters through editable curves so a gesture can sweep filter, pitch or level over time.
* Syncs every effect to the host transport, keeping repeats aligned to bars and beats.
* Records gesture banks and scene presets so a performance can be recalled or reused later.
* Runs as an insert effect on individual tracks, buses or the master channel inside the DAW.

## Why It's Useful

If you have ever tried to build a stutter by hand, you know the routine: cut a clip, duplicate it, nudge the copies, crossfade the seams, and repeat for every variation. Izotope Stutter Edit 3 turns that into a gesture you fire once. The buffer is already sliced and waiting, so the repeat lands on the beat instead of after a manual edit session.

Live performers get a different benefit. A controller pad or key can trigger a fill, a gate pattern or a filter sweep mid-set without touching the laptop. Because the plugin follows the host clock, gestures stay locked to the track even when the tempo is pushed or a loop is retriggered, which is hard to manage with a chain of separate effects.

It also removes the risk of ruining a take. You audition glitches in real time, adjust the pattern and curves while the track keeps playing, then commit only what you want. The source audio file is never overwritten, so the original performance stays intact underneath the effect.

## Getting Started

1. Run the installer and let it place the plugin in your VST3, VST2 and AAX folders, then rescan plugins in your DAW.
2. Add Izotope Stutter Edit 3 as an insert on the track you want to process, such as a drum bus or synth channel.
3. Open the plugin window, choose a preset from the browser, and press a key on your MIDI controller to trigger the default gesture.
4. Drag the curve handles in the edit pane to change pitch, filter or level across the gesture, and listen while the track plays.
5. Save the result as a user preset in the plugin's preset menu, then recall it in the next session.

## Common Tasks

**Trigger a stutter fill on the last beat of a bar.** Load a preset that maps buffer repeats to a MIDI note, arm the track, and hit the pad as the bar counts down. The repeat follows the project tempo and stops when you release the key.

**Build a gated rhythm from a sustained pad.** Select a gate pattern preset, adjust the step length and swing in the pattern editor, and fire the gesture from automation at the start of the chorus. The pad is chopped into pulses without any audio editing.

**Map gestures to a hardware controller.** Open the MIDI learn panel, click a gesture slot, then press the pad or knob you want to assign. The mapping is saved with the preset so the same layout loads next session.

**Sweep a filter across a build-up.** Choose a curve preset that ramps the filter cutoff, set the curve length to the number of bars in the build, and trigger it from the DAW timeline. The sweep moves in sync with the transport.

## FAQ

### Can Izotope Stutter Edit 3 be used without a MIDI controller?
Yes. Gestures can be triggered from the computer keyboard, from host automation, or by clicking slots in the plugin window, so a controller is optional.

### Does it work on audio that is not already tempo-synced?
It follows the host transport, so the incoming audio needs to be playing in time with the project for repeats to land on the beat. You can still fire gestures on unsynced material, but the rhythmic result depends on the host clock.

### Can I use several instances on different tracks at once?
Yes. Each instance runs independently with its own preset and gesture bank, which is common when treating drums, synths and vocals separately.

### Does it record the glitched output to a file?
No. It processes audio in real time as an insert effect, so you capture the result by recording the DAW track output or by bouncing the track after the performance.

## Notes

Izotope Stutter Edit 3 is a commercial plugin from iZotope, Inc. Windows, VST, VST3 and AAX are trademarks of their respective owners. Feature availability and system requirements may change between releases; check the vendor documentation for the version you install.