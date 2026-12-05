# Mooncake Community & Support

Welcome to the official community repository for **Mooncake**, the high-performance remote desktop client for iPhone and iPad tailored for macOS and Linux workstations.

This repository serves as the public hub for issue tracking, feature requests, setup documentation, and release notes.

---

## What is Mooncake?

Mooncake is a low-latency remote desktop streaming client for iOS and iPadOS. It connects directly to your own self-hosted [Sunshine](https://github.com/LizardByte/Sunshine) server over your local network using the open GameStream protocol.

### Key Highlights
- **Hardware Keyboard Support:** Full forwarding of iPadOS Command chords (`Cmd+Tab`, `Cmd+Space`, `Cmd+C`, `Cmd+V`, etc.) directly to your remote desktop.
- **Bi-Directional Microphone Forwarding:** Low-latency 48 kHz Opus microphone audio streaming directly to your remote workstation (e.g., into BlackHole 2ch on macOS for TypeWhisper/dictation or PulseAudio null sinks on Linux), opt-in per stream.
- **Privacy First:** Zero accounts, zero analytics, zero external servers. Your stream stays strictly between your mobile device and your desktop on your own network.

---

## Reporting Issues & Feedback

We welcome bug reports and feature requests:
- **[Open an Issue](https://github.com/RooseveltAdvisors/mooncake-community/issues/new/choose)** to report bugs, crashes, or suggest enhancements.
- Please include your device model, iOS version, host operating system (macOS / Linux), and Sunshine version when submitting bug reports.

---

## Setup & Quick Start

1. Install and run [Sunshine](https://github.com/LizardByte/Sunshine) on your host Mac or Linux machine.
2. Open Mooncake on your iPhone or iPad connected to the same local network.
3. Tap your discovered host computer (or tap `+` to add by local IP).
4. Enter the 4-digit PIN in the Sunshine Web UI under the PIN pairing prompt.
5. Tap **Desktop** to start streaming.

---

## Documentation & Privacy

- [Privacy Policy](PRIVACY.txt)
- Demonstration video asset: [v9.0.2 Release](https://github.com/RooseveltAdvisors/mooncake-community/releases/tag/v9.0.2)
