---
this_file: DEPENDENCIES.md
---

# Dependencies

## Production Dependencies

### Translation Engines

- **translators** (>=5.9): Access to free translation APIs (Google, Bing, Baidu, etc.) through a single interface. Required for free translation support.
- **deep-translator** (>=1.11): Alternative translation library with additional providers including DeepL. Offers fallback options and file translation tools.
- **httpx** (>=0.25): Modern HTTP client with sync/async support. Replaces heavy SDKs with a lightweight implementation, cutting import time by 7.6 seconds.

### CLI and User Interface

- **fire** (>=0.5): Google's Python Fire library for automatic CLI generation. Minimal code, automatic help, intuitive commands.
- **rich** (>=13.9): Terminal formatting and progress indicators. Clean console output with tables, progress bars, and colors.
- **langcodes** (>=3.4): Language metadata based on CLDR. Powers `abersetz lang` without custom tables.
- **language-data** (>=1.4): Supplemental CLDR dataset required by `langcodes` for language names.

### Core Utilities

- **loguru** (>=0.7): Simple, structured logging with rotation and colored output.
- **platformdirs** (>=4.3): Cross-platform user directories. Ensures config files go in the right place.
- **tomli-w** (>=1.0): TOML serializer. Saves configuration data in `config.toml` without custom code.
- **tomli** (>=2.0, Python \<3.11 only): Backport of the standard library TOML parser. Keeps config loading consistent across Python versions.
- **semantic-text-splitter** (>=0.7): Smart text chunking that respects semantic boundaries. Helps preserve context during translation.
- **tenacity** (>=8.4): Retry logic with exponential backoff. Handles API failures and rate limits.
- **pydantic** (>=2.0): Data validation for the job-JSON format (`Job`/`JobEntry`). Parses and validates job files at the I/O boundary so the rest of the code works with typed objects.

### Optional Local Engines

- **mlx-lm**: Enables local MLX inference for Hy-MT2, TranslateGemma and SalamandraTA (`ml/...`); `mlx_lm.sample_utils` supplies the Hy-MT2 top-p/top-k/repetition-penalty sampler. Optional dependency, conditional for macOS only.
- **llama-cpp-python**: Enables local GGUF inference for Hy-MT2, TranslateGemma, SalamandraTA and MADLAD-400 (`gg/...`). MADLAD (T5) uses the package's low-level `llama_encode`/`llama_decode` bindings because the high-level chat API only supports decoder-only models. Optional dependency.
- **lmstudio**: Official LMStudio Python SDK. Enables local inference using LMStudio models via the `lms` / `lmstudio` engine.
- **huggingface-hub**: Enables automatic downloading and resolution of local models from Hugging Face.

## Development Dependencies

### Testing

- **pytest** (>=8.3): Testing framework with fixtures and plugins.
- **pytest-cov** (>=6.0): Coverage reporting for pytest.
- **pytest-asyncio** (>=1.3.0): Pytest plugin for testing async code.

### Code Quality

- **ruff** (>=0.9): Fast linter and formatter. Replaces black, flake8, isort, and others.
- **mypy** (>=1.10): Static type checker. Catches type errors before runtime.

## Why These Packages?

1. **Multiple Translation Backends**: `translators` and `deep-translator` offer redundancy and access to different providers. Users can pick based on availability, quality, or cost.

1. **LLM Support**: The httpx-based client avoids heavy SDKs. Keeps LLM translation fast and lean.

1. **Developer Experience**: `fire` and `rich` make CLIs easy to build and debug. `loguru` simplifies logging setup.

1. **Reliability**: `tenacity` handles network issues. `semantic-text-splitter` keeps translation context intact.

1. **Cross-Platform**: `platformdirs` makes sure configs work everywhere—Windows, macOS, Linux.

1. **Code Quality**: Testing (91% coverage) and linting tools keep the codebase clean.

## Verification Log

- 2026-01-20 — Added `language-data` to keep `langcodes` language-name lookups working; optional local engine notes updated.
- 2025-09-21 11:03 UTC — /work reliability polish sweep (pytest, coverage, mypy, bandit) confirmed no dependency changes; improvements limited to tests and typing.
- 2025-09-21 08:46 UTC — /report QA sweep (pytest, coverage, mypy, bandit) confirmed dependency roster unchanged; no new packages.
- 2025-09-21 10:38 UTC — /work iteration adjusted tests only; dependency roster remains unchanged.
- 2025-09-21 10:29 UTC — /report QA sweep (pytest, coverage, mypy, bandit) confirmed dependency roster unchanged; no new packages.
- 2025-09-21 08:06 UTC — Post-/work QA sweep (pytest, coverage, mypy, bandit) introduced only tests; dependency roster unchanged.
- 2025-09-21 07:59 UTC — /report sweep reran full QA (pytest, coverage, mypy, bandit); dependency roster unchanged.
- 2025-09-21 05:38 UTC — Reviewed dependency roster during /report; no changes needed.
- 2025-09-21 05:50 UTC — Revalidated after quality guardrails sprint; no dependency changes.
- 2025-09-21 06:19 UTC — /report sweep confirmed dependency list remains accurate; no changes needed.
- 2025-09-21 06:27 UTC — Post-/work regression tests touched only test code; dependency roster unchanged.
- 2025-09-21 06:38 UTC — /report verification: reran full test/coverage/mypy/bandit sweep; dependency lineup unchanged.
- 2025-09-21 06:46 UTC — Configuration hardening tests added without altering dependencies; latest sweep confirms package set remains stable.

Optional `tm` dependencies: uubed (TMX/model-aware API), uubed-rs (native SQLite
and FastEmbed inference) and Turbovec 1.0.0 (TurboQuant candidate search). Install
`uubed[fastembed]` for pinned ONNX model downloads; it needs the updated native
wheel. Turbo-Graph is optional, pinned to upstream commit
`72f10416d4c954d42561f90465190f000e29cca9`, and installed from source.

diskcache-rs 0.4.10 is a production dependency for persistent translation and
TM-example caching. Its Rust-backed cache replaces the twat-cache decorator and
stores JSON bytes, with explicit cache-write failure handling. The direct
twat-cache dependency was removed; existing files remain untouched.

## Release tools

uv runs isolated build tools; gitnextver 1.0.1 calculates the next semantic tag; tomlkit preserves Cargo formatting during version synchronization; Hatch VCS generates Python versions; Maturin builds the native Python distribution; Cargo packages/verifies Rust crates; MkDocs builds/deploys the documentation site. These are development/release tools, not new runtime dependencies.
