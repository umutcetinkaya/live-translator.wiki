# Releases

Newest first. Every change is listed in the [changelog](https://github.com/umutcetinkaya/live-translator/blob/main/CHANGELOG.md), and downloads are on the [releases page](https://github.com/umutcetinkaya/live-translator/releases).

### 0.2.3 (2026-11-21)

Turkish, Dutch and Polish as spoken languages, Dutch and Polish as target languages (with Piper voices). An update notice in the 🌐 menu when a new release is out; turn it off with `"check_for_updates": false`. Turkish README, and Spanish sentences in the on-device accuracy benchmark.

### 0.2.2 (2026-11-20)

OpenAI voices moved to the Realtime API (`gpt-realtime-2.1-mini`) before OpenAI's older speech models shut down on January 6, 2027. A saved voice moves to its closest match (Nova to Marin, Onyx to Cedar, Fable to Verse). Gemini voices no longer receive the OpenAI voice name.

### 0.2.1 (2026-11-19)

Cloud models updated to GPT-6, Gemini 3.x and Claude 5.5, each asked for the least reasoning it allows. A retired model moves to its successor in the same tier. Gemini voices use Gemini 3.8 Flash-Lite TTS. OpenAI realtime mode always uses `gpt-realtime-translate`.

### 0.2.0 (2026-11-19)

Free by default: on-device translation with TranslateGemma through MLX, and macOS system voices, with no account and no API key. Three models chosen by memory, background download with progress, Anthropic Claude as a provider, live voice controls, sentence-by-sentence translation, on-screen errors. The app and DMG are signed and notarized. See [What's new](https://github.com/umutcetinkaya/live-translator/blob/main/WHATS-NEW.md).

### 0.1.0 (2026-05-20)

Google Gemini as a translation provider. Optional realtime mode that streams audio to OpenAI. Redesigned Settings, clearer error messages, and a "No audio detected" hint.

### 0.0.1 (2026-03-30)

First release: live translation of any audio on the Mac in a floating overlay, ScreenCaptureKit capture, on-device speech recognition, OpenAI translation, Piper or OpenAI voices, setup wizard and in-app settings.
