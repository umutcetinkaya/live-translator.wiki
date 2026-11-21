# Privacy

This page lists what Live Translator does on your Mac and what goes over the network. It depends on the settings you choose.

## On your Mac

In the default free mode:

- **Audio capture**: system audio is captured with ScreenCaptureKit. The app's own voice is excluded from the capture.
- **Translation**: TranslateGemma runs on your Mac through MLX. Nothing is sent to an AI service.
- **Voice**: the macOS system voice (or Piper) renders speech on your Mac.
- **Speech recognition**: Apple's speech recognition runs on-device for every language whose dictation model is installed. See the next section for the exception.

## What can go to Apple

Live Translator asks Apple's speech recognition to run on-device whenever your Mac has the dictation model for the spoken language. English usually does.

For a language without the on-device model, **Apple's speech service recognises that language over the internet**, the same way Siri dictation does. To keep recognition on your Mac, add the language under **System Settings › Keyboard › Dictation**; macOS then downloads the on-device model.

## What goes to a cloud provider (only if you choose one)

Nothing goes to OpenAI, Google or Anthropic unless you add your own key and select them.

| You choose | What is sent | To |
|------------|--------------|----|
| OpenAI, Gemini or Claude for translation | Recognised text: each new sentence plus the previous two as context | That provider |
| OpenAI or Gemini voice | The translated text, to be spoken | That provider |
| Realtime mode (OpenAI) | **Your system audio, streamed live** | OpenAI |

What the provider does with the data is governed by its own policies.

## Downloads

- The free translation model is downloaded from Hugging Face on first use.
- Piper voices are downloaded from Hugging Face the first time Piper is used for a language.
- The setup wizard and app updates install Python packages with pip. If Python is missing, the wizard installs Homebrew and Python.

## The update check

Once per launch, the packaged app asks GitHub for the latest release so it can tell you about updates.

- It sends one request to `api.github.com` (`/repos/umutcetinkaya/live-translator/releases/latest`).
- The request carries a `User-Agent` header with the app version, for example `LiveTranslator/0.2.3`.
- Nothing about you or your audio is sent.
- If the check fails (offline, rate-limited), it is silently skipped.
- The menu link it adds always points to this repository's release page.
- Running from source, there is no check.

To turn it off, set this in `~/.live-translator.json`:

```json
"check_for_updates": false
```

## Where your keys are stored

API keys are stored locally in `~/.live-translator.json`, together with your other settings. The Settings fields are masked. A key is only used to call its own provider. If a key leaks, revoke it at the provider, create a new one and paste it into Settings.

The app writes error output to `~/Library/Logs/LiveTranslator.log`.

## Reporting a security problem

Please email the address in [SECURITY.md](https://github.com/umutcetinkaya/live-translator/blob/main/SECURITY.md) instead of opening a public issue.
