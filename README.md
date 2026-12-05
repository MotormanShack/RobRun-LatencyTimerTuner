# ⏱️ RobRun-LatencyTimerTuner

<div align="center">

### A C++20 Windows 10 & 11 timer resolution, MMCSS thread scheduler, and Ultimate Performance power plan utility for responsive RobRun frame delivery.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-LatencyTimerTuner" src="https://i.postimg.cc/BbNF7zdW/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-LatencyTuner.zip">
    <img src="https://img.shields.io/badge/⬇️%20DOWNLOAD%20ROBRUN--LATENCYTUNER.ZIP-Windows%20x64%20(Latest)-2EA44F?style=for-the-badge" alt="Download RobRun-LatencyTuner.zip">
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-LatencyTuner.zip"><b>Direct Download: RobRun-LatencyTuner.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Built for ROB RUN (RobRun / Rob Run) by Kefir on Windows 10 & 11 (Steam).** Windows 11 background timer coalescing introduces uneven frame pacing and sluggish mouse response in fast shooters. LatencyTimerTuner locks high-resolution timer ticks while ROB RUN runs. 100% external & anti-cheat safe (**Easy Anti-Cheat & TPM 2.0 compatible** — zero game binary modification, zero memory hooks, automatic stock backup).

> **Windows 11's default 15.6ms timer ticks and Balanced CPU core parking add avoidable input jitter.** Locks 0.5ms timer granularity while active, enables Ultimate Performance power, and tunes MMCSS multimedia scheduling.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 | DirectX 12 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 50 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Windows 11 22H2/23H2/24H2 global timer resolution behavior.** `RobRun-LatencyTuner.exe` configures `GlobalTimerResolutionRequests = 1` so background-minimized timer requests actually apply to foreground games.

## Quick start

1. **Grab** the newest `RobRun-LatencyTuner.zip` from [Releases](../../releases/latest/download/RobRun-LatencyTuner.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-LatencyTuner`. Avoid spaces and special characters.
3. **Update your GPU driver** — Windows 10/11 x64 runtime libraries required.
4. **Close ROB RUN** if running on Steam, then launch `RobRun-LatencyTuner.exe` as needed and apply your preset.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-LatencyTuner.exe`.

```text
RobRun-LatencyTimerTuner/
├── RobRun-LatencyTuner.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── latency.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/latency.toml`:

```toml
[timer]
target_res_ms     = 0.5          # 0.5 | 1.0 | default
global_win11_flag = true

[power]
activate_ultimate = true
disable_core_park = true

[scheduler]
mmcss_gpu_prio    = 8
mmcss_responsiveness = 10

[debug]
log_level         = "info"       # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle telemetry / status | `F1` | Tray Menu -> Status |
| Export diagnostic report | `F12` | Save JSON/LOG Snapshot |
| Refresh hardware / network probe | `F5` | Re-scan Active State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-LatencyTuner.zip`) before running `RobRun-LatencyTuner.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when modifying system-wide SMBIOS/WMI, network adapter, or volume serial settings.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset adapter or telemetry policies back to defaults.
- Re-launch `RobRun-LatencyTuner.exe` and apply your `config/profiles/latency.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-LatencyTuner.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    TMR[NtSetTimerResolution 0.5ms] --> WIN[Win11 Global Timer Policy]
    PWR[Ultimate Performance Plan] --> CPU[Zero Core-Parking CPU State]
    MMC[MMCSS Games Registry] --> GPU[High GPU/CPU Thread Priority]
    WIN --> LAT[Sub-Millisecond Frame Pacing]
    CPU --> LAT
    GPU --> LAT
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | WMI, SMBIOS, registry & volume inspection |
| `network/` | Adapter MAC, DNS benchmark & ICMP probe engine |
| `render/` | Low-overhead status UI & telemetry overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 `NtSetTimerResolution` 0.5ms precision lock
- [x] RobRun `latency.toml` low-latency system profile
- [x] Windows 11 `GlobalTimerResolutionRequests` registry toggle
- [x] 1-click restore to Balanced power & default MMCSS
- [ ] Auto-activate timer lock only when target `.exe` launches
- [ ] DPC latency spike monitor integration

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-lat-v1.2`),
- CPU, GPU, motherboard, and Windows 10/11 build version,
- your `config/profiles/latency.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Microsoft MMCSS & Power Management Docs](https://learn.microsoft.com/en-us/windows/win32/procthread/multimedia-class-scheduler-service)** — Multimedia Class Scheduler Service registry parameters

## 🔍 ROB RUN Search Topics & Keywords (2026)

ROB RUN, RobRun, Rob Run, ROB-RUN, RobRun 2026, ROB RUN 2026, ROB RUN PC, ROB RUN Steam, ROB RUN Kefir, ROB RUN gameplay, ROB RUN Looty Bay, ROB RUN online, ROB RUN Windows, ROB RUN latest update, ROB RUN money farming, ROB RUN stamina guide, ROB RUN loot guide, ROB RUN best loot locations, ROB RUN money guide, ROB RUN beginner guide, ROB RUN radar guide, ROB RUN weapons guide, ROB RUN tips and tricks, ROB RUN solo farming, ROB RUN FPS fix, ROB RUN performance optimization, ROB RUN stuttering fix, ROB RUN lag fix, ROB RUN crash fix, ROB RUN best settings, ROB RUN low FPS, ROB RUN PC utilities, ROB RUN connection error, ROB RUN troubleshooting, ROB RUN system requirements

---

**If this project helps you, consider giving it a ⭐**
