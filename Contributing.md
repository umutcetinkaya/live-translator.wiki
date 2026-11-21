# Contributing

Contributions are welcome. The short version of the rules is in [CONTRIBUTING.md](https://github.com/umutcetinkaya/live-translator/blob/main/CONTRIBUTING.md); this page adds the details.

## Development setup

```bash
git clone https://github.com/umutcetinkaya/live-translator.git
cd live-translator
make install    # create .venv and install requirements.txt
make models     # download Piper voice models (optional)
make run        # launch from source
```

`make install` creates `.venv` with `python3 -m venv` and installs `requirements.txt`, which includes `pytest`. The free-mode package `mlx-lm` is only installed on Apple Silicon with macOS 14 or later.

`make models` downloads Piper voices into the repository's `models` folder. Voices that are missing there are downloaded on first use anyway.

## Running tests

```bash
.venv/bin/python -m pytest -q
```

The suite lives in `tests/`. `tests/conftest.py` puts `src/` on the import path, matching the flat imports the app uses.

## Building the app and the DMG

```bash
make build    # dist/Live Translator.app
make dmg      # builds the app, then dist/LiveTranslator-v<VERSION>-macOS.dmg
```

The version comes from `VERSION` in the `Makefile`; override it with `make dmg VERSION=x.y.z`. `make clean` removes `build/`, `dist/` and `__pycache__` folders.

Code signing and notarization are for maintainers only.

## Guidelines

- Keep code in English (comments, variables, docs).
- Test on macOS 13+ before submitting a PR.
- Don't commit API keys, credentials or personal config files.
- Follow the existing code style.

## Changelog

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html). For any user-visible change, add a line under **[Unreleased]** in the right group (Added, Changed, Fixed).

## Commit style

Commit messages use conventional prefixes, as in the git history:

- `feat:` a new feature (`feat: add Turkish, Dutch and Polish as spoken languages (#11)`)
- `fix:` a bug fix
- `docs:` documentation only
- `chore:` maintenance and releases (`chore: release v0.2.3`)
- `build:` build scripts and packaging
- `refactor:` code changes without behaviour changes

## Good first issues

Look for the label [good first issue](https://github.com/umutcetinkaya/live-translator/labels/good%20first%20issue). Bugs and ideas go to [GitHub Issues](https://github.com/umutcetinkaya/live-translator/issues). Include your macOS version, Python version and error logs (`~/Library/Logs/LiveTranslator.log`).

## Adding a language

Commit `bb47136` (Turkish, Dutch and Polish) is a complete example. It touched three files:

1. **`src/config.py`**
   - `SOURCE_LANGUAGES`: add `"English name": "locale"` (for example `"Dutch": "nl-NL"`) to make it a spoken language. Apple's speech recognition must support the locale.
   - `TARGET_LANGUAGES`: add `"Name in its own language": "code"` (for example `"Nederlands": "nl"`) to make it a target.
   - `LANGUAGE_NAMES`: add `"code": "English name"`. The translation prompts use this name, and the on-device provider maps names back to codes with it.
2. **`src/providers/piper.py`**: add the voice to `PIPER_VOICES` (code to voice name) and `PIPER_PATHS` (code to its path in the `rhasspy/piper-voices` repository). Skip this if Piper has no voice for the language.
3. **`tests/test_languages.py`**: add assertions for the new source locale, the target code, `LANGUAGE_NAMES`, the TranslateGemma code returned by `_language_code`, and the Piper voice and path.

TranslateGemma must support the language pair. The system voice, OpenAI and Gemini voices need no code change. If you add a Piper voice, add it to `scripts/download_models.sh` too (a test checks this), so `make models` fetches it.

Add a line to `CHANGELOG.md` under [Unreleased], and update the language lists in the README files.

## Adding benchmark sentences

`scripts/bench_local_models.py` has a `SAMPLES` list. Each entry is a tuple:

```python
("en-US", "Spanish", "We can't ship the order until next Friday.", ["pedido", "viernes"]),
```

1. The source locale (as in `SOURCE_LANGUAGES`).
2. The target language, as an English name from `LANGUAGE_NAMES`.
3. The source text. Include unpunctuated versions, the way speech recognition delivers them.
4. Words the translation must contain, lowercase. Separate alternatives with `|`, for example `"mañana|manana"`.

Good sentences are ones where a wrong translation is easy to miss: weekdays, times, numbers, negations. Run the script on one or more models to check them (see [On-Device Models](On-Device-Models#running-it)). The Spanish samples in [#17](https://github.com/umutcetinkaya/live-translator/pull/17) are an example.
