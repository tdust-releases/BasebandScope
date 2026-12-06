<p align="center">
  <img width="256" height="256" alt="image" src="https://github.com/user-attachments/assets/268145e2-4bc2-4366-ad2a-9b6f08dc1ef3" />

</p>

<h1 align="center">BasebandScope</h1>

<p align="center">
  Find, tune and analyse satellite carriers that do not carry an MPEG transport stream.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-blue" alt="Windows 10 | 11 x64">
  <img src="https://img.shields.io/badge/.NET-10-512BD4" alt=".NET 10">
</p>

BasebandScope is a Windows app and command-line tool for DVB-S2/S2X carriers whose payload is not an ordinary
transport stream: **GSE**, **GSE-HEM**, **generic packetized and continuous streams**, and **TS that the demodulator
only hands over inside BBFrames** (multistream carriers, SYNC 0xBB hubs). It blind-scans a band so those carriers stand
out, tunes one, captures its BBFrames live and tells you what is inside: per stream, per protocol, per second.

- Hardware access is through StreamDriver.
- All BBFrame, GSE and TS decoding is done by TransportScope's
  `Formats.Baseband` module; BasebandScope has no BBHEADER or GSE parser of its own.

<img width="2228" height="1354" alt="image" src="https://github.com/user-attachments/assets/ecc4da35-c4c6-4e8e-8d95-c56c643966a3" />


## Features

- **Blind scan** a band, with non-TS carriers highlighted and the likely reason when a carrier did not lock. Every
  scan is saved and can be reloaded.
- **Tune and verify**: wait for a qualified lock and show what was actually locked, field by field. PLS scrambling
  codes (`--pls gold:N`) are supported where the tuner advertises them.
- **Live BBFrame capture** on all input streams (ISIs) at once, with frame, PDU, CRC and data-rate snapshots every
  second, and a per-second chart for the carrier and every stream.
- **Payload verdicts** for every stream: GSE, TS, TS-sized packets, IP in an unknown framing, operator packets at
  SYNCD, encrypted or compressed data, filler, or unknown, with any hidden packet period.
- **GSE analysis**: vendor framing variants, protocol types and PDU sizes, label census (roughly, terminals
  addressed), IPv4/IPv6 flows and multicast groups.
- **IP in transport streams**: MPE and ULE on declared and undeclared PIDs, and T2-MI (every PLP, composite
  streams, PIDs no PMT names).
- **BBHEADER forensics**: MATYPE checks, frame counters in MATYPE-2 or SYNC, MODCODs inferred from DFL and checked
  against the tuner's MODCOD list, capacity used, constellation and MER.
- **Export**: `.nbb` recordings (replayable through the same analysis), PCAPNG for Wireshark, TS per stream,
  UDP forwarding (watch multicast IPTV carried in GSE with VLC), and JSON, CSV and self-contained HTML reports.
- **Batch analysis** of a folder of captures, in the CLI or the app's Recordings tab.
- **DiSEqC 1.2 positioner** control.
- **Simulated tuner** (`--sim`) whose carriers exercise every analysis, so everything can be tried without a dish.

## Supported hardware

BBFrames, and so payload analysis, need a tuner that can deliver them. Every feature is gated by what the tuner
reports at run time.

| Tuner | Blind scan | BBFrame capture |
|---|---|---|
| TBS 6903x | yes | yes |
| TBS 5927SE | yes | yes, with StreamDriver 0.1.26 and `Tbs5927seDirectLock=2` (clean at 15 MS/s, not at 32.7 MS/s) |
| Other StreamDriver tuners | yes | no: scan and tune only |

Without a tuner, `--fake` and `--sim` run the app and CLI, and `analyse` reads captures made elsewhere
(StreamDriver pseudo-TS on PID 0x010E/0x0118, 0xB8 frame streams, `.nbb` recordings and plain TS files).

## Install

Download `BasebandScope-VERSION-setup.exe` from the [latest release](../../releases/latest).
It installs the app, the `bbscope` command, StreamDriver 0.1.26 and its `StreamDriver.ini` for 64-bit Windows 10 or 11.
The .NET runtime is included.

It installs for the current user in `%LOCALAPPDATA%\Programs\BasebandScope` by default, so `StreamDriver.ini` can be
edited without administrator rights (Start menu › Edit StreamDriver.ini); "Install for all users" uses Program Files.
Upgrading or uninstalling keeps an edited `StreamDriver.ini`.

## Quick start

Try it with no hardware:

```powershell
bbscope scan --from 11700 --to 12400 --pol hv --sim
bbscope capture --freq 11790 --sr 15000 --pol v --seconds 10 --sim
```

On a real tuner (frequencies in MHz, symbol rates in ksym/s):

```powershell
bbscope list
bbscope scan --dev 1 --from 11700 --to 12200 --pol hv
bbscope capture --dev 1 --freq 11774.932 --sr 5450 --pol v --seconds 60 --out gse.nbb --html gse.html
bbscope analyse gse.nbb --pcap gse.pcapng --pcap-all
bbscope analyse --batch D:\captures --csv captures.csv
```

> Tuning sets LNB voltage and tone, so use only carriers you know are on the dish.

`bbscope --help` describes every option. Exit codes: 0 success, 1 the operation failed, 2 tuned but no qualified
lock, 3 locked but no BBFrames within 5 s, 64 bad usage.

In the app: open a tuner, blind-scan a range, select a carrier and Tune, then Start capture. Tick Record .nbb, PCAPNG
or TS first to write them; with no file name they go to `Documents\BasebandScope`, named after the carrier and time.
`BasebandScope.exe --sim` (or `--fake`) runs it without hardware.

The [usage reference](docs/usage.md) covers every option and what each line of the analysis means.

## The simulated tuner

`--sim` (in `bbscope` and the app) replaces StreamDriver with a tuner whose carriers are built to the specs they
imitate, so TransportScope reads them as it would real ones.

| Carrier | What it carries | What it shows |
|---|---|---|
| 11750 V 10000 | GSE, ISIs 1 and 2, ACM, one frame in 150 dropped | labels, fragments, IPv4 and IPv6 flows, sequence gaps |
| 11775 V 5450 | GSE with the length including the header and a CRC-32 trailer | vendor GSE variant detection |
| 11790 V 15000 | TS in BBFrames, ISIs 3, 4 and 5 | MPE, ULE, MPE on an undeclared PID, T2-MI PLPs and composite streams (`--plp 0,1`, `--t2mi-pid 0x1001 --t2mi-stream 0,1`) |
| 11845 V 6250 | generic streams | SYNCD operator packets, SYNC 0xBB packets, random bytes |
| 12133 V 4363 | GSE with a MATYPE-2 frame counter | counter stream detection |
| 12000 H 27500 | DVB-S: no BBFrames, MPE in StreamDriver's TS | the TS-only capture path and `--ts-out` |
| 12200 H 8000 | GSE scrambled with PLS gold 1234 | locks only with `--pls gold:1234` |
| 12300 H 1000 | C/N -4 dB | seen by the scan, never locked, with a lock note |

Frames arrive at about 100 a second (the Windows timer), far fewer than on a real carrier.

## Building from source

Needs the .NET 10 SDK and TransportScope 1.235.0, either as a checkout beside this one (`..\TransportScope`) or as
its package from the GitHub Packages feed in `nuget.config`. For tuners, the build copies `StreamDriver.dll` and
`StreamDriver.ini` from a sibling `..\SatDriver` SDK.

```powershell
dotnet test BasebandScope.slnx
dotnet run --project src\BasebandScope.App -- --sim
dotnet run --project src\BasebandScope.Cli -- analyse capture.ts
```

CI builds in Release and runs every test on `windows-latest` with no tuner or StreamDriver. See
[docs/building.md](docs/building.md) for version requirements, package feed access, StreamDriver settings and the
installer build.

## Project layout

| Path | What it is |
|---|---|
| `src/BasebandScope.Core` | capture analysis, payload classification, exports and reports |
| `src/BasebandScope.StreamDriver` | StreamDriver interop, tuner control, BBFrame capture, fake tuner |
| `src/BasebandScope.Cli` | the `bbscope` command |
| `src/BasebandScope.App` | the WPF app |
| `tests/` | unit tests for each project |
| `installer/`, `scripts/` | Inno Setup installer and its build script |

## Documentation

- [Usage reference](docs/usage.md): every command, option and analysis line.
- [Status by milestone](docs/status.md): what is built and what has been checked on real hardware.
- [Building](docs/building.md): requirements, build, CI and installer.
- [BasebandScope_Plan.md](BasebandScope_Plan.md): the plan, scope and decisions.

## Third-party components

The installer includes StreamDriver (GPL-2.0), TransportScope and the .NET runtime (MIT); see
[installer/THIRD-PARTY-NOTICES.txt](installer/THIRD-PARTY-NOTICES.txt).
