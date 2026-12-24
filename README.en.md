<p align="center">
  <picture><source media="(max-width: 600px)" srcset="docs/images/banner.en.narrow.svg"><img src="docs/images/banner.en.svg" alt="HushRig: open-source guitar rig for Windows" width="100%"></picture>
</p>

<p align="center">
  <a href="README.md"><img src="docs/images/lang/pt.svg" alt="Português" height="32"></a>
  <a href="README.en.md"><img src="docs/images/lang/en-on.svg" alt="English" height="32"></a>
</p>

<p align="center">
  <a href="https://github.com/DevEduNunes/hushrig/actions/workflows/build.yml"><img alt="Build" src="https://github.com/DevEduNunes/hushrig/actions/workflows/build.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-green.svg"></a>
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows-0078D6">
  <img alt="Formats: Standalone and VST3" src="https://img.shields.io/badge/formats-Standalone%20%7C%20VST3-8A2BE2">
</p>

# HushRig

**Open-source guitar rig for Windows, standalone and VST3: play straight into your PC with low latency and no hiss.**

**[Download the installer](https://github.com/DevEduNunes/hushrig/releases)** · [Project page](https://eduardonunes.dev/hushrig/?lang=en) · [How to use](#how-to-use)

<p align="center">
  <img src="docs/images/app-main.png" alt="HushRig main screen" width="100%">
</p>

> The screen is generated automatically by CI on every build (`tools/Screenshots.cpp`). The latency and level values are **examples**. The app interface is in Portuguese.

## Why HushRig?

A guitar plugged straight into a PC usually has two problems: **hiss** (single-coil pickups, high gain, USB noise) and **delay** (default Windows audio drivers with large buffers).
HushRig tackles both: a **zero-latency noise gate** made for guitar and an audio path designed to run on **ASIO**.

> ⚠️ Project under active development (v0.2). Gate, pedals, presets and NAM amp sim already work; the visual pedal interface is on the [roadmap](#roadmap).

## Features

- **Latency meter**: shows in ms the real latency reported by the driver (input, output, buffer, CPU), with tips to reduce it
- Input and output **level meters**, with a threshold marker and a gate open/closed indicator
- Overdrive, EQ, chorus, delay and reverb **pedals**, with adjustable order (drag) and **presets** (factory and your own)
- **Amp sim** with `.nam` models from [Neural Amp Modeler](https://www.neuralampmodeler.com/): 0 ms of added latency, gain, bass/mid/treble and volume controls, volume normalization between models and a CPU meter
- **Noise gate** with threshold, hold and release — no lookahead, so **zero latency** added
- One-click **WAV recording** (24-bit, processed audio), saved to Documentos\HushRig
- **Dark theme** (black and purple) with rotary knobs
- **Input and output gain** with smooth transitions (no clicks)
- **Standalone and VST3** from the same code
- **Mono input** mirrored to both channels (guitar in stereo on your headphones)
- **Resizable window and maximize button**: cards rearrange into 1, 2 or 3 columns depending on the size (landscape or portrait monitor) and can be dragged to another position; the order is saved
- **In-app update**: on startup it looks for new versions on GitHub; if there is one, a download icon appears on the title bar and one click downloads and installs it
- **Complete installer** that also installs the [FlexASIO](https://github.com/dechamps/FlexASIO) ASIO driver

## Installation

1. Download `HushRig-Setup-x.y.z.exe` from the [Releases](https://github.com/DevEduNunes/hushrig/releases) page.
2. Run the installer. You choose the components:
   - **HushRig** (application)
   - **VST3 plugin** (installed in `Common Files\VST3`)
   - **FlexASIO** (low-latency ASIO driver)
3. Open HushRig.

> Windows may show the SmartScreen warning ("unknown publisher"), because the installer is not digitally signed yet. Click **More info → Run anyway**.

## How to use

1. Connect the audio interface and the guitar. **Use headphones** to avoid feedback.
2. In **Options** (corner of the app), choose the **ASIO → FlexASIO** driver, the input and the output. Uncheck *Mute audio input*.
3. Reduce the **buffer** (start at 256 samples and go down until it starts to crackle) to lower latency.
4. Adjust **Gate Threshold** until the hiss disappears when you are not playing. If the gate cuts off the end of notes, increase **Release**.

| Parameter | What it does |
|---|---|
| **Input Gain** | Gain applied before the gate |
| **Gate Threshold** | Level below which the gate closes |
| **Gate Hold** | How long the gate stays open after the signal drops |
| **Gate Release** | How fast the gate closes |
| **Output Gain** | Output volume |
| **Gate bypass** | Turns the gate off |

### Pedals and presets

Turn each pedal on with the button in the corner of its block. **Drag the title** of a block to change the order of the chain. The **Presets** selector comes with a few factory presets and stores yours (**Salvar** = save / **Excluir** = delete), in `Documentos\HushRig\Presets`. A preset stores the pedals, their order and the amp model; gains and gate stay as you left them.

### Amp sim (NAM models)

1. In the **AMP (NAM)** block, click **Carregar modelo...** (load model) and pick a `.nam` file (or an IR `.wav`). There are many free models made by the [Neural Amp Modeler](https://www.neuralampmodeler.com/) community.
2. The block shows how much of the buffer time the model uses (**CPU**). If it gets high (orange/red) or the sound crackles, switch to a lighter model or increase the buffer.
3. On the **AMP · GANHO E TOM** (gain and tone) card, adjust:

| Control | What it does |
|---|---|
| **Input** | Gain before the model (pushes the amp into more or less distortion) |
| **Bass / Mid / Treble** | Tone, applied after the model (±12 dB) |
| **Output** | Amp output volume |
| **Normalizar volume** | Evens out the volume between models using the loudness stored in the `.nam` |

The amp **adds no latency**. If the model was trained at a different sample rate from the device (for example 48 kHz in the model and 44.1 kHz in the driver), the block warns you, because the tone changes: prefer running at 48 kHz.

### Tips against hiss

The software helps, but check the source too:
- Interface preamp gain set too high
- Single-coil pickups (getting close to the monitor increases the hum)
- Laptop plugged into the charger (test on battery) and another USB port
- Guitar cable

## Updates

In the standalone app, every time you open HushRig it looks for a new version on GitHub. If there is one, a download icon with the version number appears on the title bar: click it and the app downloads the release installer, checks the SHA-256 and restarts already updated.

## Roadmap

- [x] JUCE skeleton (Standalone + VST3) and CI on GitHub Actions
- [x] Noise gate (threshold, hold, release) with tests
- [x] Installer with FlexASIO and in-app update
- [x] Latency meter and level meters
- [x] Pedals: overdrive, delay, reverb, chorus and EQ
- [x] Reorderable pedal chain (drag the title) and presets
- [x] WAV recording
- [x] Amp sim with [Neural Amp Modeler](https://www.neuralampmodeler.com/) models (load a `.nam`; zero added latency)
- [ ] Own interface with visual pedals
- [~] [HushRig in hardware](docs/hardware/README.md): ESP32 pedal (~US$ 14), controlled from a phone over Bluetooth (schematic, PCB and firmware ready; still to be assembled and validated on a real board)

## Building

The official build runs on GitHub Actions (`.github/workflows/build.yml`). To build locally you need Visual Studio 2022 (C++ workload) and CMake:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

The binaries are in `build/HushRig_artefacts/Release/`.

```
src/dsp/        # DSP with no JUCE dependency (testable; also used by the firmware)
firmware/       # hardware pedal (ESP32-S3), see docs/hardware/
src/update/     # version check, SHA-256 and updater
src/            # plugin processor and editor
tests/          # tests (Catch2)
tools/          # README screenshot generator and hushrig_ampbench (measures the cost of a .nam model)
installer/      # installer script (Inno Setup)
docs/           # project page (https://eduardonunes.dev/hushrig/)
```

### Project page

The page at https://eduardonunes.dev/hushrig/?lang=en is the `docs/` folder served by an nginx container (`Dockerfile` + `nginx.conf`) on the author's VPS, through Dokploy. After changing `docs/`, deploy manually: Dokploy → `hushrig` app → *General* → **Deploy**.

## Contributing

Issues and pull requests are welcome. To release a version, create a `vX.Y.Z` tag: CI builds and publishes the release with the installer.

### Benchmarking a NAM model

`hushrig_ampbench` (built along with the project) shows how much of the buffer time a model uses, at buffers from 64 to 512 samples:

```bash
build/Release/hushrig_ampbench.exe my-model.nam 48000
```

Below ~50% (p99) is safe; above that, prefer a lighter model or a larger buffer.

## License

[AGPL-3.0](LICENSE), compatible with the [JUCE](https://juce.com) license.

The amp sim uses [NeuralAmpModelerCore](https://github.com/sdatkinson/NeuralAmpModelerCore) (MIT), which includes [Eigen](https://eigen.tuxfamily.org) (MPL-2.0) and [nlohmann/json](https://github.com/nlohmann/json) (MIT). The test models in `tests/data/` come from the NAM Core repository.
