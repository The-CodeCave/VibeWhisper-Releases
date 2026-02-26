<div align="center">

<img src="images/VWLogoCropped.png" alt="VibeWhisper" width="400" />

### Voice-to-text for macOS. One-time purchase.

Hold a key, speak, release — transcribed text appears in any focused text field.
Powered by OpenAI Whisper. No subscription.

Built by <a href="https://x.com/AleksDoesCode"><img src="https://img.shields.io/badge/𝕏-@AleksDoesCode-000?style=flat&logo=x&logoColor=white" alt="@AleksDoesCode on X" /></a>

[Website](https://vibewhisper.dev) · [Download](https://github.com/The-CodeCave/VibeWhisper-Releases/releases/latest) · [Features](https://vibewhisper.dev/features) · [Pricing](https://vibewhisper.dev/pricing)

[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-blue)](#requirements)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](#license)
[![Latest Release](https://img.shields.io/github/v/release/The-CodeCave/VibeWhisper-Releases)](https://github.com/The-CodeCave/VibeWhisper-Releases/releases/latest)

<img src="images/screenshot.png" alt="VibeWhisper Settings" width="420" />

</div>

---

## How It Works

1. **Hold** your configured shortcut key (default: Right Command)
2. **Speak** naturally — at your normal pace
3. **Release** — transcribed text is injected into the focused text field

Works in any macOS application: VS Code, IntelliJ, Xcode, Terminal, Slack, Notion, Obsidian, Mail, Safari, Chrome — if you can type in it, you can dictate into it.

## Installation

1. **Download** the latest `.dmg` from [GitHub Releases](https://github.com/The-CodeCave/VibeWhisper-Releases/releases/latest)
2. **Drag** VibeWhisper into your Applications folder
3. **Launch** the app — it appears as an icon in the menu bar
4. **Grant permissions** when prompted:
   - Microphone access
   - Accessibility access (System Settings → Privacy & Security → Accessibility)
5. **Enter your OpenAI API key** in Settings
6. **Done** — hold your shortcut key and start dictating

## Features

| | |
|---|---|
| **Global Push-to-Talk** | System-wide shortcut that works in any application. Fully configurable. |
| **OpenAI Whisper** | Accurate, low-latency transcription with support for 99+ languages. |
| **Direct Text Injection** | Text inserted via macOS Accessibility API — no clipboard hijacking. |
| **Secure Keychain Storage** | Your API key is stored in macOS Keychain. Never leaves your machine. |
| **Menu Bar App** | Lightweight, always available, zero overhead. No Dock icon. |
| **Zero Telemetry** | No data collection, no tracking, no analytics. |

## Why VibeWhisper?

**No subscription.** Most voice-to-text tools charge $10–20/month by running proxy servers that relay your audio and mark up the cost. VibeWhisper sends audio directly from your Mac to the OpenAI Whisper API using your own key. No middleman. No markup.

**You pay $19 once.** We have no per-user infrastructure costs, so there is no reason to charge you monthly. All future updates included.

**Your actual API cost:** OpenAI Whisper charges ~$0.006/min of audio.

| Usage | Monthly API Cost |
|-------|-----------------|
| Light (5 min/day) | ~$0.90 |
| Moderate (15 min/day) | ~$2.70 |
| Heavy (30 min/day) | ~$5.40 |

Compare that to $10–20/month for subscription tools — and VibeWhisper has no app fee after the one-time purchase.

## Use Cases

- **Vibecoding** — Dictate prompts to Claude, Copilot, or Cursor without leaving your IDE
- **Documentation** — Draft READMEs, API docs, and architecture notes by voice
- **Messages & Emails** — Compose Slack messages, emails, and PR descriptions hands-free
- **Quick Notes** — Capture ideas in Obsidian, Apple Notes, or any text field instantly

## Requirements

- macOS 14 (Sonoma) or later
- An [OpenAI API key](https://platform.openai.com/api-keys)
- Microphone access
- Accessibility permission

## Privacy

- Audio goes **directly** from your Mac to the OpenAI API. No VibeWhisper servers involved.
- Your API key is stored in macOS Keychain — never transmitted to us.
- Zero telemetry. Zero tracking. Zero analytics.
- No transcript persistence by default.

## Support

Having issues or questions? Reach out at **[jovanovic@thecodecave.de](mailto:jovanovic@thecodecave.de)**.

## Links

- **Website:** [vibewhisper.dev](https://vibewhisper.dev)
- **Download:** [Latest Release](https://github.com/The-CodeCave/VibeWhisper-Releases/releases/latest)
- **Blog:** [vibewhisper.dev/blog](https://vibewhisper.dev/blog)

## License

VibeWhisper is proprietary software by [The CodeCave GmbH](https://thecodecave.com). The application is distributed as a signed and notarized macOS binary. See [vibewhisper.dev/pricing](https://vibewhisper.dev/pricing) for licensing details.

---

<div align="center">

<a href="https://x.com/AleksDoesCode"><img src="images/devselfie.png" alt="Aleks Jovanovic" width="80" style="border-radius:50%;" /></a>

Built by **[Aleks Jovanovic](https://x.com/AleksDoesCode)** · Follow me on **[𝕏](https://x.com/AleksDoesCode)** for updates

**[Download VibeWhisper](https://vibewhisper.dev)**

One-time purchase. No subscription. Own it forever.

</div>
