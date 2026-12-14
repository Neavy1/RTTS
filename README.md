<div align="center">

# RTTS · Radio-to-Text Transcription System

**Tablet app that transcribes pilot ↔ control tower radio in real time, fully offline: no internet, no cloud, no GPU.**

![Kotlin](https://img.shields.io/badge/Kotlin_Multiplatform-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper_via_sherpa--onnx-412991?style=flat-square)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)

</div>

## Why

Radio calls are short, fast and noisy, and a missed instruction matters. RTTS turns what is heard on the radio into text on the tablet as it happens, so it can be read again, replayed and marked, without sending any audio outside the device.

## What it does

- **100 % on-device speech-to-text:** Whisper `small` (int8) through sherpa-onnx / ONNX Runtime, with Silero VAD to cut each transmission.
- **Live pipeline:** `audio → PCM → 16 kHz mono → VAD → Whisper → Room → live UI`, running as a foreground service.
- **Made for the cockpit:** night and day themes, "what I'm hearing", "latest for me", marks, stable call signs from a radiotelephony catalog and data extracted from each instruction.
- **Honest output:** marks `[INAUDIBLE]` instead of inventing text, plus a hallucination check.
- **Replay:** listen to any transcribed segment, or to the original audio while it is being transcribed.
- **English and Spanish** interface, switchable instantly.

## Measured, not guessed

Audited with real radio audio before deciding the engine (emulator, x86_64):

| Model | Real-time factor | Peak RAM | Load time | Quality on ATC phrases |
|---|---|---|---|---|
| tiny | 0.04x | 482 MB | 1.1 s | Low (hallucinates) |
| base | 0.07x | 602 MB | 3.8 s | Medium |
| **small** (in use) | 0.35x | 970 MB | 18.6 s | High |

97 % of the time is Whisper inference, so future speed work targets the model, not the audio pipeline. A built-in benchmark runner reproduces these numbers.

## Architecture

```
rtts-app/
  shared/   Kotlin Multiplatform: AudioSource, SttEngine and AuthRepository contracts, Compose UI
            androidMain: SherpaOnnxSttEngine (the only class that knows sherpa-onnx), audio sources, Room
            iosMain: stubs for the iPad target
  app/      Android shell: foreground service, live transcript screen, benchmark runner
spike-android/   phase-0 validation spike (reference only)
```

## Status

Working end to end on Android (Pixel Tablet emulator, Android 14). Next: validation on a physical ARM tablet and the iPad (iOS) build.

---

Full engineering log, decisions and audit details (Spanish): [README.es.md](README.es.md) · Author: [José Alejandro Salazar](https://neavy1.github.io/)
