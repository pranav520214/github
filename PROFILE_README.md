# Pranav Kumar Mishra

**Student researcher & engineer building local AI systems, embedded autonomy, civic technology, and creative tools.**

I work across the boundary between software and physical systems: local inference, speech interfaces, desktop tooling, embedded control, and human-centered AI. My projects are usually built as end-to-end prototypes with an emphasis on clear architecture, reproducibility, failure modes, and practical constraints.

## Current Focus

- **Local AI & speech systems** — efficient on-device ASR, prompt transformation, privacy-preserving desktop inference.
- **Embedded autonomy** — sensing, control, telemetry, and human-in-the-loop interfaces for ESP32-class systems.
- **AI-native creative tooling** — local-first video and media workflows that combine deterministic editing with AI assistance.
- **Civic technology** — interfaces and AI-assisted systems for public-service reporting, regional information, and community workflows.

## Selected Work

| Project | What it explores | Status |
|---|---|---|
| [LocalFlow](https://github.com/pranav520214/LocalFlow) | Windows-local voice dictation and prompt refinement using Nemotron ASR + Qwen through native local runtimes | Active prototype |
| [Aether-Studio](https://github.com/pranav520214/Aether-Studio) | Local-first AI video production architecture spanning Tauri/Rust, React, Python AI services, and FFmpeg | Architecture + UI research |
| [AUTOSTABI](https://github.com/pranav520214/autostabi-esp32-mpu6500-flight-stabilizer) | ESP32 fixed-wing stabilization with MPU6500 sensing, IBus input, servo mixing, telemetry, and browser ground station | Hardware/firmware prototype |
| [CivicDex / Community Hero](https://github.com/pranav520214/COMMUNITY-HERO-V1.1) | Hyperlocal civic reporting with AI-assisted verification, prioritization, mapping, and workflow support | Hackathon prototype |
| [Bharat One](https://github.com/pranav520214/Bharat-One-) | State-aware civic/information interface with regional design systems and AI-assisted navigation concepts | Design prototype |
| [VID-ED](https://github.com/pranav520214/VID-ED) | Local AI-assisted video-editing concept using FFmpeg, speech, vision, and agent-based edit planning | Early-stage prototype |

## Engineering Principles

1. **Local-first when practical.** Sensitive inputs should not need to leave the user's machine for routine inference.
2. **Deterministic systems around probabilistic models.** AI outputs should sit behind validation, explicit state, and recoverable workflows.
3. **State limitations clearly.** A prototype should not be documented as a production system.
4. **Measure before optimizing.** Latency, memory use, failure cases, and reproducibility matter more than headline claims.
5. **Build across the stack.** I prefer understanding the interface between hardware, native runtimes, application code, models, and the user experience.

## Technical Areas

`C++` · `Rust` · `Python` · `TypeScript` · `React` · `Tauri` · `Electron` · `ESP32` · `FFmpeg` · `llama.cpp` · local ASR · computer vision · telemetry · embedded control

## Repository Guide

My public repositories include finished experiments, active prototypes, and older exploratory work. For a fast review, start with:

1. **LocalFlow** — strongest current local-AI desktop project.
2. **AUTOSTABI** — embedded systems + controls + telemetry.
3. **Aether-Studio** — system architecture and AI-native creative tooling.
4. **CivicDex / Community Hero** — applied civic AI.
5. **Bharat One** — product/design systems exploration.
6. **VID-ED** — earlier local AI video-editing direction.

## What I Care About in Reviews

I value technical feedback on architecture, model/system boundaries, evaluation methodology, embedded reliability, security assumptions, and whether a prototype's documented claims are actually supported by the implementation.

---

*This profile intentionally distinguishes implemented features from planned work. Project READMEs contain the current scope, limitations, and setup details for each repository.*