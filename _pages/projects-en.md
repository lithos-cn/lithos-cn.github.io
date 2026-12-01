---
title: "Projects"
layout: single
author_profile: true
permalink: /projects/
lang: en
page_id: projects
---

## Research

**[FYP: Parameterized FDTD Simulation Automation for Photonic Devices](https://github.com/lithos-cn/FYP-Scripting_methodologies_to_automate_FDTD_Solutions_tasks)**

My final year project. Using Ansys Lumerical FDTD's built-in scripting to turn modelling, prepare-only, solving, metric extraction and reporting into a configurable, reproducible workflow that stops on error and keeps the evidence, with a local engineering workbench on top (parameter tables, runs, history and result comparison). Two physically independent devices validate the shared infrastructure: a nanohole array converted into a parameterized template (`radius`, `thickness`), and a Y-branch waveguide splitter with 12 completed cases whose worst in-band guided-mode transmission is 86.8% — short of the 90% target, recorded as provisional rather than smoothed over. The repository holds the code, models and selected run reports; 7 GB of solver output and reference material stay local.

**[8 GHz SIW Slot Antenna (HFSS Models)](https://github.com/lithos-cn/siw-slot-antenna-hfss)**

Saved Ansys HFSS projects for a substrate integrated waveguide (SIW) slot-antenna design study targeting 8 GHz, keeping seven project revisions.

---

## Coursework

**[Ultrasonic-triggered LoRa Telemetry with a Battery-backed RTC](https://github.com/lithos-cn/tdps-lora-rtc)**

The subsystem I owned in the TDPS autonomous-car course project (Team 92, UESTC Glasgow College): while the car passes under a 50 cm arch it reports the time of day, team number and name, and the elapsed race time over LoRa. Covers the EWM22A LoRa link (STM32F411 over USART6), HC-SR04 arch detection, and a CR2032 / LSE real-time clock that keeps the transmitted time correct after power-off.

**[Smart Locker Monitoring (Mbed)](https://github.com/lithos-cn/smart-locker-mbed)**

A two-person embedded processors course project on a NUCLEO-L432KC with an ADXL345 accelerometer and TMP102 temperature sensor: button-sequence entry, temperature and movement alerts.

**[Embedded Processors Labs](https://github.com/lithos-cn/embedded-processors-labs)**

Selected NUCLEO-L432KC coursework: button-controlled LED brightness, ARM assembly and PWM, ADXL345 over SPI, TMP102 over I2C.

**[STOP Sign Detection (MATLAB)](https://github.com/lithos-cn/stop-sign-detection-matlab)**

A digital image processing team project using classical methods to locate a STOP sign, estimate its eight vertices, and report a normalized cross-correlation matching score.

---

## Web

**[Rehearsal Room Booking Mini Program](https://github.com/lithos-cn/rehearsal-booking)**

A WeChat mini program built for Shuyin Music: students pick a date, see available slots and book online, while staff review or cancel bookings and lock unavailable slots from a back office. Stack: WeChat mini program frontend, Cloudflare Workers and D1 (SQLite) — the backend runs inside Cloudflare's free tier, so there is no server cost. Includes WeChat login, JWT auth, subscription-message notifications, and two staff permission levels (operator and admin).

**[Subtractive Synth (browser)](https://github.com/lithos-cn/subtractive-synth-demo)**

A single-file, dependency-free browser synthesizer built on the Web Audio API: oscillator, filter, ADSR envelope, patchable LFO modulation, overdrive and delay, with a triggered oscilloscope and spectrum display. [Play it here](https://lithos-cn.github.io/subtractive-synth-demo/).

---

More code on [GitHub](https://github.com/lithos-cn).
