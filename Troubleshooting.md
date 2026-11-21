# Troubleshooting

## Common problems

| Problem | Solution |
|---------|----------|
| "Damaged and can't be opened" | Download the DMG again from the [releases page](https://github.com/umutcetinkaya/live-translator/releases/latest). Versions before 0.2.0 were not notarized. |
| No audio detected | Grant the Screen & System Audio Recording permission, then restart the app. Make sure audio is actually playing. |
| Speech recognition stops working | The built-in watchdog rebuilds the recognition session on its own when no speech has been recognised for about 20 seconds. |
| Translation not appearing | Free mode: wait for the model download shown in the panel. Cloud providers: check the API key in Settings. |
| Model download fails | Check your internet connection and free disk space (up to 4.2 GB, or 6.7 GB for the large model), then press **Save** in Settings to retry. |
| First launch after updating is slow | The app installs its new components once. This can take about a minute. |
| Realtime toggle greyed out | Only OpenAI supports realtime. Anthropic has no audio API, and the on-device model works on text, not audio. |
| Realtime turned on but nothing changed | Realtime mode takes effect after you restart the app. |
| TTS not working | Check the TTS provider in Settings. With System voice, make sure a voice for your target language is installed. |
| No voice in Japanese or Korean with Piper | Piper has no voice for these languages. Use the system voice, OpenAI or Gemini. |
| App not in the Dock | By design: it is a menu bar app (🌐). |
| Panel is gone | Use 🌐 › **Show/Hide Window**. |
| Some translated lines are not read aloud | When speech falls behind the translation, at most three lines wait and the oldest one is skipped on purpose, so the voice stays close to the picture. |
| Free mode not offered | It needs Apple Silicon and macOS 14 or later. See [On-Device Models](On-Device-Models#intel-macs). |

## Messages in the panel

Errors are shown at the top of the panel instead of failing silently. Each problem is shown once, not repeated every cycle.

### Translation

| Message in the panel | What it means |
|----------------------|---------------|
| Downloading the free translation model… | The on-device model is not ready yet. The progress line shows the percentage. |
| Translation API key missing or invalid (check Settings) | No key, or the provider rejected it. |
| Rate limit reached (the provider is throttling requests) | Too many requests for your plan. Wait, or use a cheaper/faster model. |
| Provider quota or billing issue (check your account) | Your provider account has no credit or hit its quota. |
| Network problem reaching the translation provider | Connection or timeout error. |
| Translation failed: ... | Any other error, with the provider's text. |

### Model download

| Message in the panel | What it means |
|----------------------|---------------|
| Not enough disk space to download the translation model | Free up space, then press **Save** in Settings. |
| Network problem while downloading the translation model | Check the connection, then press **Save** in Settings. |
| Could not download the translation model: ... | Other download error. |
| Free mode is not available on this Mac. Choose a cloud provider in Settings | The Mac or its Python cannot run MLX. |

### Voice

| Message in the panel | What it means |
|----------------------|---------------|
| No system voice for this language... | No macOS voice is installed for the target language. Add one in **System Settings › Accessibility › Spoken Content**, or pick Piper or a cloud voice. |
| No offline voice for this language (pick OpenAI or Gemini TTS) | Piper has no voice for the target language. |
| Could not download the Piper voice. Check your internet connection | The first-use Piper download failed. |
| Voice model missing (run `make models`) | Running from source without Piper voices. |
| No TTS API key (add one in Settings) | OpenAI or Gemini voice selected without a key. |
| TTS API key is not valid (check it in Settings) | The voice provider rejected the key. |

Voice errors start with 🔇, other errors with ⚠️.

## Logs

The packaged app writes error output to `~/Library/Logs/LiveTranslator.log`. When reporting an issue, include your macOS version, Python version and the relevant part of this log. Open issues at https://github.com/umutcetinkaya/live-translator/issues.
