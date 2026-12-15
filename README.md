<h1 align="center">Arturia Microfreak V - Hybrid Synth Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-8957e5?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Arturia Microfreak V - hybrid synthesizer plugin, oscillator modes, modulation matrix, Windows VST3</i></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Microfreak V on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Click to Install</h2>

<p align="center">
  <a href="https://studiowebwood.github.io/arturia-microfreak-v/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added four new digital oscillator modes to the Oscillator Type browser, including a formant filter type and a noise-based percussion mode.
* Fixed a bug where the modulation matrix lost its routing assignments after a preset was loaded from the browser via double-click.
* Improved the analog filter emulation engine, reducing CPU load by roughly 18 percent on dense polyphonic patches.
* Updated the preset browser to support drag-and-drop import of presets from the Windows file explorer into user banks.
* Removed the legacy VST2 binary from the installer package, leaving VST3 and standalone builds as the only targets.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Four new oscillator modes, modulation matrix fix, filter CPU reduction |
| 2026.1 | 2026-01-14 | Preset browser drag-drop, updated installer, VST3 default |
| 2025.4 | 2025-11-20 | Modulation matrix overhaul, new envelope shapes, MIDI learn fixes |
| 2025.3 | 2025-09-30 | Arpeggiator timing fix, standalone audio device handling, UI scaling |
| 2025.2 | 2025-08-06 | Filter drive stage, oscillator sync polarity fix, license manager update |
​
## Core features

* Digital oscillator engine with multiple selectable modes covering wavetable, virtual analog, FM, and noise sources.
* Analog-modeled filter section with low-pass, high-pass, band-pass, and notch responses plus a drive stage.
* Modulation matrix with eight slots routing envelopes, LFOs, and MIDI sources to any destination parameter.
* Envelope generators with adjustable curve shapes and per-stage time controls.
* Arpeggiator and step sequencer synchronized to host tempo or standalone clock.
* Preset browser with user banks, category tags, and import and export of preset files.
* Full MIDI learn for mapping hardware controllers to any on-screen control.
* VST3 and standalone application builds sharing the same engine and preset format.

## Migration from previous versions

Version 2026.2 drops the VST2 binary and moves user presets to a new location under the Documents folder, so older plugins may no longer see presets saved by version 2025.x. The modulation matrix now stores eight slots instead of four, and existing patches are migrated on first load with the extra slots left empty. Any custom MIDI learn maps created in 2025.4 or earlier are read once and converted automatically.

Before upgrading, open the preset browser and use Export Bank to write a backup of your user presets to a folder outside the plugin directory. Run the 2026.2 installer, then use Import Bank in the browser to bring the exported files back in. If you rely on VST2 in a host that does not scan VST3, keep the 2025.4 installer available until the host is updated.

## FAQ

### Do my existing patches load correctly in 2026.2?

Yes. Patches saved by 2025.x open without manual steps; the converter fills the extra modulation matrix slots as empty and preserves all other routings, oscillator settings, and filter values.
​
### Why does my host no longer list the VST2 version?

The 2026.2 installer no longer ships a VST2 binary. Rescan plugins in your host and select the VST3 entry, which points to the same engine and preset folder.

### Where are user presets stored after the upgrade?

They live in the Microfreak V folder under Documents, in separate subfolders for factory and user banks. The old location under ProgramData is read once during migration and then left untouched.

### Can I run the standalone build alongside the VST3 plugin?

Yes. Both share the same preset folder and can be open at the same time; changes saved in one appear in the browser of the other after a refresh.

## Notes

Arturia and Microfreak are trademarks of Arturia. Windows is a trademark of Microsoft Corporation. This page describes the Windows desktop builds of the plugin; other platforms and formats are documented separately by the vendor.

<!-- m:545cff652e -->

