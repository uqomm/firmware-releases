# Released versions

The manifests in this repository name only the **latest** version of each product, because that is
what uqomm Config and the test bench compare against. This file lists every released version and
which versions go together. It is not read by any app; `_config.yml` keeps it out of the site.

A version is released when it is in this repository's manifests. Before that it is a deliverable:
the folder in Drive (`Software/01-Proyectos/<product>/Entregables`) is how it is shared for testing,
and only after the test passes is it signed here. The commit is the one the device reports. There
is no VLAD25 1.7: the work after the 1.6 line is unreleased, and its builds report 0.0.0 and their
commit.

**Where the files are.** Since 23-Dec-2026 the released files of every product live in the shared
drive «Versiones liberadas», folder `05-Liberados`, one subfolder per product. The internal page
`http://192.168.60.101:18090/` (office network only) shows, per product, the current version, what
changed, which file to use and the earlier versions; it is generated from the records in
`sw-documentation` (`docs/proyectos/versiones-liberadas/registros/`) and refuses to build when a
record disagrees with a manifest of this repository. This file and that page must say the same:
a release updates both. Not on the page yet: Rutherford and the Remote Diagnostic server.

**VLAD25 1.6.3 is in the manifests since 23-Dec-2026** (`vlad25`, `vlad-25` and `vlad-25.1`). Before
that, no VLAD25 version was in them from 02-Dec-2026: the 1.6.0 had been signed without being
released, so uqomm Config 1.0.1 offered it and the test bench installed it. uqomm Config 1.0.3 does
not read the manifests; 1.0.2 and earlier do, and show a notice.

**`banco/` is gone.** It held the 1.6.2 for the test bench only, while it was under test. The bench
reads the public folders, and installs a version only when its image is also in the cloud.

## Versions that go together

| Date | VLAD25 firmware | uqomm Suite | Gateway 2LoRa VHF firmware | What it is for |
| --- | --- | --- | --- | --- |
| 01-Dec-2026 | **1.1.1** (`d6dc48a`) | **2.12.1** | **1.2.1** (`a2831ab`) | Units in the field that stay on the 1.1 line and need the diagnostic link outside 148–157 / 164–180 MHz (for example 158 MHz downlink). Suite and VLAD25 tested together on a board; the link over LoRa to the gateway not tested yet |
| 23-Sep-2026 | 1.1.0 (`5aa64a4`) | 2.7.0 | field firmware before 1.2.0 | First delivery to operations |

## Diagnostic link band (VLAD25 TUNNEL radio)

| | Downlink | Uplink |
| --- | --- | --- |
| VLAD25 1.1.0, 1.6.0, 1.6.1 | 148–157 MHz | 164–180 MHz |
| VLAD25 1.1.1, 1.6.2, 1.6.3 | 145–160 MHz | 164–185 MHz |
| Gateway 2LoRa VHF 1.2.0 and later | 145–160 MHz | 170–185 MHz |
| uqomm Suite 2.12.1, uqomm Config 1.0.2 | 145–160 MHz | 164–185 MHz |

**A 1.1.1 unit configured outside 148–157 / 164–180 MHz goes only to 1.6.2 or later**, not to
1.6.0 or 1.6.1. At boot those versions find the stored frequency out of their band and replace it
with the default, without an error, and the unit loses its link to the gateway. Measured on
01-Dec-2026: a 1.1.1 unit at 158 MHz downlink updated to 1.6.1 came back at 149.5 MHz; updated to
1.6.2 it kept 158 MHz.

## VLAD25 firmware (`fw-vlad`, tags `vlad25-v*`)

| Version | Date | Commit | Note |
| --- | --- | --- | --- |
| 1.6.3 | 21-Dec-2026 | `9ee51fb` | **In the manifests**, released 23-Dec-2026. 1.6.2 with one fix: health no longer reports the LoRa radios absent when their read fails. Branch `release/1.6.x`. Report DVT-2026-0003-VLAD25 |
| 1.6.2 | 01-Dec-2026 | `506b4de` | 1.6.1 with the TUNNEL band of 1.1.1. Branch `release/1.6.x`. Tested (DVT), never released: replaced by 1.6.3. Link over LoRa tested against gateway 1.2.1 on 02-Dec-2026 |
| 1.1.1 | 01-Dec-2026 | `d6dc48a` | 1.1.0 with the wider TUNNEL band. Branch `release/1.1.x` |
| 1.6.1 | 25-Nov-2026 | `3414f40` | 1.6.0 with REVERSE/CONVENCIONAL driven by DAC. Branch `release/1.6.x`. Not to be used: replaced by 1.6.2 |
| 1.6.0 | 29-Oct-2026 | `742aa66` | Not released. In the manifests from 05-Nov to 02-Dec-2026 by mistake |
| 1.5.0 | 09-Oct-2026 | `cef3d89` | Also tagged `vlad25-v1.5.0-ops3` |
| 1.4.0 | 09-Oct-2026 | `9ed619d` | |
| 1.3.1 | 08-Oct-2026 | `8e0fba9` | |
| 1.3.0 | 07-Oct-2026 | `6564283` | |
| 1.2.6 | 06-Oct-2026 | `081ea86` | |
| 1.2.5 | 06-Oct-2026 | `20ea962` | |
| 1.2.4 | 24-Sep-2026 | `072bd76` | |
| 1.1.0 | 23-Sep-2026 | `5aa64a4` | Tag `vlad25-v1.1.0-ops1` |

## Gateway 2LoRa VHF firmware (`fw-gateway2lora`, tags `gateway-v*-vhf`)

Same board as the older Gateway 2LoRa firmware (project `gateway-2lora`, 1.0 to 3.0.0, archived on
21-Aug-2026). The numbering restarted with this firmware: **1.2.1 is newer than 3.0.0 and replaces
it**. The internal page shows both as one product, the 3.0.0 line as its previous line. Open for
I+D (January 2027): number the next release 4.0.0 so one board has one ascending line. 1.2.1 is not
renamed: the device reports its version.

| Version | Date | Commit | Note |
| --- | --- | --- | --- |
| 1.2.1 | 25-Nov-2026 | `a2831ab` | In the `gateway-vhf` manifest. RX restart counter fix |
| 1.2.0 | 25-Nov-2026 | `1a1884e` | |

## Gateway CC firmware (`fw-gateway2lora`, tags `gateway-becker-v*`)

The full image (bootloader + app) for a new board is in Drive, Releases › `gateway-becker-v<version>`.

| Version | Date | Commit | Note |
| --- | --- | --- | --- |
| 1.5.1 | 07-Dec-2026 | `71e4423` | In `gatewaycc-1.0` since 17-Dec-2026. Pilot power set from the web survives a restart |

## Remote Diagnostic server (`sw-diagnosticoremoto`, tags `v*`)

Docker images on the site's server, not published here. Each major version is its own line.

| Version | Date | Commit | Note |
| --- | --- | --- | --- |
| 5.1.0 | 15-Dec-2026 | `7e17b89a` | **Stable**, branch `main`. Close of the Becker Varis compatibility project: its DVT ran with Gateway CC 1.5.1 (`fw-gateway2lora`, `docs/spec/compatibilidad-dvt-informe.md`) |
| 4.4.4 | 11-Dec-2026 | `e0e986d2` | Latest of the v4 line, branch `release/v4.x.x` |
| 3.3.0 | 11-Dec-2026 | `cdde1e45` | Latest of the v3 line, branch `release/v3` |

## uqomm Suite (`sw-vlad-dac-tools`, tags `v*`)

Windows only, not published here.

| Version | Date | Note |
| --- | --- | --- |
| 2.12.1 | 01-Dec-2026 | 2.12.0 with the VLAD25 TUNNEL band of firmware 1.1.1 |
| 2.12.0 | 25-Nov-2026 | Gateway 2LoRa tab for gateway firmware 1.2.0 |
| 2.11.0 | 02-Nov-2026 | |
| 2.10.0 | 19-Oct-2026 | |
| 2.9.0 | 05-Oct-2026 | |
| 2.8.0 | 24-Sep-2026 | |
| 2.7.1 | 24-Sep-2026 | |
| 2.7.0 | 23-Sep-2026 | Delivered with VLAD25 1.1.0 |

## uqomm Config (`sw-vlad-dac-tools/config-cliente`, tags `config-v*`)

Windows (Microsoft Store) and Android. Not published here.

| Version | Date | Note |
| --- | --- | --- |
| 1.0.3 | 07-Dec-2026 | Current (`f721548`). Writes the diagnostic uplink from 170 MHz (was 164) and retries once a save the device answers as not saved. Does not read the manifests and does not offer the update to VLAD25 1.6.3: use uqomm Suite |
| 1.0.2 | 02-Dec-2026 | 1.0.1 with the VLAD25 TUNNEL band of firmware 1.1.1. Built, not sent to the Store yet |
| 1.0.1 | 19-Nov-2026 | First version sent to the Microsoft Store |

## Rutherford (`fw-rutherford`)

| Version | Commit | Note |
| --- | --- | --- |
| 0.3.0 | `3e8f311` | In the `rutherford` manifest. Without the external DHT22 of 0.2.2 (PF4 is the BMP280's I2C) |
| 0.2.0 | `b6feb57` | Replaced by 0.3.0 |

## Firmware migrated from the file server (23-Dec-2026)

Until 23-Dec-2026 the official images of these products were in the file server's
`Comun/Firmware/stable`. They are now in `05-Liberados` with standard names. None has a manifest
here: no app reads one for them, and no test report exists for any of these versions. The commit
column says how the image was tied to the source: **measured** (the released file is in the
repository, or matches it), **probable** (a tag with that version and date exists; the image does
not report its own version) or **none** (no commit could be tied to the image).

| Product | Version | Built | Repository | Tag | Commit | Note |
| --- | --- | --- | --- | --- | --- | --- |
| Head End | 1.4.8 | 13-Jul-2026 | `fw-headend` | `v1.4.8` | `11eac76`, measured | Built for rev4.2 boards. Eight images: the base and seven variants that shift the displayed TX power reading (−3 to +3 dB); the base is identical to the −2 dB one. Whether it applies to other board revisions is not established. A 1.4.9 exists on a branch, not tested on a board |
| Gateway 1LoRa | 2.6.2 | 14-Apr-2026 | `fw-gateway1Lora` | `v2.6.2` | `19376ef`, probable | Reports «2.0.0» at boot |
| Gateway 2LoRa, previous line of Gateway 2LoRa VHF | 3.0.0 | 07-Apr-2026 | `fw-gateway2lora` | `v3.0.0`, `v3.0.0-singleUart` | `d71e8e60`, probable | Two images by wiring (two UARTs or one). Replaced by Gateway 2LoRa VHF 1.2.1, above. A tag `v3.0.1-singleUart` exists and was never in the official folder: open question for I+D |
| Gateway 2LoRa SmartRing | 1.1.1 | 20-Apr-2026 | `fw-gateway2lora` | `v1.1.1-smartring` | `18bb3fe9`, probable | `.elf` only. Has no command to report its version |
| SmartRing receptor | 1.1.0 | 17-Apr-2026 | `fw-smartring` | — | none | The repository holds nothing after Nov-2025: the source of 1.1.0 is not in it |
| SmartRing transmisor | 1.1.0 | 17-Apr-2026 | `fw-smartring` | — | none | Same as the receptor |
| Remote diagnostic board (blutu) | 2.17.3 | 07-Jan-2026 | `fw-diagnostico-remoto-vlad` | `v2.17.3` | `ead85a4`, probable | A 2.18.0 for UHF (09-Sep-2026) was delivered apart and is not in the official folder |
| VLAD (older line, not VLAD25) | 1.3.3 | 12-Jun-2026 | `fw-vlad` (`vlad_vhf`) | `v1.3.3` | `13a0ec5`, probable | `.elf` only |
| Hard reset | 0.1.0 | 11-Mar-2026 | `fw-hardReset` | `v0.1.0` | `8082ba2`, probable | `.elf` only. USB power-cut controller of the bench |
| ULAD | 2024.1.19 (date) | 19-Jan-2024 | `fw-ulad` | — | none | The image does not say which board it is for: confirm with I+D before loading it on a Rev 24.1 board. Tags 2.2.5 to 2.4.0 exist in the repository and were never in the official folder |
| RDSS slave | 2024.6.11 (date) | 11-Jun-2024 | `fw-diagnostico-remoto-vlad` | — | `a8680f4`, measured | Predecessor of the blutu board. The server copy has CRLF line endings, so its sha256 differs from the repository's |
| DRS tone generator | 2023.2.7 (date) | 07-Feb-2023 | — | — | none | No source found in any repository; the board it is for is not known |
