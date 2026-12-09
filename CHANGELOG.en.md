English | [简体中文](./CHANGELOG.md)

# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.4-test1]

### Added

- **Media processing tools**: new `+tool` command group for AI processing of images / video / audio (image upscale/cutout/outpaint/erase, video transcode/large-model enhance/frame interpolation/color enhance/erase/privacy mask/dubbing, audio denoise/vocal separation). **Async by default** (returns `task_id` and `request_id` immediately; tasks can run for a long time); add `--wait` to poll to the terminal state and print the result; `+tool task <tool_id> <task_id>` queries a task.
- **Tool catalog**: new `tools` command group matching `models` with `list`, `get`, `pricing`, `search`, `compare`, `free`, and `activate`. It targets tools by default without `--type Tool`; use `+tool` for task submission and invocation parameters.
- **Gateway API alignment**: submit and query image erasure on `image-erase-1.0`; add image repair and beautification, update cutout, outpainting and image output options, and add audio input and track options.
- See [docs/media-tools.en.md](./docs/media-tools.en.md).

## [1.0.0]

### Added

- Initial open-source release.
- **Short command alias**: two equivalent commands, `thcli` and `th`; `th auth login` = `thcli auth login`.
- **Models**: list, search, side-by-side comparison, and pricing lookup.
- **API keys**: create, view, and adjust accessible scope and quotas.
- **Inference endpoints**: list, details, and postpaid billing toggle.
- **Chat**: text and multimodal inference with streaming output.
- **Usage**: statistics by model / endpoint / key, trend charts, and CSV export.
- **Monitoring**: service health metrics for text and non-text models.
- **Diagnostics**: `thcli doctor` checks credentials, endpoints, models, and plans, and explains error codes.
- **Agent Skills**: `thcli +connect` injects skills so local AI agents can drive the CLI in natural language.
- Bilingual UI (switch with `--lang` or `thcli lang`).
