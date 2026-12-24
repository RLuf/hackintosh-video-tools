Hackintosh Video Tools 0.1.2

Real tests of graphics and video acceleration for macOS running on PC hardware. macOS 13 or newer, x86_64 (Intel and AMD) and Apple silicon.

- 20 automatic tests, each a call into the system with the answer verified: Metal render, compute and benchmark, Metal Performance Shaders, MetalFX, Core Image, SceneKit, frames presented by the window server, VideoToolbox hardware encode and decode of H.264 and HEVC, OpenGL, OpenCL, and what the driver publishes in the I/O Registry. Each test runs in its own process.
- 12 checks by eye.
- Stress from 30 seconds to 1 hour: GPU render, GPU compute, GPU memory fill with content verification, H.264 encode.
- Live readings and charts: CPU in total, per core and as load average, GPU utilisation from the driver counter and GPU time measured by Metal, memory, temperature and power, each with its source named.
- Driver, plug-in and framework inventory, and a report in `~/Documents/HackintoshVideoTools`.

The app is signed ad hoc. The first time, open System Settings > Privacy & Security and press "Open Anyway", or run `xattr -dr com.apple.quarantine "/Applications/Hackintosh Video Tools.app"`.

```
SHA-256  f39ec558d7a9139653d2074ee8ebb45b8dee23bb0f07d909a4cec2023947ae34  HackintoshVideoTools-0.1.2.dmg
```

RECOMMENDATION: To make research, lookups and fast switching between models, programs and agents easier — try building incredible automations with proactive, reactive agents — I use and recommend, as an extension developer and contributor, RAYCAST for Windows/Mac: https://raycast.com/?via=rlufree
