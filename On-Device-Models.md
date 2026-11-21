# On-Device Models

The free mode translates on your Mac with [TranslateGemma](https://huggingface.co/collections/google/translategemma), Google's open translation model, through [MLX](https://github.com/ml-explore/mlx), Apple's framework for Apple Silicon. There is no account, no API key and no usage limit.

## The three models

| Model | Used by default on | Download | Memory | Speed (M5 Pro) | Accuracy check |
|-------|--------------------|----------|--------|----------------|----------------|
| **Small**: [TranslateGemma 4B, 4-bit](https://huggingface.co/mlx-community/translategemma-4b-it-4bit) | 8 GB Macs | 2.2 GB | ~2.5 GB | ~0.4 s per sentence | 9 of 12 |
| **Standard**: [TranslateGemma 4B, 8-bit](https://huggingface.co/mlx-community/translategemma-4b-it-8bit) | 16 GB or more | 4.2 GB | ~4.4 GB | ~0.6 s per sentence | 11 of 12 |
| **Large**: [TranslateGemma 12B, 4-bit](https://huggingface.co/mlx-community/translategemma-12b-it-4bit) | opt-in, 32 GB or more | 6.7 GB | ~7 GB | ~1 s per sentence | 12 of 12 |

The accuracy column is the score from the benchmark described below, from the time the README table was made.

## How the default is chosen

The app reads how much memory your Mac has:

- **16 GB or more**: Standard (4B, 8-bit).
- **Less than 16 GB**: Small (4B, 4-bit). On 8 GB Macs the 8-bit model next to speech recognition and a video would push the system into swap.

Large is never picked automatically. You choose it in Settings. In Settings, a model that needs more memory than your Mac has carries a warning, for example `Needs 32 GB of memory, may be slow on this Mac`. Standard is flagged below 16 GB and Large below 32 GB.

## Switching and deleting models

Open **⚙ Settings**, set the provider to **On-device (free)**, and pick a model:

- Small (less accurate) · 2.2 GB
- Standard · 4.2 GB
- Large (most accurate) · 6.7 GB

Each entry shows `Ready` with its size on disk, or `Not downloaded`. Press **Save** and a model that is not downloaded yet starts downloading in the background, with progress in the panel. A downloaded model shows a **Delete model** button.

A model only counts as ready once every file has landed. An interrupted download is never mistaken for a usable model and is resumed on the next attempt. If a download fails, check your connection and free disk space, then press **Save** in Settings to retry.

## Where models are stored

`~/Library/Application Support/LiveTranslator/models`

Each model has its own folder there. You can delete a model from Settings, or remove the folder.

## License

TranslateGemma is released by Google under the [Gemma Terms of Use](https://ai.google.dev/gemma/terms). It is downloaded from Hugging Face on first use, not bundled with the app.

## Intel Macs

The free mode needs Apple Silicon (M1 or later) and macOS 14 or later, because MLX only publishes Apple Silicon packages for macOS 14 and up. On an Intel Mac the setup wizard asks for an API key instead, and Live Translator works with a [cloud provider](Cloud-Providers). The same applies if the Python in use runs as Intel code under Rosetta, because the MLX package is then skipped.

If the free mode is selected but cannot run, the panel says `Free mode is not available on this Mac. Choose a cloud provider in Settings`.

## How the models were chosen

A translation that reads nicely but says the wrong day is worse than no translation. So the model was picked by testing what usually goes wrong: weekdays, times, numbers and negations, in sentences with and without punctuation.

General chat models of the same size (Qwen3 4B and 8B, Gemma 3 4B) were tried first. They regularly turned "Thursday" into the wrong day in Turkish, so the free mode uses a dedicated translation model instead.

### The lesson about 4-bit and unpunctuated text

Apple's speech recognition usually delivers text without punctuation. In the tests, the small 4-bit model got weekdays wrong in unpunctuated text where the 8-bit model did not. That is why Macs with enough memory get the 8-bit model by default.

Related detail: unpunctuated speech is cut into chunks of about 18 words. The on-device model translates each chunk without the previous one (it has no slot for context), so a sentence split across two chunks can read less smoothly.

## The accuracy benchmark

The test is `scripts/bench_local_models.py`. It runs the same code path the app uses (`providers/local.py`) on sentences where a wrong translation is easy to miss. Each sentence lists words the translation must contain. A sentence counts as a miss when any required word is absent, so models can be compared without reading every line.

The sentences include unpunctuated text, the way speech recognition delivers it. They cover English to Turkish, Japanese to Turkish, Arabic to Turkish, English to German and English to Spanish.

For each model it prints every translation (with `MISSING [...]` next to misses), then the number correct, the average and maximum time per sentence, and peak memory.

### Running it

It needs Apple Silicon and downloads the models it tests. It is not part of the test suite.

```bash
.venv/bin/python scripts/bench_local_models.py mlx-community/translategemma-4b-it-4bit mlx-community/translategemma-4b-it-8bit
```

Pass one or more Hugging Face model names. The script downloads them with `huggingface_hub`'s default cache, not into the app's model folder.

To add your own sentences, see [Contributing](Contributing#adding-benchmark-sentences).
