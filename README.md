# Painting on Water

A versatile utility library for Python, providing optimized helpers for audio processing, system integration, and Ursina Engine development.

## Core Modules

- **Audio**: Cross-platform speaker/mic recording, Linux-specific live mixing (PipeWire/PulseAudio), ALSA suppression, and AI-ready audio packet building.
- **Ursina**: Advanced game engine utilities including transform animators, persistent scene management, specialized camera controllers, and high-fidelity card/entity templates.
- **Pathing & Platform**: Safe recursive file discovery, path validation, and detailed system/distro metadata detection.
- **Security**: Simplified HMAC-SHA256 signing and automated environment-based secret key management.
- **Text & Fast**: Reverse indexing for partial search via ngrams and high-performance datetime/Unix timestamp conversions.
- **Input**: Validated CLI input with regex support and E.164 phone number verification.

## Usage

Everything is accessible via the top-level package:

```python
import painting_on_water as pwt

# Example: Suppress ALSA noise and list devices
pwt.suppress_alsa_warnings()
devices = pwt.list_all_devices()
```