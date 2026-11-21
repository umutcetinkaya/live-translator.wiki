# Configuration

Settings are stored in `~/.live-translator.json` and can be changed from the in-app **⚙ Settings** panel. Editing the file by hand is optional. Quit the app before editing it, because the app rewrites the file when you save Settings, change languages or toggle speech.

## A fresh install

A fresh install looks like this:

```json
{
  "translation_provider": "local",
  "model": "mlx-community/translategemma-4b-it-8bit",
  "source_locale": "en-US",
  "target_lang": "tr",
  "tts_provider": "system",
  "tts_enabled": true,
  "tts_speed": 1.0,
  "realtime_mode": false,
  "check_for_updates": true,
  "openai_api_key": "",
  "gemini_api_key": "",
  "anthropic_api_key": ""
}
```

On a Mac with less than 16 GB of memory, `model` is `mlx-community/translategemma-4b-it-4bit` instead. If the free mode cannot run on the Mac, a fresh install keeps the cloud defaults from the table below (`openai`, `gpt-6-luna`, `piper`) with speech on.

## All keys

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `translation_provider` | string | `"openai"`; `"local"` on a fresh install where the free mode runs | Translation engine: `local` (on-device), `openai`, `gemini` or `claude`. |
| `model` | string | `"gpt-6-luna"`; on a fresh install the on-device model for your memory | Model ID. Must belong to the provider (see [Cloud Providers](Cloud-Providers) and [On-Device Models](On-Device-Models)). Retired models move to their successor; unknown ones fall back to the provider default. |
| `openai_api_key` | string | `""` | OpenAI key, for translation, OpenAI voices and realtime mode. |
| `gemini_api_key` | string | `""` | Gemini key, for translation and Gemini voices. |
| `anthropic_api_key` | string | `""` | Anthropic key, for Claude translation. |
| `source_locale` | string | `"en-US"` | Spoken language, as a locale from [Languages](Languages) (for example `ja-JP`). |
| `source_lang` | string | `"en"` | Not set by the panel. The spoken language comes from `source_locale`. |
| `target_lang` | string | `"tr"` | Target language code from [Languages](Languages) (for example `de`). |
| `tts_provider` | string | `"piper"`; `"system"` on a fresh install where the free mode runs | Voice provider: `system`, `piper`, `openai` or `gemini`. |
| `tts_voice` | string | `"marin"` | OpenAI voice name. Old names are mapped (nova to marin, onyx to cedar, fable to verse). |
| `tts_voice_system` | string | not set (`""`) | Identifier of the chosen macOS voice. Empty means "Best available". Written by Settings. |
| `tts_speed` | number | `1.0` | Speech speed. The Settings slider covers 0.5 to 2.0. OpenAI caps it at 1.5. |
| `tts_enabled` | boolean | `false`; `true` on a fresh install | Whether translations are read aloud. Remembered when you toggle TTS. |
| `speech_level` | number | not set (`0.92`) | Starting loudness of the spoken translation, 0.0 to 1.0. The panel's Voice slider changes it live but does not save it. |
| `realtime_mode` | boolean | `false` | Stream audio to OpenAI's Realtime Translation model. Settings only saves `true` with the OpenAI provider. Takes effect after a restart. |
| `check_for_updates` | boolean | `true` | Ask GitHub once per launch whether a newer release exists. |

## Notes

- **Missing keys** are filled in with the defaults above.
- **A file without `translation_provider`** is treated as a config from before the free mode existed. The provider is then inferred from whichever API key is present (OpenAI, then Gemini, then Anthropic), and speech starts off, so an update never turns on paid voices unasked. If you write the file by hand, always set `translation_provider`.
- **No file at all** means a fresh install, with the defaults shown at the top.
- If the file cannot be read as JSON, the app starts as if it were an empty older config: OpenAI provider, speech off.
- API keys are stored in plain text in this file. Keep it private. See [Privacy](Privacy).
- Downloaded models live in `~/Library/Application Support/LiveTranslator/models`. This path is not configurable.
