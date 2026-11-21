# Voices

Live Translator can read each translation aloud. Turn speech on or off with **TTS Off / On** or **🔊 Voice** in the panel. The choice is remembered between launches. New installs start with speech on.

Pick the voice provider in **⚙ Settings › Text-to-Speech**, or switch it live in the bar above the translation.

| Provider | Pros | Cons | Needs |
|----------|------|------|-------|
| **System voice** (default) | Free, offline, instant, every language; natural with Enhanced/Premium voices | Basic voices sound flat until you download a better one | Nothing |
| **Piper** | Free, offline, fast | Robotic voice; downloads the voice for your language on first use | Internet once per language |
| **OpenAI** | Natural voices through the Realtime API (Marin and Cedar recommended, 8 more) | Costs money; speeds above 1.5x are capped | OpenAI API key |
| **Gemini TTS** | Natural voices via Gemini | Costs money | Gemini API key |

Anthropic has no speech API, so there is no Claude voice.

Spoken translations are loudness-normalised so quiet voices are not drowned out by the source. The app's own voice is filtered out of the capture, so there are no feedback loops. If speech falls behind, at most three lines wait in the queue and the oldest waiting line is dropped, so the voice stays close to the picture.

## System voice (default)

Uses the voices built into macOS. Free, offline, instant, in every supported language.

In Settings, **System voice** lists the voices installed for your target language, labelled Premium, Enhanced or Default. **Best available** (the default) picks the highest-quality installed voice automatically.

### Getting Enhanced or Premium voices

macOS ships a basic voice per language. For a much more natural one:

1. Open **System Settings › Accessibility › Spoken Content › System Voice › Manage Voices**.
2. Download an *Enhanced* or *Premium* voice for your target language.
3. Live Translator picks it up automatically, or choose it in Settings.

If no system voice exists for the target language, the panel suggests picking Piper or a cloud voice, or adding one in **System Settings › Accessibility › Spoken Content**.

## Piper

[Piper](https://github.com/rhasspy/piper) is an offline voice. It has one voice per language for Turkish, English, German, French, Spanish, Italian, Chinese, Russian, Arabic, Portuguese, Dutch and Polish. It has no voice for Japanese or Korean; the panel then suggests OpenAI or Gemini.

The packaged app downloads the voice for your target language the first time Piper is used, into `~/Library/Application Support/LiveTranslator/models/piper`. When running from source, `make models` downloads voices into the repository's `models` folder.

The speed setting does not apply to Piper.

## OpenAI voices

OpenAI voices run on the Realtime API with the `gpt-realtime-2.1-mini` model. OpenAI shuts down its previous speech models (`tts-1`, `gpt-4o-mini-tts`) on January 6, 2027, which is why 0.2.2 moved to the Realtime API.

Voices, in the order Settings lists them:

- **Marin** (recommended)
- **Cedar** (recommended)
- Alloy, Ash, Ballad, Coral, Echo, Sage, Shimmer, Verse

A saved voice from the old speech API moves to its closest match:

| Old voice | Now |
|-----------|-----|
| Nova | Marin |
| Onyx | Cedar |
| Fable | Verse |

Any other unknown name falls back to Marin.

**Speed**: the Realtime API accepts 0.25x to 1.5x. The Settings slider goes from 0.5x to 2.0x, so anything above 1.5x is capped at 1.5x for OpenAI.

**Cost**: billed by OpenAI to your API key. The translated text is sent to OpenAI to be spoken.

## Gemini voices

Gemini voices use the `gemini-3.8-flash-lite-tts` model. Settings has no separate Gemini voice picker, so Gemini speaks with its default voice, **Kore**. (Before 0.2.2, Gemini received the OpenAI voice name; it now falls back to its own default.)

The speed setting does not apply to Gemini.

**Cost**: billed by Google to your Gemini API key. The translated text is sent to Google to be spoken.

## Speed

The **Speed** slider in Settings goes from 0.5x to 2.0x (default 1.0x). It applies to the system voice and to OpenAI voices (OpenAI capped at 1.5x).

## Loudness

- The **Voice** slider in the panel sets how loud the spoken translation is rendered.
- The **System** slider sets the macOS output volume, which affects both the source and the translation.
