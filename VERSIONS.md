# Released versions

The manifests in this repository name only the **latest** version of each product, because that is
what uqomm Config and the test bench compare against. This file lists every released version and
which versions go together. It is not read by any app; `_config.yml` keeps it out of the site.

A version is released when it is in this repository's manifests. Before that it is a deliverable:
the folder in Drive (`Software/01-Proyectos/<product>/Entregables`) is how it is shared for testing,
and only after the test passes is it signed here. The commit is the one the device reports. There
is no VLAD25 1.7: the work after the 1.6 line is unreleased, and its builds report 0.0.0 and their
commit.

**No VLAD25 version is in the manifests since 02-Dec-2026.** The 1.6.0 had been signed into them
without being released, so uqomm Config 1.0.1 offered it and the test bench installed it. The
`vlad25`, `vlad-25` and `vlad-25.1` folders come back with the first version that passes its test
(1.6.2, under test). Until then Config shows no update. A Config that already downloaded the 1.6.0
list keeps showing it from its own copy: removing the folders cannot reach it.

**The test bench installs 1.6.2 from `banco/` while Germán tests it.** `banco/vlad-25` and
`banco/vlad-25.1` hold the same signed manifests Config would read, in a folder Config never opens.
Only the `.202` reads it, because its `FIRMWARE_MANIFEST_BASES` lists `banco/` first. When 1.6.2 is
released, its manifests go to the usual folders, `banco/` is deleted and the bench goes back to the
public bases.

## Versions that go together

| Date | VLAD25 firmware | uqomm Suite | Gateway 2LoRa VHF firmware | What it is for |
| --- | --- | --- | --- | --- |
| 01-Dec-2026 | **1.1.1** (`d6dc48a`) | **2.12.1** | **1.2.1** (`a2831ab`) | Units in the field that stay on the 1.1 line and need the diagnostic link outside 148–157 / 164–180 MHz (for example 158 MHz downlink). Suite and VLAD25 tested together on a board; the link over LoRa to the gateway not tested yet |
| 23-Sep-2026 | 1.1.0 (`5aa64a4`) | 2.7.0 | field firmware before 1.2.0 | First delivery to operations |

## Diagnostic link band (VLAD25 TUNNEL radio)

| | Downlink | Uplink |
| --- | --- | --- |
| VLAD25 1.1.0, 1.6.0, 1.6.1 | 148–157 MHz | 164–180 MHz |
| VLAD25 1.1.1, 1.6.2 | 145–160 MHz | 164–185 MHz |
| Gateway 2LoRa VHF 1.2.0 and later | 145–160 MHz | 170–185 MHz |
| uqomm Suite 2.12.1, uqomm Config 1.0.2 | 145–160 MHz | 164–185 MHz |
| uqomm Config 1.0.3 | 145–160 MHz | 170–185 MHz (a unit already at 164–169.99 MHz keeps it and can change its ID, but that radio is edited only from 170 MHz up) |

**A 1.1.1 unit configured outside 148–157 / 164–180 MHz goes only to 1.6.2**, not to 1.6.0 or
1.6.1. At boot those versions find the stored frequency out of their band and replace it with the
default, without an error, and the unit loses its link to the gateway. Measured on 01-Dec-2026: a
1.1.1 unit at 158 MHz downlink updated to 1.6.1 came back at 149.5 MHz; updated to 1.6.2 it kept
158 MHz.

## VLAD25 firmware (`fw-vlad`, tags `vlad25-v*`)

| Version | Date | Commit | Note |
| --- | --- | --- | --- |
| 1.6.2 | 01-Dec-2026 | `506b4de` | 1.6.1 with the TUNNEL band of 1.1.1. Branch `release/1.6.x`. Deliverable under test (Germán), not in the manifests yet; signed in `banco/` for the test bench only. Link over LoRa tested against gateway 1.2.1 on 02-Dec-2026 |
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

| Version | Date | Commit | Note |
| --- | --- | --- | --- |
| 1.2.1 | 25-Nov-2026 | `a2831ab` | In the `gateway-vhf` manifest. RX restart counter fix |
| 1.2.0 | 25-Nov-2026 | `1a1884e` | |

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
| 1.0.3 | 07-Dec-2026 | Uplink from 170 MHz, as the filter and `fw-common` VhfBands; no firmware update notice. Windows `.exe` built 15-Dec-2026 for delivery in Drive (Entregables); not sent to the Store |
| 1.0.2 | 02-Dec-2026 | 1.0.1 with the VLAD25 TUNNEL band of firmware 1.1.1. Built, not sent to the Store yet |
| 1.0.1 | 19-Nov-2026 | First version sent to the Microsoft Store |

## Rutherford (`fw-rutherford`)

| Version | Commit | Note |
| --- | --- | --- |
| 0.2.0 | `b6feb57` | In the `rutherford` manifest |
