# Installation

There are three ways to install Live Translator. The DMG is the easiest.

## Requirements

- macOS 13 (Ventura) or later.
- For the free on-device mode: a Mac with Apple Silicon (M1 or later) and macOS 14 or later.
- Python 3.11 or later. The setup wizard installs it for you if it is missing.
- Disk space for the free mode: 2.2 GB to 4.2 GB for the translation model (6.7 GB for the large one).
- Optional: an API key from [OpenAI](https://platform.openai.com), [Google Gemini](https://aistudio.google.com/apikey) or [Anthropic](https://console.anthropic.com) for cloud translation or realtime mode.

On an Intel Mac the free mode is not available. The setup wizard asks for an API key instead. See [Cloud Providers](Cloud-Providers).

## Option 1: DMG (recommended)

Download the latest DMG from the [releases page](https://github.com/umutcetinkaya/live-translator/releases/latest).

1. Open the DMG and drag **Live Translator** to **Applications**.
2. Launch it. A setup wizard guides you through the rest.
3. Pick **Free · On-device (recommended)**, or choose **Use my own OpenAI API key instead**. Gemini and Anthropic keys can be added later in Settings.
4. The wizard prepares a Python environment and installs the required packages. This happens once.
5. Grant the **Screen & System Audio Recording** permission when macOS asks. The app needs it to hear what your Mac is playing. macOS may also ask to allow speech recognition.
6. Play any audio. Translations appear live and are read aloud.

The first time you use the free mode, the translation model downloads in the background. The panel shows the progress.

The app and the DMG are signed and notarized by Apple, so macOS opens them without a security warning. Versions before 0.2.0 were not notarized.

## Option 2: Homebrew

```bash
brew install --cask umutcetinkaya/tap/live-translator
```

This is the same as the two steps in the README:

```bash
brew tap umutcetinkaya/tap
brew install --cask live-translator
```

## Option 3: From source

```bash
git clone https://github.com/umutcetinkaya/live-translator.git
cd live-translator
make install    # Create venv + install deps
make run        # Launch
```

`make install` creates a `.venv` and installs `requirements.txt`. The free-mode package (`mlx-lm`) is only installed on Apple Silicon with macOS 14 or later. On other Macs the app offers cloud providers only.

Running from source does not show the update notice (it only works in the packaged app).

For development setup, see [Contributing](Contributing).

## Updating

When a new release is out, the 🌐 menu bar menu shows an **⬆ Update to x.y.z…** item at the top, and the panel shows a short note. Click the menu item to open the release page, then download the new DMG and replace the app in Applications.

The check runs once per launch and asks GitHub for the latest release. To turn it off, set `"check_for_updates": false` in `~/.live-translator.json`. See [Privacy](Privacy) for exactly what it sends.

Your settings are kept across updates. The first launch after an update can take about a minute while the app installs its new components.

## Uninstalling

1. Quit Live Translator (🌐 menu › **Quit**).
2. Delete **Live Translator** from Applications.
3. To remove your settings and API keys, delete `~/.live-translator.json`.
4. To free the disk space used by the models, delete `~/Library/Application Support/LiveTranslator/models`. The same `LiveTranslator` folder also holds the Python environment the app created (`venv`), so you can remove the whole `~/Library/Application Support/LiveTranslator` folder.
5. Optionally delete the log file `~/Library/Logs/LiveTranslator.log`.

You can also delete a single downloaded model from **⚙ Settings** without uninstalling. See [On-Device Models](On-Device-Models).
