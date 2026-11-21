# FAQ

### Is it really free?

Yes. The app is open source under the MIT license, and the free mode uses no paid service. The translation model comes from Google under the [Gemma Terms of Use](https://ai.google.dev/gemma/terms) and is downloaded from Hugging Face. Only if you choose a cloud provider do you pay that provider directly.

### Do I need an account or an API key?

No. The free on-device mode needs neither. An API key is optional, for [cloud providers](Cloud-Providers).

### Is my audio sent anywhere?

In the free mode, translation and voice stay on your Mac. Speech recognition is Apple's and runs on-device for every language whose dictation model is installed; for other languages, Apple's speech service recognises the speech over the internet. Realtime mode streams audio to OpenAI. Details: [Privacy](Privacy).

### Does it work offline?

Yes, once the translation model is downloaded, for every language your Mac recognises on-device.

### Which Macs are supported?

macOS 13 or later. The free mode needs Apple Silicon (M1 or later) and macOS 14 or later. On Intel Macs, Live Translator works with your own API key.

### How good is it compared with GPT or Gemini?

For following a video, a podcast or a meeting, the on-device model is accurate and fast: well under a second per sentence on a recent Mac. The big cloud models are still better with idioms and nuance. You can switch to a cloud provider in Settings and back to free at any time.

### Which model will my Mac get?

Small (4B, 4-bit) below 16 GB of memory, Standard (4B, 8-bit) from 16 GB. Large (12B) is opt-in and meant for 32 GB or more. See [On-Device Models](On-Device-Models).

### Where are the models stored, and how do I remove them?

In `~/Library/Application Support/LiveTranslator/models`. Delete a model from Settings, or remove the folder.

### Which languages are supported?

14 spoken languages and 14 target languages, including Turkish, Dutch and Polish as spoken languages since 0.2.3. See [Languages](Languages).

### Why does it say "Downloading the free translation model…"?

On first use the translation model downloads in the background. Recognised speech keeps showing; translation starts when the download is done.

### I already used an API key. Will updating change anything?

No. Your settings are kept. To try the free mode, open **⚙ Settings**, choose **On-device (free)**, and press **Save**.

### How do I stop it from checking for updates?

Set `"check_for_updates": false` in `~/.live-translator.json`. See [Configuration](Configuration).
