Run an in-depth research into the project {{url}}. Not all items may have answers. Do your best to provide answers:

# General Research

- Known security vulnerabilities in dependencies
- Whether it phones home or collects telemetry
- Supply chain risk (pinned dependencies vs loose, audited or not)
- Maintainer reputation and track record
- GitHub stars, forks, commit recency: is this project well maintained?
- Number of active contributors
- Issue response time and community activity
- Whether it has a Discord, forum, or active support channel
- Whether it requires Docker, or if it can be installed in a lightweight manner directly. Docker dependent projects are not preferred.
- Whether the project can be run as a server, or if it requires installing a desktop app only. Server based apps or static website based projects are preferred.
- RAM requirement (minimum and recommended)
- Disk space requirement
- CPU architecture compatibility (x86_64, ARM64)
- Operating system compatibility (Windows, macOS, Linux distros)
- Total download size including dependencies
- Whether it can be run 100% locally, or if it relies on a 3rd party API
- Whether it exposes an API (REST, WebSocket, CLI)

# AI Project Research

If the project is AI related, additionally research the following:

- VRAM requirement (minimum and recommended)
- GPU compatibility (NVIDIA CUDA, AMD ROCm, Apple Metal, Intel Arc, CPU-only fallback)
- Model download size (separate from install size)
- Quantization options available (FP16, INT8, INT4, GGUF, AWQ, GPTQ)
- Model license vs code license (they can differ)