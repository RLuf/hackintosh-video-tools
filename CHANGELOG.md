# Changelog

## Documentation (2026-12-24)

- README: figures measured on the AMD Radeon 610M (Lenovo 82X5, macOS 15.8.5) and a screen recording of the same machine running a game through Metal.

## 0.1.2 (2026-12-24)

- Disk image named `Install Hackintosh Video Tools`, with the app, the Applications shortcut and one folder with the documents and the Terminal launcher.
- App icon.
- Consumption panel: CPU in total, per logical CPU and as load average; GPU time of the stress commands measured by Metal; GPU memory in use and free; temperature, clock and power from driver counters and SMC keys, each reading with its source. A sensor counter the driver does not fill is shown as "not published" with the reason.
- `--monitor SECONDS` prints the readings in the terminal.
- 20 automatic tests, 12 checks by eye, four stress loads, driver inventory and report.
