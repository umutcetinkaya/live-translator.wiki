# Cloud Providers

The free on-device mode is the default. If you prefer a cloud model, you can use your own key for OpenAI, Google Gemini or Anthropic Claude. You pay the provider directly; Live Translator itself stays free.

## Adding a key

1. Get a key: [OpenAI](https://platform.openai.com), [Google Gemini](https://aistudio.google.com/apikey) or [Anthropic](https://console.anthropic.com).
2. Open **⚙ Settings** and pick the provider under **Translation › Provider**.
3. Paste the key into the matching field (**OpenAI API Key**, **Gemini API Key** or **Anthropic API Key**). The field is masked.
4. Pick a model. The model list follows the selected provider.
5. Press **Save**.

The setup wizard can also take an OpenAI key on first run. Keys are stored in `~/.live-translator.json` (see [Privacy](Privacy)).

## Models

The first model of each provider is the default: fast and cheap, which suits live subtitles.

**OpenAI**

| Model | ID | Speed | Cost | Best for |
|-------|----|-------|------|----------|
| GPT-6 Luna | `gpt-6-luna` | ⚡ Fastest | ¢ | Daily use (default) |
| GPT-6.1 Terra | `gpt-6.1-terra` | ⚡ Fast | $ | Balanced |
| GPT-6.2 Sol | `gpt-6.2-sol` | 🚀 Fast | $$ | Higher quality |

**Google Gemini**

| Model | ID | Speed | Cost | Best for |
|-------|----|-------|------|----------|
| Gemini 3.5 Flash-Lite | `gemini-3.5-flash-lite` | ⚡ Fastest | ¢ | Daily use (default) |
| Gemini 3.6 Flash | `gemini-3.6-flash` | ⚡ Fast | $ | Balanced |
| Gemini 3.8 Flash | `gemini-3.8-flash` | 🚀 Fast | $$ | Higher quality |

**Anthropic Claude**

| Model | ID | Speed | Cost | Best for |
|-------|----|-------|------|----------|
| Claude Haiku 5.5 | `claude-haiku-5-5` | ⚡ Fastest | ¢ | Daily use (default) |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | 🚀 Fast | $$ | Higher quality |
| Claude Opus 5.5 | `claude-opus-5-5` | 🐢 Moderate | $$$ | Maximum quality |

## "Least reasoning"

A live subtitle is not a reasoning task, and extra thinking only adds delay. So each model is asked for the least reasoning it allows:

| Model | Setting sent |
|-------|--------------|
| GPT-6 Luna, GPT-6.1 Terra | reasoning effort `none` |
| GPT-6.2 Sol | reasoning effort `low` (it rejects `none`) |
| Gemini 3.5 Flash-Lite, Gemini 3.6 Flash | thinking level `minimal` |
| Gemini 3.8 Flash | thinking level `low` (its lowest) |
| Claude Haiku 5.5 | thinking disabled |
| Claude Sonnet 5.5 | thinking type `between_tools` (its way of turning thinking off) |
| Claude Opus 5.5 | effort `low` (thinking cannot be turned off) |

## What the provider receives

Each finished sentence is sent once, together with the previous two sentences as read-only context, to resolve pronouns and terminology. The prompt tells the model to translate only the new text. Claude uses prompt caching for the fixed instructions.

Anthropic has no audio API, so Claude is text translation only: Apple's speech recognition feeds it, and realtime mode is not available with Claude.

## Realtime mode

By default, audio is recognised with Apple's speech recognition (on-device where available) and only text reaches the translator.

For lower latency you can turn on **Realtime audio mode** in Settings. It is available with **OpenAI only**; the toggle is greyed out for Gemini, Claude and the on-device mode.

- Audio is streamed directly to OpenAI's Realtime Translation model (`gpt-realtime-translate`), which returns the translation as it speaks. This model is always used, whatever text model you picked.
- OpenAI detects the source language from the audio.
- On-device speech recognition is turned off while it is on.
- The change takes effect after you restart the app.
- If the realtime session cannot start, the app falls back to on-device speech recognition.

This trades privacy for speed: **audio is sent to the provider**. Settings shows a warning when you enable it.

## When old models retire

If you had picked a model that has since been retired or replaced, Live Translator moves you to its successor in the same tier automatically, instead of dropping you to the cheapest model. Settings shows the successor too.

| Old model | Moves to |
|-----------|----------|
| `gpt-5.4-nano` | `gpt-6-luna` |
| `gpt-5.4-mini` | `gpt-6.1-terra` |
| `gpt-5.5` | `gpt-6.2-sol` |
| `gemini-2.5-flash` | `gemini-3.5-flash-lite` |
| `gemini-2.5-flash-lite` | `gemini-3.5-flash-lite` |
| `gemini-3.5-flash` | `gemini-3.6-flash` |
| `claude-haiku-4-5` | `claude-haiku-5-5` |
| `claude-sonnet-5` | `claude-sonnet-5-5` |
| `claude-opus-5` | `claude-opus-5-5` |

Any other unknown model falls back to the provider's default.

## Switching back to free

Open **⚙ Settings**, choose **On-device (free)** as the provider and press **Save**. The model downloads in the background if needed. See [On-Device Models](On-Device-Models).
