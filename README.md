# Awesome openpilot [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

![Awesome openpilot](assets/banner.png)

[![Entries](https://img.shields.io/badge/entries-187-blue)](#contents) [![Last updated](https://img.shields.io/badge/last_updated-2026--12--29-brightgreen)](https://github.com/hypery11/awesome-openpilot/commits/main/) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE) [![Link check](https://github.com/hypery11/awesome-openpilot/actions/workflows/links.yml/badge.svg)](https://github.com/hypery11/awesome-openpilot/actions/workflows/links.yml)

English | [繁體中文](README.zh-TW.md)

> A curated map of the openpilot ecosystem: forks, car ports, CAN/DBC tools, hardware, data tools, models and docs.

**Status:** Curated 2026-10. Contributions welcome.

**Disclaimer:** openpilot and its forks are **driver assistance (Level 2)**, not self-driving. You must stay attentive with hands ready at all times. Installing or modifying it is your own responsibility; follow your local laws and regulations. Forks listed here are not endorsed by comma.ai or by this list.

---

## 📌 Pinned

From the maintainer of this list.

- **[openpilot-gta6](https://github.com/hypery11/openpilot-gta6)** — openpilot drives Grand Theft Auto VI from the video alone: a PS5 Remote Play stream on an Apple-silicon Mac is re-projected into a virtual windshield camera, and openpilot's steering and speed commands become controller input. No mods, no game files, no memory reading; story mode only (Python, AGPL-3.0). By the maintainer of this list.

---

## Start here

The projects people actually share. Everything below is the map around them, not a product catalog.

- **[sunnypilot](https://github.com/sunnypilot/sunnypilot)** — Open-source driver assistance fork of openpilot with extra features and car support.
- **[FrogPilot](https://github.com/FrogAi/FrogPilot)** — Highly customizable, community-driven openpilot fork.
- **[dragonpilot](https://github.com/dragonpilot/dragonpilot)** — Long-running openpilot-based driver assistance fork.
- **[openpilot-cabana](https://github.com/deanlee/openpilot-cabana)** — Standalone CAN / CAN FD analyzer for reverse engineering, from the Cabana lineage.
- **[Openpilot-Deepdive](https://github.com/OpenDriveLab/Openpilot-Deepdive)** — Research deep dive into how openpilot's driving model works.

---

## New this week

Added between 2026-12-23 and 2026-12-29 (derived from git history).

- **[BogPilot](https://github.com/BogPilot/openpilot)** — Independent openpilot 0.11.2 fork (alpha) for legacy Tesla Model S and Model X: Autopilot 1, Pre-Autopilot Model S and Autopilot 2 / 2.5 (beta) on the comma 3X and comma 4, with elements from FrogPilot, Tinkla, NotAutopilot and Jetlink. _(Forks & distributions)_
- **[openpilot for Rivian (evpilotgo)](https://github.com/evpilotgo/openpilot)** — sunnypilot-based openpilot fork (Python, MIT) for the Rivian R1T and R1S, with angle steering, Enhanced MADS and speed limit following; the README is still the stock sunnypilot one, so check the repo description and commits for the Rivian work. _(Forks & distributions)_
- **[openpilot steering on the 2022+ Tundra (SecOC)](https://github.com/davispitts/openpilot-tundra-secoc)** — Write-up and tools (Python, MIT) for patching the SecOC-protected steering rack of a 2022+ Toyota Tundra so it accepts openpilot steering; the author reports a first drive on 2026-12-19, lateral only. Toyota firmware and keys are not included, and the README warns that a mistake can leave the rack without power assist. _(Hardware & ports)_
- **[openpilot on the ARCFOX Kaola S (2024)](https://github.com/meichuanxiang/kaola-s-openpilot)** — Experimental CarrotPilot V9 port (MIT, docs in Chinese) that runs on a laptop with USB cameras and a CAN board: code, firmware patches, wiring, calibration and a step-by-step guide. Steers while the stock ACC keeps handling following; tested on one car, with no driver monitoring. _(Hardware & ports)_
- **[RAV4 follow-distance button fix](https://github.com/S3hlat/Rav4-ICE-2025-follow-distance-button)** — Root-cause analysis and device-side patch (with Python scan scripts) that makes the steering-wheel follow-distance button select openpilot's longitudinal personality (relaxed / standard / aggressive) on a 2025 Toyota RAV4 (ICE) running sunnypilot, based on a scan of 658 rlog segments. _(Hardware & ports)_
- **[Ram 1500 longitudinal alpha](https://github.com/ramdt-openpilot/openpilot)** — Untested public alpha branch based on sunnypilot (MIT) adding openpilot gas and brake (longitudinal) control for the Ram 1500 (DT, 2019-24), plus the 2018-20 Camry with a CAN filter; read its ALPHA.md before installing. _(Hardware & ports)_
- **[rlogscan](https://github.com/mlouielu/rlogscan)** — Command-line tool and Python library (BSD-3-Clause-Clear) that reads openpilot rlogs at scale: CAN decoded through the car's own DBC or bits you define, and any openpilot message by name, over your own routes or commaCarSegments. _(CAN, DBC & data tools)_
- **[openpilot-308-peugeot](https://github.com/pickle-dev-fr/openpilot-308-peugeot)** — Read-only reverse engineering of the windscreen camera's CAN connection on a 2019 Peugeot 308 II (T9, manual gearbox), as groundwork for a future port: connector pinout, measurements and a KiCad schematic for a passive listen-only tap. Not a working port. _(CAN, DBC & data tools)_
- **[RAV4 ARS510 radar findings](https://github.com/S3hlat/rav4-ars510-radar-findings)** — Working notes, scan scripts (Python) and evidence from checking community ARS510 radar research against a 2025 Toyota RAV4 running sunnypilot, including a replay of the related opendbc pull request. _(CAN, DBC & data tools)_

<details>
<summary>13 more added this week</summary>

- **[2018 Honda Odyssey CAN map](https://github.com/Swieter/honda-odyssey-2018-can)** — CAN map for the US 2018 Honda Odyssey (Python, MIT) as DBC, JSON and CSV with a definition, value list and status per signal, built from about 20 hours of comma four recordings: 78 powertrain-bus messages with 259 signals, plus the radar bus. _(CAN, DBC & data tools)_
- **[comma-telemetry](https://github.com/JBassett/comma-telemetry)** — Sends vehicle and openpilot data from a comma device to Home Assistant (Python, MIT) by reading what the car already broadcasts on CAN, with no OBD dongle or openpilot fork: location, openpilot state, drive statistics and device health, plus battery and charging data where a vehicle profile exists (Ford F-150 Lightning); optional A Better Routeplanner export. _(Dashcam, UI & companions)_
- **[StarPilot for Home Assistant](https://github.com/natehuby76/starpilot-home-assistant)** — Home Assistant integration (MIT, HACS) for a comma running StarPilot with Galaxy: arrival automations for heat and lights, a garage prompt that only acts on a tap, parked location, drive summaries, device and battery alerts, and optional drive log copies. _(Dashcam, UI & companions)_
- **[C3 Mirror](https://github.com/yuzucheng/C3Mirror)** — Android and iOS apps plus a device-side service (MIT, docs in Chinese) that mirror the comma three's openpilot screen over the local network, with touch control on compatible forks. There is no pairing or password, so use it only on a network you control. _(Dashcam, UI & companions)_
- **[HUD Lab](https://github.com/greinermachine/hud-lab)** — Browser demo (JavaScript) that draws openpilot's predicted path as a windshield HUD in three styles (ribbon, time dots and a 3-second preview), using recorded drive data; it never accesses your camera. _(Dashcam, UI & companions)_
- **[openpilot in-car dashboard](https://github.com/Swieter/openpilot-in-car-dashboard)** — Local in-car dashboard (HTML, MIT) that runs on the comma device and shows live openpilot driving data on an iPad or iPhone over the comma's Wi-Fi, or replays recorded drives on a computer; no cloud or account. Built for a 2018 Honda Odyssey; the Honda-specific parts only fit that van and close relatives. _(Dashcam, UI & companions)_
- **[unchained](https://github.com/pfeiferj/unchained)** — One-way backup of comma device recordings to your own computer (Go, MIT): the same client runs on both ends and sends files directly over encrypted WebRTC, and deletions never propagate. _(Self-hosted backends & installers)_
- **[DP Installer](https://github.com/herizon1054/Dpinstaller)** — Android app (Kotlin, MIT) that installs openpilot or a fork on a comma 3, 3X or 4 from a phone over USB ADB, without a computer; it can flash the AGNOS version a branch needs after you confirm, and restore the previous install. _(Self-hosted backends & installers)_
- **[BogPilot self-hosted installer](https://github.com/BogPilot/self-hosted-installer)** — Builds and serves your own comma custom-software installer site (Python standard library, MIT) for any GitHub owner, repository name and branch, working around installer.comma.ai only cloning repositories named `openpilot`; from the BogPilot project. _(Self-hosted backends & installers)_
- **[Driving model scoreboard](https://github.com/M-Gilly/driving-model-scoreboard)** — Web page ranking openpilot / sunnypilot driving models from Ford owners' reviews in the BluePilot Discord (Nov 1 – Dec 22, 2026), weighted towards recent reviews and filterable by vehicle type and model size; no license file. _(Models, training & research)_
- **[AutoVision](https://github.com/mehdiacho/AutoVision)** — Shadow-mode vision pipeline (Python, MIT) that runs openpilot's `driving_supercombo.onnx` alongside YOLO26s object tracking on a PC GPU, fed by an Android phone camera or the MetaDrive simulator; advisory only, with no control of a real car. _(Models, training & research)_
- **[openpilot_autoware](https://github.com/Max-Bin/openpilot_autoware)** — Runs openpilot's end-to-end driving model (Scarab or Springbok from openpilot 1.0) as a ROS 2 node on an Autoware vehicle: one front camera in, a planned trajectory out, no comma device needed (Python, Apache-2.0). Shadow mode only; not validated for vehicle control. _(Models, training & research)_
- **[Peugeot Expert K0 steering logs](https://github.com/48mc2npv9m-dot/expert-k0-logs)** — Privacy-cleaned steering log fragments (CC-BY-4.0) from an openpilot port for the Peugeot Expert K0 facelift (automatic, factory ACC), across five versions of the port so the effect of its steering limits can be compared. _(Models, training & research)_

</details>

---

## Contents

- [At a glance](#at-a-glance)
- [Core (comma.ai)](#core-commaai)
- [Forks & distributions](#forks--distributions)
- [Hardware & ports](#hardware--ports)
- [CAN, DBC & data tools](#can-dbc--data-tools)
- [Dashcam, UI & companions](#dashcam-ui--companions)
- [Self-hosted backends & installers](#self-hosted-backends--installers)
- [Models, training & research](#models-training--research)
- [Docs & learning](#docs--learning)
- [Closed-source / commercial (for reference)](#closed-source--commercial-for-reference)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)

---

## At a glance

### Major forks

Taken from each project's README and GitHub on 2026-10-21. Forks change fast, so check the project itself before installing.

| Project | Relationship to openpilot | License (GitHub) | Devices named in README | Install / docs |
|---|---|---|---|---|
| [openpilot](https://github.com/commaai/openpilot) | Upstream (comma.ai) | MIT | comma four; comma 3X branches listed | Install URL `openpilot.comma.ai` · [docs.comma.ai](https://docs.comma.ai) |
| [sunnypilot](https://github.com/sunnypilot/sunnypilot) | Fork of openpilot | MIT | Not stated | [docs.sunnypilot.ai](https://docs.sunnypilot.ai/) · [community forum](https://community.sunnypilot.ai/) |
| [FrogPilot](https://github.com/FrogAi/FrogPilot) | Community-driven fork | MIT | comma 3 / 3X | Install URL `frogpilot.download` · [FrogPilot wiki](https://frogpilot.com/wiki/) |
| [dragonpilot](https://github.com/dragonpilot/dragonpilot) | Built on openpilot | MIT | comma 3 / 3X and O3 / O3L / O3XL; EON / C2 on the `d2` branch | [English README](https://github.com/dragonpilot/dragonpilot/blob/pre-build/README_EN.md) |
| [StarPilot](https://github.com/StarPilotHQ/StarPilot) | Custom fork | MIT; README notes adapted sunnypilot code under a custom notice | comma 3, 3X and 4 | [wiki.firestar.link](https://wiki.firestar.link) |

## Core (comma.ai)

- **[openpilot](https://github.com/commaai/openpilot)** — The upstream project.
- **[opendbc](https://github.com/commaai/opendbc)** — Python API and DBC files for car CAN buses.
- **[panda](https://github.com/commaai/panda)** — Firmware for the panda CAN interface.
- **[connect](https://github.com/commaai/connect)** — Web app to manage devices and routes.
- **[comma-steering-control](https://github.com/commaai/comma-steering-control)** — Steering measurement dataset (~12,500 h).
- **[vamOS](https://github.com/commaai/vamOS)** — comma.ai's new operating system for the comma 3X and comma four, with scripts to build and flash the kernel and system images.

## Forks & distributions

- **[sunnypilot](https://github.com/sunnypilot/sunnypilot)** — Feature-rich fork with broad car support.
- **[FrogPilot](https://github.com/FrogAi/FrogPilot)** — Customizable community fork.
- **[FrogPilot-Resources](https://github.com/FrogAi/FrogPilot-Resources)** — Models, themes and assets FrogPilot downloads.
- **[dragonpilot](https://github.com/dragonpilot/dragonpilot)** — openpilot-based driver assistance fork.
- **[StarPilot](https://github.com/StarPilotHQ/StarPilot)** — Open-source driver assistance fork for comma 3, 3X and 4 (StarPilot 7.0 on its testing branch): lane centering that can work from one visible lane line, stop-sign and traffic-light stopping, custom lateral and longitudinal controllers, selectable community models, on-device UI replay, and the StarPort (Android Auto head unit) and Galaxy (phone) companion apps.
- **[openpilot](https://github.com/j-vanetten/openpilot)** — jvePilot: FCA/Stellantis hybrid openpilot + ACC.
- **[openpilot](https://github.com/BogGyver/openpilot)** — Fork for pre-AP / AP1 / AP2 Tesla cars.
- **[zoompilot](https://github.com/zoompilot/zoompilot)** — Driver assistance fork focused on Mazda.
- **[openpilot](https://github.com/crwusiz/openpilot)** — Community fork popular with Korean users.
- **[openpilot](https://github.com/kisapilot/openpilot)** — Community fork (Korea).
- **[openpilot](https://github.com/jixiexiaoge/openpilot)** — Merges features from several forks.
- **[flowpilot](https://github.com/flowdriveai/flowpilot)** — openpilot-based system that runs on Android phones.
- **[xpilot](https://github.com/onemiless/xpilot)** — Tesla-only sunnypilot fork that adds behavior through a plugin host and an on-device plugin store; targets comma 3, 3X, 3XL and four.
- **[carrotpilot](https://github.com/ajouatom/openpilot)** — Independent openpilot-based driver assistance fork focused on Hyundai / Kia / Genesis compatibility and longitudinal feel, installed from i.carrotpilot.app/carrot-wip; supports comma three, 3X and four, README in Korean, English and Simplified Chinese.
- **[BluePilot](https://github.com/BluePilotDev/bluepilot)** — sunnypilot-based fork that stages Ford-specific lateral and longitudinal enhancements for comma 3X and comma 4 before upstreaming them, installed from installer.comma.ai/BluePilotDev/bp-7.0.
- **[SunnyPilot-TeslaHW1](https://github.com/P6g9YHK6/SunnyPilot-TeslaHW1)** — sunnypilot fork that ports Tesla Hardware 1 / AP1 support (Model S 2015 and Model X 2016 tested) using the xnor harness, for comma 3X and comma 4.
- **[sealion7ka2](https://github.com/diamondlim/sealion7ka2)** — Standalone copy of the KA2 openpilot-family ADAS box fork for a BYD Sealion 7: the longitudinal_off branch the box tracks, with rate/alive-gating fixes, a radar-free planner and ka2_hermes box tooling.
- **[ChadolPilot](https://github.com/taylor224/openpilot)** — sunnypilot-based fork for Hyundai / Kia / Genesis that adds 2025 angle steering, the Kia EV3 and CCNC support, installed from installer.comma.ai/taylor224/main; builds on the device at first boot, README in Korean and English.
- **[ONIQPILOT](https://github.com/oniqpilot/openpilot)** — Fork derived from openpilot and CarrotPilot, published for research and simulation only (offline log analysis, replay, protocol experiments and UI development) with no instructions for in-car or on-road use; includes a web console, release source on the `release` branch, README in English and Korean.
- **[RivPilot](https://github.com/mcflycodes/RivPilot)** — Experimental personal fork for Gen 1 Rivian R1T/R1S with a comma four and the xnor harness, built on AdventurePilot and sunnypilot (validated on one R1T only): adds Rivian Speed Limit Assist with fresh-limit safeguards, local log/video drive-archive tools, offline OSM stop-sign and signal lookup and detector benchmarks that don't drive the car; the README says not to install until a reviewed release exists.
- **[c4op](https://github.com/83066/c4op)** — Personal comma four fork (based on zoompilot / sunnypilot / openpilot, default branch `op`) for a 2023 China-market Tesla Model Y on HW3 with EAP: openpilot and the stock Autopark have owner test feedback, EAP coexistence is still being fixed, and newly built firmware has not yet been verified in the car; README in Simplified Chinese with build and status docs.
- **[narupilot](https://github.com/narupilot/narupilot)** — New independent fork (MIT, Korean docs) that takes sunnypilot as its direct upstream and focuses on Korean roads and Hyundai/Kia support while keeping the stock openpilot experience: `upstream`, `dev` and `main` channels, with its own changes applied as a versioned, SHA-256-pinned patch catalog; the README says device qualification, AGNOS channel builds and in-car deployment are not yet validated or enabled.
- **[cloudypilot](https://github.com/CHaucke89/cloudypilot)** — Personal fork of sunnypilot (MIT) whose README warns it is potentially unsafe: it changes safety-critical code, including steering-angle limits; adds its own home screen with the active model, instant updates, device power controls and quick toggles.
- **[StarPilot-Mazda](https://github.com/duncanmcqueen/StarPilot-Mazda)** — StarPilot (MIT) build for second-generation Mazda (2023 Mazda3) with MoreTorque TI2 support, plus stop fixes for always-on lateral (AOL) and stall fixes.
- **[NotAutopilot](https://github.com/NotAutopilot/openpilot)** — Fork of openpilot (MIT, install branch `nap-release`) that brings lateral control through the EPAS, longitudinal control through a comma Pedal interceptor, optional Bosch radar lead following and driver monitoring to 2012–2014 pre-Autopilot Tesla Model S cars, which shipped with no camera, radar or driver assistance; builds on Tinkla and xnor-tech's AP1 Model S work and targets the comma 3X / comma 3.
- **[PachyPilot](https://github.com/taos15/pachypilot)** — Personal openpilot fork (MIT, based on openpilot 0.11.3) for one car, the 2025 Chrysler Pacifica Plug-in Hybrid with factory ACC, modelled on jvePilot: experimental hybrid ACC (automatic set speed), Auto Follow, ACC Eco, slow-in-curves and independent lateral control behind default-off settings, plus read-only UI indicators for the comma 3X and comma four layouts; the README says no build has yet run on a device or in a car.
- **[ssikssik-pilot](https://github.com/ssikssik/ssikssik-pilot)** — CarrotPilot-based fork (Korean docs) for the comma 4 that takes Kia EV4 steering, its longitudinal planner and vNAVI from the `carrot-ssikssik` branch: ships its own AGNOS 20.8-based OS test build, lets you pick the internal driving model (Springbock, CD210, Cheddar, DTR6) in its web settings, and can hand driving to larger models on a Jetson over zoompilot's Jetlink via USB; includes sunnypilot-derived code under a custom license that requires permission for use.
- **[npilot-ev4](https://github.com/surfiex/npilot-ev4)** — Custom openpilot (MIT, based on openpilot 0.11.3 / AGNOS 20.8, branch `hkg_mici`) for the Kia EV4 (HKG CAN-FD angle steering) on a comma four, built from the author's EV4 drive data and CAN-FD analysis: steering and acceleration tuning, integration of the stock and external navigation, C-ITS live traffic-light stops, destination-linked lane changes and exits, a TURZX 9.2-inch USB HUD and a mobile tuning web app; includes an EV4 CAN-FD data map. README in Korean.
- **[vqn pilot](https://github.com/vqndev/vqn-pilot)** — Personal openpilot 1.0 build (MIT) for a 10th-gen Honda Accord (2018–2022) with raayyy's 6x steering rack and StarPilot parts on a comma 3X; unsupported and shared as-is for reference.
- **[openpilot for Škoda Superb Mk4](https://github.com/empatidf/openpilot)** — Experimental openpilot 0.11.3 fork (MIT) adding steering support for the Škoda Superb Mk4 (2024+, MQB Evo GEN2, chassis code `NZ`); the car's factory ACC keeps gas, brake and emergency braking.
- **[openpilot longitudinal for Subaru](https://github.com/mpurnell1/subaru-long)** — Community branches and per-car status tracker enabling openpilot longitudinal control (gas and brakes) on Subarus, maintained in both stock openpilot and sunnypilot flavors.
- **[LionDriver](https://github.com/jherrodthomas/LionDriver)** — Open-source driving platform (MIT) derived from openpilot that integrates functional safety, SOTIF, cybersecurity, AI safety and a living safety case with transparent engineering assurance while preserving broad vehicle compatibility.
- **[BogPilot](https://github.com/BogPilot/openpilot)** — Independent openpilot 0.11.2 fork (alpha) for legacy Tesla Model S and Model X: Autopilot 1, Pre-Autopilot Model S and Autopilot 2 / 2.5 (beta) on the comma 3X and comma 4, with elements from FrogPilot, Tinkla, NotAutopilot and Jetlink.
- **[openpilot for Rivian (evpilotgo)](https://github.com/evpilotgo/openpilot)** — sunnypilot-based openpilot fork (Python, MIT) for the Rivian R1T and R1S, with angle steering, Enhanced MADS and speed limit following; the README is still the stock sunnypilot one, so check the repo description and commits for the Rivian work.

## Hardware & ports

- **[RKPilot](https://github.com/MM-X/RKPilot)** — openpilot hardware/software on RK3588 / Orange Pi.
- **[jetlink](https://github.com/zoompilot/jetlink)** — Runs the openpilot driving model on Jetson Orin Nano, macOS, iOS.
- **[openpilot-ext-radar-addon](https://github.com/eFiniLan/openpilot-ext-radar-addon)** — External radar add-on for longitudinal control.
- **[BrakeModule](https://github.com/killinen/BrakeModule)** — Brake control module for BMW E39 with Bosch DSC.
- **[c3-faux-touch-keyboard](https://github.com/nelsonjchen/c3-faux-touch-keyboard)** — Cheap macro keyboard firmware to tap the comma 3 screen.
- **[mount-install-templates](https://github.com/ophwug/mount-install-templates)** — Mount install templates for comma three / 3X / four.
- **[ars510-radar](https://github.com/ds-sebastian/ars510-radar)** — Decoder and installer for the Continental ARS510 front radar on radar-ACC Toyotas (RAV4 2022+, C-HR, Yaris).
- **[edgepilot](https://github.com/cwal1220/edgepilot)** — openpilot driving model and lateral control on a Sipeed MaixCAM2 (AX630C NPU), with Panda CAN.
- **[End-To-End-Self-Driving](https://github.com/Sontran0118/End-To-End-Self-Driving)** — openpilot on Jetson Orin Nano for a 2023 Mazda CX-5 via a DIY STM32F407 panda.
- **[jetson-cuda-overlay](https://github.com/feiyang2025/jetson-cuda-overlay)** — Reusable NVIDIA Jetson AGX Orin CUDA / TensorRT and V4L2 camera overlay that can be applied onto sunnypilot, openpilot and related forks so they share one CUDA inference and GMSL camera path.
- **[subaru-preglobal-icbm](https://github.com/khaled-khurram/subaru-preglobal-icbm)** — Intelligent Cruise Button Management for preglobal Subarus with EyeSight: spoofs ACC buttons over the already-rewritten ES_Distance message on sunnypilot, driven on a 2015 Outback; full longitudinal control is still unfinished research.
- **[openpilot-honda-city-brasil](https://github.com/kriptomad/openpilot-honda-city-brasil)** — KiCad redesign of a CAN FD "Hybrid Panda" on STM32H725, a forward-port that keeps the black panda (STM32F4) working on current panda code, and a Honda City G7 (Brazil) port for openpilot v0.9.9 and flowpilot; not yet validated in hardware or in the car.
- **[tesla-hw1-port](https://github.com/rampage1999/tesla-hw1-port)** — sunnypilot fork that adds the 2012-2016 Tesla Model S/X legacy platforms (HW1 / AP1, plus HW2 and HW3 configs), with a matching [opendbc fork](https://github.com/rampage1999/tesla-hw1-opendbc) for the teslaLegacy panda safety model, Bosch radar and DBC updates; ported from the xnor-tech tesla-unity work.
- **[openpilot-byd](https://github.com/shuangchencc/openpilot-byd)** — opendbc-based community port for BYD cars, adding a `byd` car interface (CAN parser, car controller, fingerprints), a BYD safety mode and an Atto 3 DBC; the author describes it as an openpilot + opendbc port for the BYD Song PLUS DM-i.
- **[leaf-gw](https://github.com/siigna/leaf-gw)** — Research decision core for an inline Chassis CAN gateway (an Ocelot-based interceptor with a fail-open relay) that adds openpilot longitudinal (gas/brake) control to a 2018–2023 Nissan Leaf (ZE1) while keeping the car's stock emergency braking, with the matching openpilot car-controller code; bench and dedicated test car only.
- **[zhpilot](https://github.com/proyy/zhpilot)** — Community sunnypilot-based port for the Great Wall (GWM) Tank 500 (2022–26) and Haval Raptor (2023–24), published as a single-commit snapshot of sunnypilot's `release-tizi-staging` with its own params and data directories so it doesn't affect other installs; bench testing and learning only, not for road use; README in Chinese.
- **[vpphb](https://github.com/siigna/vpphb)** — KiCad pass-through harness box for Volvo / Polestar CMA cars (XC40, C40, Polestar 2) that sits inline on the VCU1 connector so a comma device can intercept Mid 1 CAN, with a fail-safe relay bypass when the ignition is off and transient / ESD protection; the `board-as-code` branch keeps the schematic as code with mutation-tested checks.
- **[VamOS (Asius)](https://github.com/asiusai/vamos)** — Fork of comma.ai's vamOS that serves as the device OS for the Asius v0, built around the Radxa Dragon Q6A to give openpilot an AGNOS-compatible environment without a screen or Android userspace.
- **[carrot-ioniq5n-patch](https://github.com/Golgory/carrot-ioniq5n-patch)** — Modular patch set (Korean docs) for CarrotPilot `carrot-wip` on the 2024 Hyundai Ioniq 5 N (ccNC, CAN-FD) that uses the car's stock-navigation ADASIS v2 CAN stream to drive ATC (automatic turn / lane-change control) and NOO (highway interchange and ramp-curve slowdown) without an external navigation app; it adds ramp messages to the Hyundai CAN-FD DBC and is applied from the Carrot web UI with pre-checks and automatic rollback.
- **[Stop Assist for sunnypilot](https://github.com/TheGoldenV/sunnypilot-stop-assist)** — Experimental hook in sunnypilot's longitudinal planner for stops with no car ahead (red lights, stop signs), tested on one 2021 Hyundai Elantra (CN7, EU) with a comma four: when the model's speed plan settles on a stop point it brakes on a constant-deceleration profile to it, can only add braking (capped at a set limit), and is off unless enabled with Experimental mode and openpilot longitudinal; tests replay 117 recorded stops.
- **[xiaomi-mix2s-agnos-openpilot](https://github.com/luofeifei1994-netizen/xiaomi-mix2s-agnos-openpilot)** — Port of comma.ai AGNOS 20.8 and native openpilot to the Xiaomi MIX 2S phone (`polaris`, Snapdragon 845), MIT, README in Chinese: LineageOS-based kernel and image build scripts, full-screen `tizi` UI with Simplified Chinese localization, driving model on the Adreno 630 GPU via tinygrad (about 25.5 ms per frame reported), a native `camerad` driver for the rear Sony IMX363 camera, USB-C OTG for a panda, and a MetaDrive hardware-in-the-loop setup; the author warns it is for research and simulation, not public-road driving.
- **[sunnypilot Mando ECS](https://github.com/suburbazine/sunnypilot-mando-ecs)** — Standalone patches (MIT) for sunnypilot and opendbc on Hyundai / Kia / Genesis cars with Mando SDC electronically controlled suspension: a closed-loop damper auto-tuner over C-CAN (RAM map verified on a Kia Stinger 3.3T AWD) that switches to a comfort mode when openpilot longitudinal engages, fully offline Vosk voice control with on-screen confirmations on the comma 4, and panda safety changes that allow its CAN messages only when the feature is enabled.
- **[jetlink-status](https://github.com/siigna/jetlink-status)** — Status LED for zoompilot's jetlink on a Jetson Orin Nano devkit: a single or red/green LED on the 40-pin header shows whether the comma is connected, a model is downloading, building or loading, the big model is driving, or the engine has failed; packaged as a Nix flake with a systemd unit.
- **[Nissan Z (RZ34) openpilot port](https://github.com/dkiiv/nissan-z-openpilot)** — Work-in-progress research repo for getting openpilot to steer a 2023+ Nissan Z (RZ34) by commanding the EPS rack's steer frame directly on the rack's CAN bus (the same approach as VW rack retrofits); as of 2026-12-15 it holds findings from the factory service manuals, TSBs and wiring diagrams, and concludes direct-rack injection is the path because the EPS has no LKA config item.
- **[openpilot steering on the 2022+ Tundra (SecOC)](https://github.com/davispitts/openpilot-tundra-secoc)** — Write-up and tools (Python, MIT) for patching the SecOC-protected steering rack of a 2022+ Toyota Tundra so it accepts openpilot steering; the author reports a first drive on 2026-12-19, lateral only. Toyota firmware and keys are not included, and the README warns that a mistake can leave the rack without power assist.
- **[openpilot on the ARCFOX Kaola S (2024)](https://github.com/meichuanxiang/kaola-s-openpilot)** — Experimental CarrotPilot V9 port (MIT, docs in Chinese) that runs on a laptop with USB cameras and a CAN board: code, firmware patches, wiring, calibration and a step-by-step guide. Steers while the stock ACC keeps handling following; tested on one car, with no driver monitoring.
- **[RAV4 follow-distance button fix](https://github.com/S3hlat/Rav4-ICE-2025-follow-distance-button)** — Root-cause analysis and device-side patch (with Python scan scripts) that makes the steering-wheel follow-distance button select openpilot's longitudinal personality (relaxed / standard / aggressive) on a 2025 Toyota RAV4 (ICE) running sunnypilot, based on a scan of 658 rlog segments.
- **[Ram 1500 longitudinal alpha](https://github.com/ramdt-openpilot/openpilot)** — Untested public alpha branch based on sunnypilot (MIT) adding openpilot gas and brake (longitudinal) control for the Ram 1500 (DT, 2019-24), plus the 2018-20 Camry with a CAN filter; read its ALPHA.md before installing.

## CAN, DBC & data tools

- **[openpilot-cabana](https://github.com/deanlee/openpilot-cabana)** — CAN / CAN FD bus analyzer.
- **[PlotJuggler](https://github.com/PlotJuggler/PlotJuggler)** — Time-series visualizer commonly used with openpilot logs.
- **[CanLab](https://github.com/Sherin-SEF-AI/CanLab)** — PyQt6 desktop app for reverse-engineering CAN captures.
- **[strym](https://github.com/jmscslgroup/strym)** — Real-time CAN logging, analysis and visualization.
- **[make_cabana_route](https://github.com/projectgus/make_cabana_route)** — Convert local CAN logs into Cabana routes.
- **[OpenpilotToolkit](https://github.com/spektor56/OpenpilotToolkit)** — Toolkit and library for interacting with openpilot devices.
- **[pandacapture](https://github.com/suburbazine/pandacapture)** — CAN capture, live dashboard and firmware flashing for comma Red / Black Panda.
- **[AutoDistill](https://github.com/bbbenji/AutoDistill)** — Automatic CAN reverse engineering for openpilot car ports from captures.
- **[panda-socketcan](https://github.com/I-CAN-hack/panda-socketcan)** — CANnectivity firmware for comma.ai White, Black and Red pandas that exposes their CAN channels through Linux's gs_usb SocketCAN driver.
- **[openpilot_ros2_bridge](https://github.com/jkk-research/openpilot_ros2_bridge)** — ROS 2 (Jazzy) bridge for comma 3/3X and comma four devices running openpilot, run on a vehicle PC from a prebuilt Docker image or a local install.
- **[fw_autopatch](https://github.com/SiliconTrailer/openpilot-tesla-fw-autopatch)** — Script for Teslas that fall into "Car Unrecognized: Dashcam Mode" after a Tesla update: reads the firmware versions the car reported and adds only version bumps of an already known firmware family to your local opendbc fingerprints; tested on a 2021 Model 3 with a comma four and openpilot 0.11.2.
- **[Leapmotor B05 / Lafa5 CAN](https://github.com/a724271419/Leapmotor-B05-Lafa5-can)** — Read-only CAN reverse-engineering notes and offline Node.js tools for an openpilot feasibility study on the Leapmotor B05 / Lafa5 (LPA120): decoded CCAN IDs, CarState fields and the recovered E2E checksum, with no injection code; README in Chinese.
- **[comma-four-spherical](https://github.com/hewers/comma-four-spherical)** — Calibrates the three comma four cameras as one rig and stitches recorded openpilot drives into equirectangular (360°) videos from the rlogs and camera files; the cabin camera only contributes scenery seen through the door windows, so occupants are never drawn, and incomplete segments are skipped rather than filled with made-up frames.
- **[opdash](https://github.com/Felixowns/opdash-repo)** — Local dashboard that pulls openpilot drives from the device over SSH, stitches each route's segments into one video per camera, and shows a PlotJuggler-style plotter of every log field synced to the video, map and a timeline of engagements, disengagements, alerts and lane changes; drive list with engaged % and GPS traces, optional auto-sync.
- **[carrotdev (Turnlight matrix)](https://github.com/joongyu01/carrotdev)** — Per-car table of which CAN paths do and don't work for CarrotPilot's turn-signal (Turnlight) feature on Hyundai, Kia and Genesis models, with the evidence and step-by-step test methods behind each cell; published as a web page, README in Korean.
- **[op-calibration-reading-tool](https://github.com/ophwug/op-calibration-reading-tool)** — All-client-side web app (GitHub Pages) that scans a public openpilot route for invalid `liveCalibration` messages: it fetches the route's qlogs (falling back to rlogs), decompresses and decodes them in the browser, and reports the last valid calibration before an invalid one, or the earliest valid calibration as an all-clear.
- **[Panda white J2534](https://github.com/Meich3000/Panda-white-J2534-ODIS-DiagRA-more)** — Windows J2534 (04.04) pass-thru driver that turns a comma.ai white panda into a `PANDA_white` diagnostic interface for licensed ODIS and DiagRA-D, VC-Tool and other J2534 software, with CAN bus selection and battery-voltage readout; needs a debug build of the panda firmware.
- **[Kia XCeed CD LKA and LFA on Hyundai Legacy CAN](https://github.com/Laser8eam/xceed-review)** — Port notes for a 2021 Kia XCeed CD (comma four, local port based on openpilot 0.11.3) that document how its separate Lane Keeping Assist and Lane Following Assist states appear on Hyundai Legacy CAN, with a receive-only Python observer and offline tests, written as a design question for openpilot and opendbc maintainers.
- **[BluePilot lateral](https://github.com/BluePilotDev/bluepilot-lateral)** — BluePilot's Ford lateral control as a library (MIT) that an opendbc fork mounts at `opendbc/bluepilot_lateral/`: BluePilot's own lateral controller and a firmware-control path chosen per steering module, a table of Ford steering modules and the read that identifies them, the CAN messages, and the matching panda safety checks.
- **[hk-road-data](https://github.com/rayduui/hk-road-data)** — Monthly Hong Kong Transport Department road data converted into small offline files for sunnypilot alerts and display.
- **[rlogscan](https://github.com/mlouielu/rlogscan)** — Command-line tool and Python library (BSD-3-Clause-Clear) that reads openpilot rlogs at scale: CAN decoded through the car's own DBC or bits you define, and any openpilot message by name, over your own routes or commaCarSegments.
- **[openpilot-308-peugeot](https://github.com/pickle-dev-fr/openpilot-308-peugeot)** — Read-only reverse engineering of the windscreen camera's CAN connection on a 2019 Peugeot 308 II (T9, manual gearbox), as groundwork for a future port: connector pinout, measurements and a KiCad schematic for a passive listen-only tap. Not a working port.
- **[RAV4 ARS510 radar findings](https://github.com/S3hlat/rav4-ars510-radar-findings)** — Working notes, scan scripts (Python) and evidence from checking community ARS510 radar research against a 2025 Toyota RAV4 running sunnypilot, including a replay of the related opendbc pull request.
- **[2018 Honda Odyssey CAN map](https://github.com/Swieter/honda-odyssey-2018-can)** — CAN map for the US 2018 Honda Odyssey (Python, MIT) as DBC, JSON and CSV with a definition, value list and status per signal, built from about 20 hours of comma four recordings: 78 powertrain-bus messages with 259 signals, plus the radar bus.

## Dashcam, UI & companions

- **[comma-sync](https://github.com/sourylime/comma-sync)** — Sync and stitch comma dashcam footage into videos.
- **[opview](https://github.com/eFiniLan/opview)** — openpilot onroad UI over WebRTC on your phone.
- **[Comma4-UI-Streamer](https://github.com/peterclampton/Comma4-UI-Streamer)** — MJPEG stream of the comma 4 UI for any browser.
- **[OpenPilotSiriShortcuts](https://github.com/twilsonco/OpenPilotSiriShortcuts)** — iOS Shortcuts to set navigation destinations.
- **[eon-custom-themes](https://github.com/Coltonton/eon-custom-themes)** — Custom boot logos and themes for EON / LEON / Two.
- **[sunnyconf](https://github.com/Falseclock/sunnyconf)** — On-device daemon to edit sunnypilot params over local WiFi from an Android app.
- **[sunnyconf-app](https://github.com/Falseclock/sunnyconf-app)** — Native Android client for sunnyconf: configure a sunnypilot device and browse drives over local WiFi.
- **[roadviewer-ha](https://github.com/Qualified4/roadviewer-ha)** — Home Assistant app to upload and replay openpilot logs with synced video, lanes and radar.
- **[delamain](https://github.com/vonhex/delamain)** — Self-hosted AI vehicle companion for sunnypilot on comma hardware (voice and telemetry). Unavailable (404, checked 2026-11-24).
- **[oceanfront-view](https://github.com/moistpope/oceanfront-view)** — Tesla-style HUD for the Fisker Ocean center screen, fed live by a comma device running sunnypilot.
- **[navdy-hud](https://github.com/geniuth/navdy-hud)** — Android app that runs on a rooted Navdy HUD and draws lanes, lead car, speed cameras and blind spots from driving data a comma device sends over Bluetooth, with no phone in between; README in Korean.
- **[comma4-true-black](https://github.com/alanbixby/comma4-true-black)** — Experimental tool that tries a fix for the faint red or gray glow in black areas of the comma four screen by changing two display settings, without switching forks or reflashing; it then restores the stock voltage and prints a report.
- **[ka2-settings](https://github.com/diamondlim/ka2-settings)** — Android front panel for a KA2 openpilot-family ADAS box (BYD Sealion 7): live state, ACC buttons, the box's schema-driven settings list, tuning rows and temperatures over Bluetooth SPP.
- **[SimSteer](https://github.com/140er/simsteer)** — Drives Euro Truck Simulator 2, Assetto Corsa and Forza with comma.ai's openpilot vision and planning model via screen capture and a virtual gamepad or wheel.
- **[op assistant](https://github.com/mouxangithub/ai)** — On-device AI agent for openpilot forks (sunnypilot, FrogPilot, dragonpilot and others): chat tuning, route triage, vehicle adaptation, SecOC, Cabana CAN analysis and a community-wiki RAG, with a web UI on the device; README in Chinese. Unavailable (404, checked 2026-11-24).
- **[CommaPlay](https://github.com/navipilot/commaplay)** — Experimental wireless CarPlay receiver that runs on a comma 3: the device relays the iPhone's CarPlay video, audio and touch to a browser on the local network, without using openpilot's screen; README in Chinese.
- **[cviewdetector](https://github.com/Memberoffoxhound/cviewdetector)** — Pure-Python submodule for openpilot forks that detects when CommaView is installed and a viewer is connected, then lets the comma 4 screen show a widget (first one: a compass with drive stats) instead of the camera, with openpilot alerts still drawn on top; display only, it never touches controls. TeslaPilot is the reference integration.
- **[CommaView overlay packs SDK](https://github.com/CommaView/overlay-packs-sdk)** — Pack format, checker, docs and example packs for writing CommaView overlay packs that add an openpilot fork's on-screen HUD (path, stop marker, badges, gauges, dashcam stamp) to CommaView's Live View of the comma's onroad view.
- **[Comma 4 Drive Visualizer](https://github.com/spanconstant5/comma4-visualizer)** — Windows desktop app (built into a single EXE with one script) that replays openpilot routes downloaded from a comma 4 in a ui-alt / replay-clipper style view: road camera video, telemetry from the logs, a radar top-down and alert banners, with video export.
- **[T-UI](https://github.com/mlocoteta/t-ui)** — Android app (5+) that shows what openpilot/StarPilot sees (lane lines, path, lead and other cars, engagement, set speed, speed limit, alerts) on a head unit, tablet or phone, reading a read-only HUD API over the comma's Wi-Fi hotspot; the comma side is the separate [t-ui-comma-patch](https://github.com/mlocoteta/t-ui-comma-patch) for StarPilot. In development and not yet tested on a device.
- **[Comma Clips](https://github.com/Jahnkeanater/Comma-Clips)** — Locally hosted web UI, like a local comma connect, that reads drives straight off a comma device over SSH and exports full-resolution MP4 clips from the road, wide or driver camera, with an optional telemetry overlay (speed, engagement, turn signals, lead car, steering); runs on a Linux desktop and works from a phone, plus a standalone Android app. Read-only on the device; tested on a comma 4 with sunnypilot.
- **[comma.ai Home Assistant Integration](https://github.com/bscholer/home-assistant-comma-ai)** — Home Assistant custom integration, set up with your comma JWT, that tracks a comma device's GPS location on the map, adds sensor entities for device stats and usage, and shows the live road and driver cameras, the same stream as comma connect's camera button.
- **[Asius app](https://github.com/asiusai/app)** — Web, Android and iOS companion for Asius and compatible openpilot devices: Bluetooth pairing and settings, a terminal, sending navigation routes, live cameras over WebRTC, recorded-route playback with Cabana, Android Auto and CarPlay, with end-to-end encrypted relay and configurable self-hosted servers.
- **[CN7 Replay Tools](https://github.com/TheGoldenV/cn7-replay-tools)** — Two tools for comma four logs from a 2021 Hyundai Elantra (CN7) on sunnypilot: a Processing 4 sketch that burns a telemetry overlay (who is driving, pedals and brake pressure decoded from raw CAN, steering torque, g-forces, lead distance) onto the footage and exports MP4, and a single-page browser viewer that draws the car's own front-radar tracks onto the video and a top-down view.
- **[sunnypilot C4 Simplified Chinese UI](https://github.com/wise0759-commits/sunnypilot-c4-zh-cn)** — Unofficial, version-locked patch that gives sunnypilot 2026.002.004 on the comma four (C4 / MICI) a Simplified Chinese interface with a high-resolution Chinese glyph atlas and small-screen text layout; display layer only (no control changes), installed over SSH with version and checksum checks, backup and restore; README in Chinese.
- **[naru studio (formerly Comma Dash Cam)](https://github.com/narupilot/studio)** — Early native macOS (Swift/SwiftUI) workstation for comma device driving data, processed locally with read-only device access: the current slice catalogs local route folders and ZIPs into a persistent Route Library, summarizes rlog/qlog events and plays supported video files; synchronized multi-camera playback, telemetry views, CAN/DBC decoding, custom layouts and video export are planned.
- **[CarrotHUD 3D](https://github.com/aabc88/carrot-hud-3d)** — Android app (Kotlin, Jetpack Compose, OpenGL ES 3.0; Korean docs) that draws a landscape 3D bird's-eye driving HUD from CarrotPilot (`k8` branch) data, connecting to the comma 4's existing `/ws/compact_state` WebSocket on port 7000 with no extra install on the device, and fusing Naver Navi turn-by-turn and speed-camera guidance; includes a mock and log-replay server for testing on a PC.
- **[Carrot HA (Volkswagen MEB)](https://github.com/helico717/carrot-ha)** — Home Assistant integration and dashboard (MIT-style license) that collects vehicle data from a comma running carrotpilot on Volkswagen MEB cars: drive routes, battery level, estimated charging records and 14-day battery history, plus a card to view and adjust carrotpilot parameters with their wiki descriptions; no remote vehicle control. Generalised from an ID.4 setup; README in Korean with an English version.
- **[Carrot Web Live Demo](https://github.com/joongyu01/Pilot_Demo)** — Unofficial browser demo (MIT) of carrotpilot's Carrot Web settings app with no device: it builds the upstream `selfdrive/carrot/web` UI and runs the upstream aiohttp server in the browser with Pyodide, for the `carrot-wip` and a developer branch, rebuilt by GitHub Actions when those branches change.
- **[naru mirror](https://github.com/narupilot/mirror)** — Read-only screen-mirroring project (Korean docs) that shows a comma four's driving screen and camera video on the stock Hyundai Gen5W infotainment unit over WebRTC, with an Android app for the head unit; validation targets a stationary car, and the README notes that software tests alone do not complete in-car acceptance.
- **[vf-trip-logger](https://github.com/tamcv90/vf-trip-logger)** — Script (MIT, README in Vietnamese) for a comma 3X / comma 4 running qmpilot on a VinFast VF8 that reads the logs openpilot has already recorded and sends a Telegram report after each trip: distance, battery and consumption, share driven by openpilot, tyre pressures, 12 V battery, charging sessions, parking location and weekly/monthly summaries; read-only, it sends nothing on the car's CAN, and battery and tyre data need a red panda on the MHU port. Archived (read-only) by its author (checked 2026-12-17).
- **[StarPilot Galaxy MCP](https://github.com/nonokirby/starpilot-galaxy-mcp)** — MCP server (Streamable HTTP or stdio) that lets a phone's Gemini assistant or another MCP client inspect and change StarPilot openpilot settings through StarPilot Galaxy, using Galaxy's reverse-proxy login, the Firestar Link gateway or a direct LAN connection, with OAuth 2.1 + PKCE on its own endpoint; it discovers settings live from Galaxy instead of hardcoding them; the README says the whole project was written with an AI model and is used at your own risk.
- **[CommaAuto](https://github.com/fizzyfrys/comma-auto)** — Native Android app (Kotlin) that projects an openpilot HUD onto a car's Android Auto head unit (USB or wireless) for a comma 3 / 3X / 4: it finds the device on the same LAN, streams road, wide-road or driver video over openpilot's `webrtcd` WebRTC service, draws Full / Detailed / Minimal HUD layouts and can sit in Coolwalk split-screen beside Google Maps or Waze; also has a companion phone viewer; inspired by CommaView, RiView and opview.
- **[AmapNavi SR](https://github.com/yuzucheng/amapnavi-sr)** — Android head-unit and phone app (Kotlin) fusing openpilot / CarrotPilot (comma 3/3X) live 3D Surround Reality perception, trajectory, nearby vehicles, and blind-spot radar with Amap (Gaode) real-time lane-level navigation.
- **[comma-telemetry](https://github.com/JBassett/comma-telemetry)** — Sends vehicle and openpilot data from a comma device to Home Assistant (Python, MIT) by reading what the car already broadcasts on CAN, with no OBD dongle or openpilot fork: location, openpilot state, drive statistics and device health, plus battery and charging data where a vehicle profile exists (Ford F-150 Lightning); optional A Better Routeplanner export.
- **[StarPilot for Home Assistant](https://github.com/natehuby76/starpilot-home-assistant)** — Home Assistant integration (MIT, HACS) for a comma running StarPilot with Galaxy: arrival automations for heat and lights, a garage prompt that only acts on a tap, parked location, drive summaries, device and battery alerts, and optional drive log copies.
- **[C3 Mirror](https://github.com/yuzucheng/C3Mirror)** — Android and iOS apps plus a device-side service (MIT, docs in Chinese) that mirror the comma three's openpilot screen over the local network, with touch control on compatible forks. There is no pairing or password, so use it only on a network you control.
- **[HUD Lab](https://github.com/greinermachine/hud-lab)** — Browser demo (JavaScript) that draws openpilot's predicted path as a windshield HUD in three styles (ribbon, time dots and a 3-second preview), using recorded drive data; it never accesses your camera.
- **[openpilot in-car dashboard](https://github.com/Swieter/openpilot-in-car-dashboard)** — Local in-car dashboard (HTML, MIT) that runs on the comma device and shows live openpilot driving data on an iPad or iPhone over the comma's Wi-Fi, or replays recorded drives on a computer; no cloud or account. Built for a 2018 Honda Odyssey; the Honda-specific parts only fit that van and close relatives.

## Self-hosted backends & installers

- **[connect-killer](https://github.com/MoreTore/connect-killer)** — Self-hosted backend for openpilot connectivity.
- **[retropilot-server](https://github.com/florianbrede-ayet/retropilot-server)** — Replacement for the comma backend and dashboard.
- **[openpilot-installer-generator](https://github.com/sshane/openpilot-installer-generator)** — Generates custom fork installer binaries.
- **[comma-analytics](https://github.com/clickityclickclickclick/comma-analytics)** — Self-hosted Grafana dashboard for comma / openpilot drives.
- **[openpilot-tailscale](https://github.com/TurboCE/openpilot-tailscale)** — Install script that puts official Tailscale ARM64 binaries on AGNOS devices running openpilot, CarrotPilot or FrogPilot, keeps them and the login state in /data, and starts them 90 seconds after boot from a systemd timer; README in Korean.
- **[StarPilot USB Recovery](https://github.com/StarPilotHQ/flash)** — Browser USB recovery page (desktop Chrome, also hosted at flash.firestar.link) for comma 3, 3X and current AGNOS devices, built on comma's USB programmer: flashes the AGNOS version pinned by the chosen StarPilot branch or any public GitHub openpilot fork, can wipe cache and userdata to a clean filesystem, and can preload SSH keys and Wi-Fi settings for first boot.
- **[homeconnect](https://github.com/bamonroe/homeconnect)** — Home-first, self-hosted comma connect server in Rust (one binary, SQLite and files on disk) that implements comma's device contract so a device only needs repointing, pulls drives over a restricted SSH key, and adds in-browser driver / full-res camera playback and log retention.
- **[openpilot-nix (nixpilot)](https://github.com/Princemachiavelli/nixpilot)** — Nix flake that builds the openpilot stack from selectable forks and patchsets; current scope is opendbc tests, panda firmware and an installable openpilot branch per patchset, with a host build, AGNOS userspace and a Nix-based OS as next steps; no license file.
- **[unchained](https://github.com/pfeiferj/unchained)** — One-way backup of comma device recordings to your own computer (Go, MIT): the same client runs on both ends and sends files directly over encrypted WebRTC, and deletions never propagate.
- **[DP Installer](https://github.com/herizon1054/Dpinstaller)** — Android app (Kotlin, MIT) that installs openpilot or a fork on a comma 3, 3X or 4 from a phone over USB ADB, without a computer; it can flash the AGNOS version a branch needs after you confirm, and restore the previous install.
- **[BogPilot self-hosted installer](https://github.com/BogPilot/self-hosted-installer)** — Builds and serves your own comma custom-software installer site (Python standard library, MIT) for any GitHub owner, repository name and branch, working around installer.comma.ai only cloning repositories named `openpilot`; from the BogPilot project.

## Models, training & research

- **[Openpilot-Deepdive](https://github.com/OpenDriveLab/Openpilot-Deepdive)** — Deep dive into the driving model.
- **[openpilot.distill](https://github.com/YassineYousfi/openpilot.distill)** — Distill openpilot using your own drives.
- **[openpilot.perception](https://github.com/cristianku/openpilot.perception)** — Spatial (3D) object perception from a comma device's road video, trained independently of the openpilot driving model.
- **[openpilot-local-finetune](https://github.com/klebeer/openpilot-local-finetune)** — Fine-tune openpilot driving models on your own drives, on a laptop.
- **[openpilot_carla_model_finetuner](https://github.com/jagoff2/openpilot_carla_model_finetuner)** — Collect lane-centering examples in CARLA, fine-tune openpilot driving models and export them for comma 3X.
- **[openpilot-desktop](https://github.com/luzijun360/openpilot-desktop)** — Run the openpilot driving model on a dashcam video on Mac or Windows, with comma-style lane and path overlays.
- **[mqb-eps-research](https://github.com/brendanballon/mqb-eps-research)** — Offline research into VW MQB power-steering firmware to improve openpilot steering authority and response; no vehicle-tested change yet.
- **[comma10k-baseline](https://github.com/YassineYousfi/comma10k-baseline)** — Segmentation baseline on comma10k.
- **[openpilot-pipeline](https://github.com/mbalesni/openpilot-pipeline)** — End-to-end training pipeline for openpilot-style models.
- **[openpilot-supercombo-model](https://github.com/MTammvee/openpilot-supercombo-model)** — Using the supercombo ONNX model.
- **[traffic-lights](https://github.com/sshane/traffic-lights)** — Traffic-light recognition model and data.
- **[openpilot-models](https://github.com/happymaj11r/openpilot-models)** — Collection of custom driving models for openpilot (carrot fork), selectable and downloadable from the on-device model UI.
- **[Comma.ai-Simulation-instruction](https://github.com/Aravindseenu/Comma.ai-Simulation-instruction)** — Running openpilot with CARLA, with troubleshooting.
- **[openpilot-iphone](https://github.com/sharsharshar/openpilot-iphone)** — Prototype iOS app that runs the openpilot driving model converted to Core ML on an iPhone, with a C port of the preprocessing and output parsing and a top-down path/lane view; verified so far only in CI on Macs and the iPhone simulator.
- **[alpamayo-op](https://github.com/ntcong/alpamayo-op)** — Offline evaluation of NVIDIA's Alpamayo 2 Edge vision-language-action driving model on comma/openpilot drive logs: feeds recorded camera frames plus ego history, predicts the next 6.4 s of path, and compares it with the driven path and openpilot's own plan; includes measured findings on camera slot and field-of-view mapping (VinFast VF7 data).
- **[openpilot-nnlc-tools](https://github.com/amzoo/openpilot-nnlc-tools)** — Consolidated tooling for training per-vehicle NNLC (Neural Network Lateral Control) models for openpilot / sunnypilot, from processing collected driving logs to running the Julia training pipeline, with a table of existing NNLC models; support is on the sunnypilot forum.
- **[openpilot-nnlc-tools (tto1979)](https://github.com/tto1979/openpilot-nnlc-tools)** — Fork of the NNLC training tools that fixes mismatches between the trained model and what openpilot / sunnypilot feed it at runtime (input order, torque sign), adds Adam and wider-network training options, and lets the log extractor handle large rlog collections in parallel.
- **[openpilot-attention](https://github.com/luzijun360/openpilot-attention)** — macOS and Windows desktop app that runs openpilot's own driver-monitoring model (`dmonitoring_model.onnx`) offline on an ordinary webcam to estimate head pose and eye closure, giving tiered distraction alerts with openpilot's alert sounds; README in Simplified Chinese, with an English version.
- **[roadsense](https://github.com/PiotrTopa/chris-roadsense)** — Car-agnostic camera road perception service that runs openpilot's MIT driving models (v0.11.1 `driving_vision` + `driving_policy`, or supercombo v0.9.7) on a phone, with a Poco F1 on postmarketOS (ncnn / Vulkan) as the reference deployment, and serves path, lane lines, road edges and lead vehicles over an HTTP / WebSocket API; it informs the driver and never controls the car.
- **[toyota-rav4-openpilot-research (formerly toyota-openpilot-research)](https://github.com/ds-sebastian/toyota-rav4-openpilot-research)** — Research notes, data summaries, figures and patches for openpilot on the Toyota RAV4 (TSS 2 / 2.5): what limits LTA (angle) lateral control, LTA vs LKA torque control, and how openpilot can drive the dash LTA icon and lane-line display; the patches change panda safety code and are for supervised testing only. Companion to the author's ars510-radar.
- **[openpilot-bench](https://github.com/kofshower/openpilot-bench)** — Benchmarks of openpilot's driving model (`driving_supercombo.onnx`) on an Apple Silicon Mac (tinygrad Metal, onnxruntime CoreML and CPU), plus a standalone closed-loop bridge that lets the model steer and set speed in the MetaDrive simulator, covering lane keeping, traffic, emergency braking and lane changes, without building full openpilot; README mostly in Chinese.
- **[supercombo-blindspot](https://github.com/yusufdxb/supercombo-blindspot)** — Reproducible distribution-shift study of openpilot v0.9.7's production `supercombo` model: in CARLA-rendered scenes its uncertainty heads stay below their real-data p95, so it doesn't signal when it is blind, while real night and glare don't collapse it.
- **[OpenPilot on the 2022+ Toyota Tundra](https://github.com/davispitts/OpenPilot-22-Tundra)** — Reverse-engineering and port work for openpilot lateral control on the 2022+ Toyota Tundra, whose EPS enforces Toyota SecOC: instead of extracting the key, a RAM-only request-signer installed over UDS uses the EPS's own SecOC encoder to sign steering frames; bench work on a spare EPS only, not validated on a moving vehicle. Unavailable (404, checked 2026-12-10).
- **[openpilot-coreml-iphone](https://github.com/workcaominh-gif/openpilot-coreml-iphone)** — Write-up and code for converting openpilot's v0.11.0 driving-vision model from ONNX to Core ML and running it on an iPhone camera feed: conversion script with custom op converters and YUV packing inside the Core ML graph, camera-to-model warp, output decoding for lane lines, road edges, lead and a path ribbon, Swift reference files, a comma2k19 demo, a 4.1 ms p50 model stage on an iPhone 15 Pro, and a negative result for a collision head on the hidden state.
- **[comma model reports](https://github.com/commaai/model_reports)** — comma.ai's published evaluations for the driving and driver-monitoring models shipped to openpilot, served as an index of per-model report folders at commaai.github.io/model_reports.
- **[sunnypilot.speedlimits (Smartspeed)](https://github.com/cristianku/sunnypilot.smartspeed)** — Research project (MIT) for a camera speed limit in sunnypilot on a comma 4: small neural networks read Swiss speed signs from the road camera and a decision layer picks the speed to hold, with the drive-review website for labelling signs and the tools that train the networks and deploy them to the car.
- **[dx-openpilot (formerly dxm1-openpilot)](https://github.com/XylolabsInc/dx-openpilot)** — commaai/openpilot driving and driver-monitoring models (MIT) compiled to INT8 for the DEEPX DX-M1 NPU, each running as one NPU graph with no CPU fallback, with weights on Hugging Face, benchmarks, a manifest and per-model agreement scores against FP16 on a test route; for offline evaluation only.
- **[openpilot-carla](https://github.com/M-Colley/openpilot-carla)** — Python adapter (MIT) that connects openpilot's simulator to CARLA 1.0 for closed-loop driving experiments: it sends road images, motion, GPS and simulated Honda Civic CAN messages to openpilot and applies openpilot's steering and acceleration commands to a CARLA vehicle, leaving both upstream repositories unchanged; requires openpilot 1.0 or newer and is for simulation only.
- **[openpilot 1.0 from Scratch in PyTorch](https://github.com/avikds/openpilot-1-0-from-scratch-in-pytorch-a-small-driving-policy-end-to-end)** — Educational project (Python, with a companion web page) that rebuilds a small version of comma.ai's openpilot 1.0 end-to-end driving policy in PyTorch, following its model card: a vision encoder that turns each camera frame into a few tokens, a causal temporal transformer that predicts a 10-second motion plan, and formulas that turn the plan into steering curvature and acceleration.
- **[NMPC lateral control on Nissan Leaf](https://github.com/Sanaznor71/openpilot-nmpc-lateral-control-nissan-leaf)** — Nonlinear Model Predictive Control (NMPC) lateral path tracking (Python, CasADi/Ipopt) running on a comma 3X with openpilot/FrogPilot and street-tested on a 2025 Nissan Leaf.
- **[npu-convert](https://github.com/asiusai/npu-convert)** — Python tooling to convert, calibrate, quantize and score openpilot models (`big.safetensors` and `monitoring.safetensors`) for the Asius Hexagon DSP NPU.
- **[fs-openpilot](https://github.com/okaynils/fs-openpilot)** — Fine-tunes openpilot's end-to-end driving model for Formula Student Driverless (camera frames in, drivable path and cone detections out, without a map or SLAM), with simulation tooling.
- **[Driving model scoreboard](https://github.com/M-Gilly/driving-model-scoreboard)** — Web page ranking openpilot / sunnypilot driving models from Ford owners' reviews in the BluePilot Discord (Nov 1 – Dec 22, 2026), weighted towards recent reviews and filterable by vehicle type and model size; no license file.
- **[AutoVision](https://github.com/mehdiacho/AutoVision)** — Shadow-mode vision pipeline (Python, MIT) that runs openpilot's `driving_supercombo.onnx` alongside YOLO26s object tracking on a PC GPU, fed by an Android phone camera or the MetaDrive simulator; advisory only, with no control of a real car.
- **[openpilot_autoware](https://github.com/Max-Bin/openpilot_autoware)** — Runs openpilot's end-to-end driving model (Scarab or Springbok from openpilot 1.0) as a ROS 2 node on an Autoware vehicle: one front camera in, a planned trajectory out, no comma device needed (Python, Apache-2.0). Shadow mode only; not validated for vehicle control.
- **[Peugeot Expert K0 steering logs](https://github.com/48mc2npv9m-dot/expert-k0-logs)** — Privacy-cleaned steering log fragments (CC-BY-4.0) from an openpilot port for the Peugeot Expert K0 facelift (automatic, factory ACC), across five versions of the port so the effect of its steering limits can be compared.
- **[openpilot-gta6](https://github.com/hypery11/openpilot-gta6)** — openpilot drives Grand Theft Auto VI from the video alone: a PS5 Remote Play stream on an Apple-silicon Mac is re-projected into a virtual windshield camera, and openpilot's steering and speed commands become controller input. No mods, no game files, no memory reading; story mode only (Python, AGPL-3.0). By the maintainer of this list.

## Docs & learning

- **[docs](https://github.com/optskug/docs)** — Guides and history for openpilot on Toyota/Lexus/Subaru and more.
- **[docs](https://github.com/ophwug/docs)** — Unofficial docs of fixes and tweaks for comma devices.
- **[comma-wiki-cn](https://github.com/12kv/comma-wiki-cn)** — Chinese-language comma / openpilot wiki.
- **[dragonpilot_wiki](https://github.com/dragonpilot/dragonpilot_wiki)** — dragonpilot wiki.
- **[Sunnylink Wiki](https://github.com/vinnie291/sunnylink-wiki)** — Community-driven wiki at sunnylink.wiki for sunnypilot: an encyclopedia of its settings, toggles, supported cars and driving models, plus an interactive 3D driving simulator, a telemetry replay analyzer and a configuration consultant.
- **[Stop Sign Guide](https://github.com/alanbixby/stopsign)** — Interactive community guide (live at alphalong.bxb.gg) for checking whether a car can stop for stop signs and red lights automatically on openpilot, sunnypilot or StarPilot, with a step-by-step walkthrough of enabling Alpha Longitudinal on a comma four using real 1:1 device recordings; not affiliated with comma.ai, sunnypilot or StarPilot, and it warns detection can miss stops.

## Closed-source / commercial (for reference)

- **[comma.ai shop](https://comma.ai/shop)** — Official comma devices and harnesses.
- **[comma Discord](https://discord.comma.ai)** — Main community chat.

## Related lists

- [alteredorange/awesome-openpilot](https://github.com/alteredorange/awesome-openpilot) — Earlier list, inactive since 2023.
- [Awesome](https://github.com/sindresorhus/awesome)

## Contributing

Open a PR or issue. One line per entry, open-source and on-topic, link to the repo, no star counts. Closed-source/commercial only in the reference section.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full rules, or [suggest a project](https://github.com/hypery11/awesome-openpilot/issues/new?template=suggest-project.yml) with the issue form.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright to this work.
