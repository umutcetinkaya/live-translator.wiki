# Architecture

Live Translator is a Python app built on PyObjC. It uses macOS frameworks directly: ScreenCaptureKit for audio, SFSpeechRecognizer for speech recognition, WebKit for the panel and AVSpeechSynthesizer for system voices.

## Pipeline

```
System Audio  →  Speech Recognition  →  Translation              →  Overlay + Voice
(ScreenCaptureKit) (Apple, on-device     (on your Mac, or your       (WebKit panel,
                    where available)     own cloud provider)         macOS voices)
```

Two independent workers run in parallel:

1. **Listener**: captures system audio with ScreenCaptureKit and transcribes it with SFSpeechRecognizer, on-device when the language's dictation model is installed. Partial results are shown in the panel as the original text.
2. **Translator**: as soon as a sentence is finished, it translates just that sentence and appends it. Speech without punctuation is cut into chunks of about 18 words, and a pause in speech flushes whatever is left.

Each piece is translated once and then frozen, so a long session never re-sends the whole transcript and the translation never gets truncated. Cloud providers also receive the previous two sentences as read-only context, to resolve pronouns and terminology. The newest translation is highlighted, and with speech on, the new part is queued for the voice.

### Segmentation details

- A sentence boundary is `.`, `!`, `?` or `…` followed by a space or the end of the text. Decimals (`3.14`) and common abbreviations (`Dr.`, `Mr.`, `etc.`) are not boundaries.
- Speech recognition usually emits no punctuation. Then the text is chunked every 18 words, holding back the last 6 words because recognition is still revising them.
- If recognition rewrites text that was already translated, the translator starts over from the new text.

### Realtime mode

With realtime mode (OpenAI only), the speech recognizer and the translator are skipped. Audio is converted to 16-bit PCM, resampled to 24 kHz and streamed to OpenAI's Realtime Translation model, which returns the translation directly. See [Cloud Providers](Cloud-Providers#realtime-mode).

## Modules

```
live-translator/
├── main.py                      # Entry point + menu bar
├── src/
│   ├── audio_capture.py         # ScreenCaptureKit system audio
│   ├── speech_recognizer.py     # SFSpeechRecognizer + watchdog
│   ├── segmenter.py             # Decides when a sentence is finished
│   ├── translator.py            # Sentence-by-sentence translation
│   ├── providers/               # local (MLX) · openai · gemini · claude
│   │                            # system voice · piper · realtime
│   ├── local_models.py          # On-device model tiers
│   ├── model_store.py           # Model download + progress
│   ├── pipeline.py              # Listener + Translator orchestrator
│   ├── overlay.py               # WebKit floating panel (HTML/CSS/JS)
│   ├── tts.py                   # Speech queue, normalisation
│   └── config.py                # JSON settings
├── scripts/                     # build, DMG, notarization, benchmark, setup wizard
└── tests/                       # pytest suite
```

| Module | What it does |
|--------|--------------|
| `main.py` | Starts the app as a menu bar app (no Dock icon), builds the 🌐 menu, creates the panel, starts the pipeline and the update check. |
| `audio_capture.py` | Captures all system audio with ScreenCaptureKit, excluding the app's own audio. |
| `audio_pcm.py` | Converts captured audio to 16-bit PCM and resamples it for the realtime providers. |
| `speech_recognizer.py` | Runs SFSpeechRecognizer, requests on-device recognition when supported, restarts the session every 50 seconds (Apple's limit is 60) with a ring buffer so no audio is lost, and rebuilds a session that has been silent for about 20 seconds. |
| `segmenter.py` | Splits text into settled sentences and an unstable tail. |
| `translator.py` | Translates each newly settled piece once, keeps the committed translation frozen, and turns provider errors into readable messages. |
| `providers/` | One module per engine: `local` (TranslateGemma on MLX), `openai`, `gemini`, `claude` for translation; `system_voice`, `piper`, `openai`, `gemini` for speech; `realtime_openai` and `realtime_gemini` for audio streaming. `base.py` holds the shared interfaces and the shared prompt. |
| `local_models.py` | The three on-device model tiers, the RAM-based default, and the check whether the free mode can run here. |
| `model_store.py` | Downloads models from Hugging Face into `~/Library/Application Support/LiveTranslator/models`, reports progress, writes a completion marker last. |
| `settings_env.py` | Gathers facts for the Settings screen: model status, memory warnings, installed system voices. |
| `pipeline.py` | Wires capture, recognition, translation and speech together; handles the model download, language changes, pause and the live audio controls. |
| `overlay.py` | The floating WebKit panel and the Settings screen. |
| `tts.py` | Speech queue (at most three waiting lines), loudness normalisation, playback with AVAudioPlayer. |
| `config.py` | Defaults, model lists, model successors, language lists, and reading/writing `~/.live-translator.json`. |
| `update_check.py` | Once per launch, asks the GitHub API for the latest release and compares versions. |
| `scripts/setup_wizard.swift` | Native first-run wizard: free mode or API key, Python environment and packages. |
| `scripts/launcher.c` | Native launcher inside the .app bundle. |

## Threading

The main thread runs the AppKit event loop, the menu bar item and the WebKit panel; every UI update from other threads is handed to it with `performSelectorOnMainThread`. The pipeline starts on a background thread, and the update check runs on its own thread so neither blocks the UI. ScreenCaptureKit delivers audio on a serial dispatch queue. The translator checks for newly settled text every 0.6 seconds on its own worker thread, and the TTS worker thread plays queued lines in order. A watchdog thread checks the recognizer every 5 seconds. Model downloads run on a background thread with a second thread watching the folder grow to report progress. The on-device model is loaded once and kept in memory, and its generation is serialised with a lock because MLX models are not safe to drive from two threads at once.
