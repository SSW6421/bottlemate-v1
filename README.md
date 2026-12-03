# Bottle Mate V1.0 — Adaptive Hydration Monitoring System

The first-generation smart desktop water bottle base built around an **ATmega328P microcontroller** running **bare-metal AVR Assembly firmware**, custom two-layer electronics, **24-bit HX711** load-cell weight sensing, and laser-cut / heat-formed acrylic mechanics.

<p align="center">
  <img src="media/2.jpeg" alt="Bottle Mate V1.0 smart hydration base close-up with front display and bottle platform" width="720" />
</p>

- **Category:** Embedded Systems & Smart Consumer Electronics (`AVR Assembly · Custom PCB · Product Design`)
- **Project Type:** Embedded Hardware Product Development (`V1.0 – Completed Prototype`)
- **Successor Version:** [BottleMate V2.0 (`SSW6421/bottlemate-v2`)](https://github.com/SSW6421/bottlemate-v2)
- **Team:** S.S. Vitharana, S.L. Adams, H.A.O.I.A. Hettiarachchi (Department of EEE, University of Peradeniya)
- **Portfolio Showcase:** https://ssw6421.github.io/sithum-vitharana-portfolio/

---

## Overview

Instead of relying on rigid timer-based reminders, **Bottle Mate V1.0** monitors **actual water consumption** from the bottle resting on its base and dynamically adapts reminder intervals based on drinking patterns and ambient temperature.

Designed from bare-metal register level upward, V1.0 served as the hardware and algorithmic foundation for [BottleMate V2.0](https://github.com/SSW6421/bottlemate-v2).

---

## Architecture & Technical Highlights

| Subsystem | Implementation |
|---|---|
| **Microcontroller** | **ATmega328P** (`16 MHz`) with interrupt-driven execution & deep-sleep power management |
| **Firmware** | Written entirely in bare-metal **AVR Assembly** for direct timing and hardware register control |
| **Weight Sensing** | **HX711** 24-bit ADC load-cell front end with noise-filtered signal processing |
| **Reminder Logic** | Dynamic adaptive hydration intervals factoring measured intake + ambient temperature |
| **Local UI** | Integrated front OLED/LCD display readout + tactile status controls |
| **Electronics & PCB** | Custom ring-shaped **two-layer PCB** designed and fabricated in-house to maximise internal space |
| **Mechanical Enclosure** | 3D-modelled desktop cone housing crafted with laser-cut & heat-formed acrylic + compact ring integration |

---

## Design & Manufacturing

1. **Concept & 3D CAD:** Initiated from hand-drawn sketches and refined in **Fusion 360 / Onshape** into an ergonomic sloped circular base (`media/4.jpg`).
2. **In-House Ring PCB:** A custom two-layer circuit board was shaped to hug the circular internal cavity around the bottle platform (`media/4.jpg`).
3. **Physical Fabrication:** Built from laser-cut top plates (`PLACE YOUR BOTTLE HERE`), heat-formed curved acrylic / printed housing, and front-mounted display module (`media/2.jpeg`, `media/5.jpeg`).

---

## Prototype Gallery

| Assembled Smart Base Close-Up (`2.jpeg`) | Engineering Workbench & CAD Model (`3.jpeg`) |
|---|---|
| ![Assembled unit close-up](media/2.jpeg) | ![Workbench and CAD setup](media/3.jpeg) |

| Prototype Overview at DEEE Lab (`1.jpeg`) | Build, Internal Ring Electronics & Bottle Test (`4.jpg`) |
|---|---|
| ![Lab prototype setup](media/1.jpeg) | ![CAD, weighing test, and internal PCB ring](media/4.jpg) |

| Active OLED Display & Base (`5.jpeg`) | Development & CAD Bring-Up (`6.jpeg`) |
|---|---|
| ![Base close-up on bench](media/5.jpeg) | ![CAD and embedded testing](media/6.jpeg) |

| Team with Bottle Mate V1.0 (`7.jpeg`) |
|---|
| ![Team at DEEE Lab](media/7.jpeg) |

---

## Technologies

`ATmega328P` · `AVR Assembly` · `HX711 (24-bit ADC)` · `Embedded Systems` · `Interrupt-Driven Firmware` · `Low-Power Sleep Modes` · `Signal Filtering` · `Two-Layer PCB Design` · `Fusion 360 / 3D CAD` · `Laser Cutting & Acrylic Fabrication`
