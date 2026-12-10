---
title: "Projects"
layout: single
author_profile: true
permalink: /projects/
lang: en
page_id: projects
---

## Research

**[FYP: FDTD Simulation Workbench (parameterised simulation automation)](https://github.com/lithos-cn/FYP-Scripting_methodologies_to_automate_FDTD_Solutions_tasks)**

My final year project. A local web workbench that turns an existing model plus an Excel parameter table into a configurable, reproducible pipeline: plan, prepare and solve, extract results, then analyse batches. In a controlled test on the same model, the time per parameter point fell to about a quarter for the automated route rather than manual (about 132 s by hand against about 34 s through the workbench). Ships with three demos (thin-film solve, RAND / GA / PSO optimisation, geometry-only template). Windows only, built on Ansys Lumerical 2024 R2.

**[8 GHz SIW Slot Antenna — design, simulation and report](https://github.com/lithos-cn/siw-slot-antenna-hfss)**

A substrate integrated waveguide (SIW) slot antenna for X-band radar at 8 GHz: two longitudinal slots on Rogers RT/duroid 5880 (εᵣ = 2.2, 0.508 mm), fed by a 50 Ω microstrip line through a tapered transition, with HFSS parametric optimisation. Simulated results: 8 GHz centre frequency, S₁₁ down to −18.2 dB, a 233.8 MHz (2.92%) −10 dB band, 5.94 dBi peak total gain and 96.45% radiation efficiency. The repository holds the 35-page report, the five result figures from Section 5, and the single HFSS project file that produced them.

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
