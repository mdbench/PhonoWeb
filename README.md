# PhonoWeb & RubySurge

PhonoWeb is a lightweight, deployable web application that lets users view, organize, and play local music files directly in a browser. Built on local-first web standards, it eliminates the need for heavy native installations or cloud storage.

The latest version incorporates **RubySurge**—an advanced, self-contained acoustic analysis method that evaluates song performance, room wave superposition, and microphone sweetspots.

---

![PhonoWeb](https://raw.githubusercontent.com/mdbench/PhonoWeb/master/demo.png)

---

## Why PhonoWeb?
The phonograph was the world's first true music player. PhonoWeb brings that direct, uncompromising music playback experience into the modern browser without proprietary lock-in or bloated app store installs.

Browsers are now state-of-the-art runtime environments. Many applications can be written with broader compatibility in fractions of the codebase. PhonoWeb is built around a lightweight, self-contained, offline-capable architecture—providing security, privacy, and simplicity in an era of cloud dependence.

---

## RubySurge: MP3 Room Juncture Grader

While PhonoWeb provides the core media library and player foundation, **RubySurge** is the specialized acoustic evaluation and scoring engine built directly into the codebase (`index.html`). 

RubySurge introduces a quantitative approach to testing track playback quality, room acoustics, and counter-phase superposition in real time.

### PhonoWeb Design Redesign Credit
RubySurge inherits and credits its visual interface directly to the **PhonoWeb Redesign**:
- **Compact, Zero-Dependency Layout:** Single-file HTML/CSS/JS execution running entirely client-side.
- **Deep Obsidian & Neon Aesthetic:** Deep charcoal canvas (`#07090d`, `#0e131b`) accented with glowing ruby-rose (`#f43f5e`), electric cyan (`#00f0ff`), purple (`#a855f7`), and emerald green (`#10b981`).
- **Unified Controls:** Clean panels, status pills, and reactive visualizations scaled for high-density, mobile-friendly viewing.

---

## Core Technical Features of RubySurge

### 1. Acoustic "Ring Juncture" Superposition Modeling
RubySurge analyzes audio files (`.mp3`, `.wav`, `.ogg`, `.flac`, `.m4a`) or synthetic reference tracks to find **Ethel Cain Ring Junctures**—instances where simultaneous high wave crests (`+Ψ`) and deep counter-phase troughs (`−Ψ`) collide inside physical room dimensions:
- **Room Ray-Tracing Propagation:** Models wave paths from the computer/speaker source across adjustable room configurations (`12m × 10m`, `8m × 6m`, `18m × 14m`, `24m × 18m`) using physical speed-of-sound delays ($343.0\text{ m/s}$).
- **RANDU PRNG Ray Distribution:** Uses a classical deterministic pseudo-random bounce algorithm to evaluate diffuse room reflections across $4$ to $24$ reverberation paths.

### 2. Comprehensive Track Grading ($S$ to $F$)
Every evaluated track receives a formal performance score ($0$ to $100$) and letter grade based on:
- Total simultaneous Counter-Phase Ether Cain Ring Junctures detected.
- Temporal hit density (junctures per minute).
- Room coverage percentage across the spatial grid.
- Peak balance ratio between positive and negative wave envelopes.

### 3. Realtime Visual Timelines & 2D Heatmaps
- **2D Room Sweet-Spot Heatmap:** Plots the acoustic grid showing reflection bounce points, high-collision areas, and verified sweetspots.
- **Counter-Phase Waveform Timeline:** Tracks running $+Ψ$ crests vs. $−Ψ$ troughs across the entire track duration.
- **Auditionable Timestamp Log:** Lists exact collision times and room coordinates with 3-second audio snippet previews.

### 4. Mic Sweetspot Confirmation
Users can enable a microphone to confirm physical acoustic sweetspots. When the local environment meets crest, trough, and novelty thresholds, the system logs a confirmed mic hit and computes the listener's optimal standing/listening position relative to the computer.

### 5. Persistent Local Leaderboard
Scores, grades, first-hit timestamps, and mic confirmation totals are stored locally via **IndexedDB** (`RoomJunctureDB`), complete with an on-screen comparative bar chart and JSON data export.

---

## Due-Outs
- Expand UI customizability and theme controls
- Introduce multi-speaker arrangement presets (stereo, 2.1, quad)
- Add hotkey shortcuts for quick playback and marker auditing

## Want to contribute?
Send a pull request.