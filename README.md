# PicoDoom

PicoDoom is Doom for small handhelds: about 64 MiB of RAM, a QVGA-class panel (240x320) and no GPU. It is a fork of [doomgeneric](https://github.com/ozkl/doomgeneric), kept close to upstream, with a Wayland back end for the picowl compositor, sound effects and music through ALSA, and changes that make the renderer and the present step cheaper on an ARMv5 core without an FPU. HP iPAQs are the example and test devices.

The game itself is the doomgeneric port of the Chocolate Doom code base. A WAD is needed: the shareware `doom1.wad`, [Freedoom](https://freedoom.github.io/), which is what the tests use, or the game data of a Doom you own. Which data runs is in [docs/wads.md](docs/wads.md).

## Features

- Wayland: a window in `wl_shm` buffers that follows the size the compositor configures, fullscreen, application id and title, key map from the command line, the screen kept on while the window is shown. The converter from the 320x200 indexed frame to RGB565 is unrolled for the picture widths that occur and can damage only the rows that changed.
- Sound effects: an integer mixer for 16 voices and a minimal ALSA layer that talks to the kernel with ioctls, so it links statically on ARMv5 without libasound. One audio thread mixes with blocking writes, or the game thread fills the device queue itself with `-audio-mode tick` and there is no audio thread at all.
- Music: pre-rendered tracks, one FLAC file per song, mono at 22050 Hz, decoded into a ring that the audio thread, or the game thread in tick mode, mixes. A song is found by a hash of its music lump in the `index.txt` of the music directory; a song without a file is silent. A pack is rendered from a WAD on another machine; the tool for it is a plan and not in this repository ([docs/audio.md](docs/audio.md)).
- Speed: a cache of the result of `R_GetColumn` per texture column, which cuts data TLB walks by 47 %, and the draw loops keep their sources in locals. On an h2200 both raise the headless timedemo from 56.4 to 67.8 frames per second.

The command line options are in [docs/options.md](docs/options.md), building in [docs/building.md](docs/building.md) and the measurements in [docs/performance.md](docs/performance.md). The upstream notes about porting are in [docs/doomgeneric.md](docs/doomgeneric.md).

<p>
<img src="docs/img/h2200-doom-title.svg" width="240" alt="The Freedoom title screen on an iPAQ h2200.">
<img src="docs/img/h2200-doom-game.svg" width="240" alt="Doom running alone on an iPAQ h2200, with the 4:3 picture centred.">
<img src="docs/img/h2200-doom-landscape.svg" width="354" alt="Doom running alone on an iPAQ h2200 turned to landscape.">
<img src="docs/img/h2200-doom-tiled.svg" width="240" alt="Doom in the lower tile of an iPAQ h2200 with a terminal above it.">
<img src="docs/img/h5550-doom-tiled.svg" width="240" alt="Doom in the lower tile of an iPAQ h5550 with a terminal above it.">
</p>

<!-- The pictures on the glass are captures from an iPAQ h2200 (the h5550 one from an iPAQ h5550) under picowl 0.7.2, playing Freedoom 0.13.0; the tiled ones show the panel, a Havoc terminal and the game window. The iPAQ drawing is CC-BY-SA-4.0, see LICENSES/CC-BY-SA-4.0.txt. -->

<p>
<img src="docs/img/startup-melt.svg" width="240" alt="The Freedoom title screen, the screen melting away, and the first level, in an iPAQ h2200.">
<img src="docs/img/demo-3s.svg" width="240" alt="Three seconds of the Freedoom demo in an iPAQ h2200: firing, picking up a clip.">
</p>

<!-- The two animations play real engine frames of Freedoom at 35 tics a second, written by a headless build of the engine, scaled as the Wayland back end scales them, and shown in the iPAQ drawing with the timing idealised. They are not device captures. -->

## Status

This is version 0.1.0. The table says what works and where it was verified.

| area | state | verified where |
|---|---|---|
| Wayland back end: window, fullscreen, key map, keeping the screen on, resize | working | h2200 under picowl, and a container with a headless picowl |
| Present options (`-present-direct`, `-presentmode new`, `-damage rows`) | working, off by default | host tests: the new converter equals the old one on 7,156 demo frames in 18 geometries, and a model of the compositor finds no stale pixels in 200,383 commits; on the h2200 in fullscreen with `-audio-mode tick`, 28.2 frames per second against 25.3 without them in portrait and 22.7 against 20.1 in landscape |
| Sound effects, thread mode | working | listened to on the h2200, where it costs 5 to 8 % of the frame rate ([docs/performance.md](docs/performance.md)); host test of the mixer against a 64-bit reference, bit for bit, native and under qemu-arm-static |
| Sound effects, tick mode | working, off by default | host tests on a fake PCM device including stalls; on the h2200 fullscreen 2.8 % (portrait) and 5.0 % (landscape) faster than thread mode |
| Music | working with a rendered Freedoom pack | played on the h2200 (title and E1M6 tracks heard in 180 s runs); not run with a pack from a commercial WAD | host tests with a Freedoom pack, and a qemu run that is bit-identical to the rendered track |
| The 2019 and later Doom and Doom II IWADs, SIGIL, SIGIL II, a clear error for files that cannot run | working, with the limits in [docs/wads.md](docs/wads.md) | headless runs of every IWAD and add-on of the author; host tests on synthetic files; Freedoom frames and demo lengths unchanged. Not run on a device |
| Texture column cache and draw-loop locals | working | h2200 timedemo: 56.4 to 67.8 frames per second headless |
| h5550 | working | 350 s Freedoom title and demo loop under picowl, tiled: about 30 frames per second, 57.9 % CPU, 1 xrun, no crash |
| h3900 and hx4700 | not measured with these changes | the h3900 ran the engine benchmarks without the Wayland back end |

## Licence

GPL-2.0-or-later, as the Doom source it is based on. The iPAQ drawing in the framed pictures is CC-BY-SA-4.0. See [LICENSES/](LICENSES/).
