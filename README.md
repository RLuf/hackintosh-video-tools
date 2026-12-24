# Hackintosh Video Tools

Real tests of graphics and video acceleration for macOS running on PC hardware, in one app delivered as a `.dmg`: a checklist of calls into the system with the answer verified, stress loads, and live charts of memory, load, temperature and power.

macOS 13 or newer, x86_64 (Intel and AMD) and Apple silicon.

![Checklist](screenshots/checklist.jpg)

## Measured on real hardware: AMD Radeon 610M

Run on a Lenovo IdeaPad 1 82X5 (Ryzen 5 7520U, AMD Radeon 610M) with macOS Sequoia 15.8.5, on the open source driver from [hackintosh-radeon-610m-sequoia](https://github.com/RLuf/hackintosh-radeon-610m-sequoia): ten minutes of the four stress loads together with **0 errors**, and frames presented on screen at **59.8 per second**.

<div align="center">

![SuperTuxKart on Metal on the Radeon 610M](screenshots/radeon-610m-supertuxkart-metal.gif)

</div>

The same machine racing SuperTuxKart 1.5 through Metal at 87.8 frames per second (1024 x 576), screen recording. More captures and narrated videos, in English and Portuguese: [about.rogerluft.com.br/radeon-610m.html](https://about.rogerluft.com.br/radeon-610m.html).

SuperTuxKart artwork is by the SuperTuxKart team and contributors, under CC BY-SA and compatible licenses: <https://supertuxkart.net>.

## Download

[HackintoshVideoTools-0.1.2.dmg](https://github.com/RLuf/hackintosh-video-tools/releases/download/v0.1.2/HackintoshVideoTools-0.1.2.dmg) from the [releases](https://github.com/RLuf/hackintosh-video-tools/releases).

```
SHA-256  f39ec558d7a9139653d2074ee8ebb45b8dee23bb0f07d909a4cec2023947ae34
```

Check it with `shasum -a 256 HackintoshVideoTools-0.1.2.dmg`.

## Install

1. Open the `.dmg`. The disk `Install Hackintosh Video Tools` shows the app and a shortcut to Applications. Drag the app onto Applications.
2. Open the app from Applications or Launchpad. The app is signed ad hoc, without an Apple developer certificate, so macOS refuses it the first time. Either open System Settings > Privacy & Security and press "Open Anyway", or run in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/Hackintosh Video Tools.app"
   ```
3. Press "Run all tests".

![Disk window](screenshots/disk-window.jpg)

The app changes nothing on the system. It reads, draws off screen, opens one test window for five seconds, and writes only inside `~/Documents/HackintoshVideoTools`.

## What is in the dmg

The image mounts as the disk `Install Hackintosh Video Tools`. Its window shows the app, a shortcut to Applications to drag it onto, and one folder with the rest.

| Item | Purpose |
|---|---|
| `Hackintosh Video Tools.app` | the app: checklist, stress, consumption charts, driver inventory, report |
| `Applications` | shortcut to the Applications folder |
| `Read Me and extras/Run in Terminal.command` | the whole checklist and a 60-second stress in a Terminal window |
| `Read Me and extras/CHECKLIST.txt` | the same checklist to print and fill in by hand |
| `Read Me and extras/README.txt`, `LICENSE.txt` | how to open the app, licence |

## Tests

Each test calls the system and verifies what comes back. Each one runs in its own process, so a crash or a hang inside a driver ends that process and becomes the result of the test.

| Test | Call | Verification |
|---|---|---|
| Graphics driver attached | I/O Registry, `IOAccelerator`, `IOPCIDevice` | an accelerator is attached and declares `MetalPluginName` |
| GPU performance counters | `PerformanceStatistics` of the accelerator | utilisation or memory counter present |
| Displays driven by Metal | `CGDirectDisplayCopyCurrentMetalDevice`, `CGDisplayUsesOpenGLAcceleration` | every active display has a Metal device |
| Frames presented on screen | `MTKView` in a window, `addPresentedHandler` | frames with a presented time from the window server, rate against the screen refresh |
| Metal devices | `MTLCopyAllDevices`, `supportsFamily` | default device exists; families, limits and memory budget listed |
| Metal render | shader compiled from source, off-screen draw, `getBytes` | five pixels equal to the expected colour |
| Metal compute | compute kernel over 1,048,576 integers | every value equal to the CPU result |
| Metal benchmark | 90 frames of a 48-iteration fragment shader at 1920x1080 | frames per second, median and p99 frame time |
| Metal Performance Shaders | `MPSImageGaussianBlur` | the edge of a black and white picture comes back blurred |
| MetalFX | `MTLFXSpatialScaler` 640x360 to 1280x720 | output picture keeps the input colour |
| Core Image | `CIContext(mtlDevice:)`, Gaussian blur at 3840x2160 | blurred checkerboard read back, time per render |
| SceneKit | `SCNRenderer(device:)` snapshot | red sphere on black background |
| Hardware decode support | `VTIsHardwareDecodeSupported` for H.264, HEVC, VP9, AV1, JPEG, ProRes | H.264 and HEVC supported |
| Encoder list | `VTCopyVideoEncoderList` | hardware encoders counted |
| H.264 and HEVC hardware encode | `VTCompressionSession` with hardware required, 120 frames 1920x1080 | all frames returned, `UsingHardwareAcceleratedVideoEncoder`, frames per second, software encoder measured beside it |
| H.264 and HEVC hardware decode | `VTDecompressionSession` with hardware required, 90 frames | all frames decoded, `UsingHardwareAcceleratedVideoDecoder`, frames per second, software decoder measured beside it |
| OpenGL | accelerated CGL 3.2 context, framebuffer, `glReadPixels` | pixel equal to the clear colour, renderer name |
| OpenCL | kernel built by the GPU driver over 65,536 integers | every value equal to the CPU result |

## Stress

Four loads, alone or together, from 30 seconds to 1 hour, in a separate process:

- **GPU render**: a fragment shader with 32, 96 or 256 iterations per pixel at 1080p, 1440p or 4K, frame after frame.
- **GPU compute**: a kernel over 4,194,304 floats, run after run.
- **GPU memory**: 64 MiB textures written by the GPU until the chosen size (512 MB to 8 GB), then random pixels read back and compared for as long as the stress runs.
- **Video encode**: H.264 1920x1080 through the hardware encoder; where there is none, through the software encoder, and the report says which.

Errors from command buffers, encoder callbacks and content checks are counted and listed.

## Consumption

Sampled once per second and charted live; saved as `samples.csv`:

- memory: system used, swap, footprint of the stress process, bytes allocated through Metal, memory in use reported by the driver;
- CPU load: all cores, each logical CPU, and the 1, 5 and 15 minute load averages;
- GPU utilisation from the driver counter (`PerformanceStatistics` of the IOAccelerator), and the GPU time of the stress commands as Metal reports it (`gpuStartTime` and `gpuEndTime` of each command buffer);
- GPU memory in use and free, GPU temperature, clock and power from the driver counters;
- CPU and GPU temperature and system power from SMC keys, on machines whose SMC publishes them;
- frames per second of render and encode, compute runs per second;
- power in watts from the battery: voltage times current while on battery, and the system-load telemetry on machines that publish it;
- thermal state.

Every reading names its source. A sensor the machine does not publish, or a driver counter that reads 0 because the driver does not fill it, is shown as "not published" with the reason, never as a number.

## Terminal

```
"/Applications/Hackintosh Video Tools.app/Contents/MacOS/HackintoshVideoTools" --cli --stress 60
"/Applications/Hackintosh Video Tools.app/Contents/MacOS/HackintoshVideoTools" --monitor 30
"/Applications/Hackintosh Video Tools.app/Contents/MacOS/HackintoshVideoTools" --inventory
"/Applications/Hackintosh Video Tools.app/Contents/MacOS/HackintoshVideoTools" --help
```

![Stress and consumption](screenshots/stress-and-consumption.jpg)

## Report

"Save report" writes `report.md`, `report.json` and `samples.csv` to `~/Documents/HackintoshVideoTools`. The terminal mode writes the same report. Attach it when describing what a graphics driver does on a machine.

## Screenshots

The screenshots of the app were taken on macOS 15.8.3 in a virtual machine with the Apple paravirtual GPU. `radeon-610m-supertuxkart-metal.gif` is a screen recording made on the Lenovo 82X5 with the AMD Radeon 610M, macOS 15.8.5.

## Licence

Copyright (C) 2026 Roger Luft. [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).

RECOMMENDATION: To make research, lookups and fast switching between models, programs and agents easier — try building incredible automations with proactive, reactive agents — I use and recommend, as an extension developer and contributor, RAYCAST for Windows/Mac: https://raycast.com/?via=rlufree
