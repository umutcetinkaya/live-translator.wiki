# Languages

Live Translator supports 14 spoken (source) languages and 14 target languages. Any source can be translated into any target.

## Spoken languages (source)

The source language tells Apple's speech recognition what to listen for.

| Language | Locale |
|----------|--------|
| English | `en-US` |
| German | `de-DE` |
| French | `fr-FR` |
| Spanish | `es-ES` |
| Italian | `it-IT` |
| Japanese | `ja-JP` |
| Chinese | `zh-CN` |
| Korean | `ko-KR` |
| Russian | `ru-RU` |
| Arabic | `ar-SA` |
| Portuguese | `pt-BR` |
| Turkish | `tr-TR` |
| Dutch | `nl-NL` |
| Polish | `pl-PL` |

Turkish, Dutch and Polish were added as spoken languages in 0.2.3.

## Target languages

The target list shows each language in its own name.

| In the menu | Language | Code | Piper voice |
|-------------|----------|------|-------------|
| Türkçe | Turkish | `tr` | yes |
| English | English | `en` | yes |
| Deutsch | German | `de` | yes |
| Français | French | `fr` | yes |
| Español | Spanish | `es` | yes |
| Italiano | Italian | `it` | yes |
| 日本語 | Japanese | `ja` | no |
| 中文 | Chinese | `zh` | yes |
| 한국어 | Korean | `ko` | no |
| Русский | Russian | `ru` | yes |
| العربية | Arabic | `ar` | yes |
| Português | Portuguese | `pt` | yes |
| Nederlands | Dutch | `nl` | yes |
| Polski | Polish | `pl` | yes |

Dutch and Polish were added as targets in 0.2.3. The system voice, OpenAI and Gemini voices can be used for every target. Piper has no voice for Japanese and Korean. See [Voices](Voices).

## Speech recognition: on your Mac or on Apple's servers

Live Translator uses Apple's speech recognition and asks for it to run on-device whenever your Mac has the dictation model for that language.

- **English** usually works on-device out of the box.
- **Other languages**: the on-device model is downloaded when you add the language under **System Settings › Keyboard › Dictation**.
- Until then, Apple's speech service recognises that language over the internet, the same way Siri dictation does.

Translation and voice stay on your Mac either way (in the free mode). See [Privacy](Privacy).

After the translation model is downloaded, the app works offline for every language your Mac recognises on-device.

## Tips

- Pick the language that is actually spoken. Recognition is tuned to the selected locale.
- Changing the source or target language clears the current translation and starts fresh.
- For a better spoken result, install an Enhanced or Premium system voice for your target language. See [Voices](Voices).
- With realtime mode (OpenAI), Apple's speech recognition is not used, and OpenAI detects the source language from the audio. See [Cloud Providers](Cloud-Providers#realtime-mode).
