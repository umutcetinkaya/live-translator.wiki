# Quick Start

This page assumes Live Translator is installed. If not, see [Installation](Installation).

## First run

1. Launch the app. A floating panel appears and a 🌐 icon shows up in the menu bar. There is no Dock icon: it is a menu bar app.
2. Select the **source language** (what is being spoken) and the **target language** (what you want to read and hear).
3. Play any audio: a video, a podcast, a meeting.
4. The first time, wait for the translation model to download. The panel shows the progress (for example `⬇️ Downloading free translation model… 42%`). Recognised speech keeps showing meanwhile. When the model is ready the panel says `✅ Translation model ready, translating now`.
5. Translations appear in real time and are read aloud.
6. Open **⚙ Settings** to change the model or voice, or to add your own API key.

Speech that piled up while the model was downloading is skipped, so the translation starts from the current moment instead of minutes behind.

If nothing is playing, the panel shows `No audio detected` with a hint to play or focus your audio source.

## Choosing languages

Use the two dropdowns at the top of the panel. The left one is the spoken language, the right one is the language you want. Changing either one clears the current translation and starts fresh.

Recognition quality depends on picking the language that is actually spoken. See [Languages](Languages) for the full list and for on-device speech recognition.

## The panel

The panel is dark, always on top and draggable. The top line shows the original speech as it is recognised. Below it, each finished sentence is translated once and stays put. The newest translation is highlighted, and with speech on it is read aloud.

| Control | Action |
|---------|--------|
| Source / Target dropdowns | Change languages |
| 🔊 Voice, provider, volume | Live voice controls above the translation |
| ⚙ Settings | Provider, model, voice, API keys |
| TTS Off / On | Toggle text-to-speech (remembered between launches) |
| Clear | Reset translation history |
| ✕ | Quit |
| Menu bar 🌐 | Pause, Show/Hide, Quit |

### Live voice controls

The bar above the translation changes sound without opening Settings:

- **🔊 Voice**: turns speech on or off (same as the TTS button).
- **Voice provider**: System, Piper, OpenAI or Gemini. If the new provider cannot start (for example a missing key), the previous voice stays.
- **Voice** slider: how loud the spoken translation is rendered.
- **System** slider: the macOS output volume. macOS has no per-app volume, so this is the only way to balance the source against the translation from inside the app.

## Settings

**⚙ Settings** has three sections:

- **Translation**: provider (On-device (free), OpenAI, Google Gemini, Anthropic Claude), API key fields, and model. For on-device models it shows whether the model is downloaded and offers **Delete model**.
- **Text-to-Speech**: voice provider, the system voice or OpenAI voice, and speed.
- **Realtime**: the realtime audio mode toggle (OpenAI only). See [Cloud Providers](Cloud-Providers).

Press **Save** to apply. Saving also retries a failed model download.

## Menu bar

Click 🌐 in the menu bar:

| Item | What it does |
|------|--------------|
| ⬆ Update to x.y.z… | Only appears when a newer release exists. Opens the release page. |
| Pause / Resume | Stops or restarts audio capture. While paused the icon shows ⏸. |
| Show/Hide Window | Shows or hides the panel. |
| Quit | Quits the app. |

While the menu is open, Pause, Show/Hide Window and Quit respond to ⌘T, ⌘O and ⌘Q.

## Next steps

- Get a more natural voice: [Voices](Voices)
- Pick a bigger or smaller model: [On-Device Models](On-Device-Models)
- Something not working: [Troubleshooting](Troubleshooting)
