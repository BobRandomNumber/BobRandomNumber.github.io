# DEAD CHANNEL

> **A DRONE RIOT IN FIVE MOVEMENTS.**  
> *Nothing here is recorded. Every waveform is built live from nothing.*

**[▶ TUNE IN LIVE](https://bobrandomnumber.github.io/dead_channel/)**

[![DEAD CHANNEL](preview.png)](https://bobrandomnumber.github.io/dead_channel/)

**DEAD CHANNEL** is a single-file, zero-dependency generative audiovisual piece built with the **Web Audio API** and **HTML5 Canvas**. Every drum hit, sub-bass line, waveshaper distortion curve, and echo trail is synthesized live in your browser, driving frame-synced canvas visuals through an internal audio event queue.

---

## Background

This project was created while experimenting with running **Qwen4** locally, exploring what could be built as a single, self-contained generative audiovisual HTML file.

---

## The Five-Movement Arc

In **AUTO** mode, each 52-second cycle moves through five intensity phases before morphing into the next style and visual mode:

1. **SWELL** (`0–6s`) — The detuned multi-partial drone rises out of silence.
2. **RISE** (`6–26s`) — Kick, percussion, and bass lock in as BPM and drive steadily climb.
3. **PEAK** (`26–40s`) — Full overdrive, wide filters, maximum tempo, and peak visual intensity.
4. **COLLAPSE** (`40–48s`) — Rhythm drops out and the master lowpass filter closes down.
5. **MORPH** (`48–52s`) — A resonant noise sweep bridges the signal into the next movement.

---

## Why It Sounds Different Every Time

Because nothing is pre-recorded or fixed to static loops, every session plays out slightly differently:

* **Probabilistic rhythm & bass:** Drum hits, extra accents, offbeat fills, and bass note intervals are chosen dynamically on the fly based on weighted probabilities that scale with the current movement's intensity.
* **Live synth micro-variations:** Individual hits randomize parameters like filter cutoff frequencies, decay, pitch sweep, and gain, while free-running LFOs slowly drift the drone's detuned partials out of phase with the beat.

---

## Technical Notes

* **Single-file architecture:** Pure vanilla HTML, CSS, and JavaScript—no build tools, frameworks, or audio samples.
* **Audio-visual sync:** The sequencer schedules Web Audio events slightly ahead of time and pushes timestamps to an event queue consumed by `requestAnimationFrame`, keeping visual pulses aligned with what you hear.
* **Adaptive performance & accessibility:** Includes an automatic frame-time watchdog that scales particle/bar/slice counts on slower devices, tab-visibility clock recovery, and support for `prefers-reduced-motion: reduce` (disabling strobes, screen shake, and tearing).

---

## Running Locally

Because everything lives in a single HTML file with no external assets or backend requirements, simply download `index.html` and open it directly in any modern web browser.

---

## License

This project is open source under the [MIT License](LICENSE).
