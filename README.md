# DioLlama

A simulator for on-device LLM inference acceleration: it runs llama.cpp on a simulated RISC-V SoC with a Gemmini NPU in gem5 and reports time to first token, time per output token, and where the time went.

- Documentation and downloads: https://diollama.org
- DioLlama Studio (desktop app): [Releases](https://github.com/code0-god/diollama/releases)
- Engine image: `docker pull ghcr.io/code0-god/diollama-engine:latest`
- SDK and the Gemmini llama.cpp backend: [llama.cpp-diollama](https://github.com/code0-god/llama.cpp-diollama)

This repository publishes the documentation site (branch `gh-pages`) and the app releases. The simulator source is not public.
