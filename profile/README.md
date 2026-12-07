<p align="center">
  <img src="https://raw.githubusercontent.com/NeuroBrix/neurobrix/main/assets/logo_NeuroBrix.png" alt="NeuroBrix" width="220"/>
</p>

<h1 align="center">NeuroBrix AI ecosystem</h1>

<p align="center">
  <strong>The open AI ecosystem for your own hardware.</strong><br/>
  An inference engine, a desktop studio, a coding agent, a tensor library and a grammar engine, built together and released as open source.<br/>
  NVIDIA, AMD, Intel and Apple GPUs · Linux, Windows and macOS.
</p>

<p align="center">
  <sub>NeuroBrix, the Swiss knife of artificial intelligence.</sub>
</p>

<p align="center">
  <a href="https://neurobrix.org">Website</a> ·
  <a href="https://neurobrix.org/models">Model Hub</a> ·
  <a href="https://github.com/NeuroBrix/neurobrix">Engine</a> ·
  <a href="https://github.com/NeuroBrix/neurobrix-studio">Studio</a> ·
  <a href="https://github.com/NeuroBrix/nbx-code">NBX Code</a> ·
  <a href="https://github.com/NeuroBrix/nbxtensor">nbxtensor</a> ·
  <a href="https://github.com/NeuroBrix/nbxgrammar">nbxgrammar</a> ·
  <a href="https://github.com/NeuroBrix/triton-ext">Triton for Apple GPUs</a>
</p>

<p align="center">
  <a href="https://pypi.org/project/neurobrix/"><img src="https://img.shields.io/pypi/v/neurobrix?color=6366f1&label=neurobrix" alt="neurobrix on PyPI"/></a>
  <a href="https://pypi.org/project/nbx-code/"><img src="https://img.shields.io/pypi/v/nbx-code?color=ef4444&label=nbx-code" alt="nbx-code on PyPI"/></a>
  <a href="https://pypi.org/project/nbxtensor/"><img src="https://img.shields.io/pypi/v/nbxtensor?color=0ea5e9&label=nbxtensor" alt="nbxtensor on PyPI"/></a>
  <a href="https://pypi.org/project/nbxgrammar/"><img src="https://img.shields.io/pypi/v/nbxgrammar?color=f59e0b&label=nbxgrammar" alt="nbxgrammar on PyPI"/></a>
  <a href="https://github.com/NeuroBrix/neurobrix/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-22c55e" alt="Apache 2.0"/></a>
  <a href="https://github.com/NeuroBrix/neurobrix/stargazers"><img src="https://img.shields.io/github/stars/NeuroBrix/neurobrix?style=social" alt="Stars"/></a>
  <a href="https://github.com/sponsors/NeuroBrix"><img src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=githubsponsors&logoColor=white" alt="Sponsor NeuroBrix"/></a>
</p>

---

## One ecosystem, built to work together

NeuroBrix is a family of products that share one container format, one tensor library and one set of certified kernels. Each one is useful on its own; together they cover running, building with and, next, training AI on hardware you own.

| Product | What it does | Install |
|---|---|---|
| [**NeuroBrix Engine**](https://github.com/NeuroBrix/neurobrix) | Runs language, vision, speech, image and video models from one `.nbx` container, on a Triton engine without PyTorch (an optional PyTorch engine is available). Prism plans memory and placement across your GPUs. OpenAI-compatible server included. | `pip install neurobrix` then `neurobrix setup` |
| [**NeuroBrix Studio**](https://github.com/NeuroBrix/neurobrix-studio) | The desktop application for Windows, macOS and Linux: the engine, the models and a real interface, in one installer. | Installers on [GitHub Releases](https://github.com/NeuroBrix/neurobrix-studio/releases) |
| [**NBX Code**](https://github.com/NeuroBrix/nbx-code) (command `nibux`) | The NeuroBrix coding agent in your terminal, working with the models you run yourself. | `pip install nbx-code` |
| [**nbxtensor**](https://github.com/NeuroBrix/nbxtensor) | The torch-free tensor library behind the engine: tensors, Triton kernels, planned memory and certified tuning. | `pip install nbxtensor` |
| [**nbxgrammar**](https://github.com/NeuroBrix/nbxgrammar) | The grammar engine, in Rust: constrained decoding from a JSON Schema or a model's own tool-call format. | `pip install nbxgrammar` |
| [**triton-ext (NeuroBrix build)**](https://github.com/NeuroBrix/triton-ext) | NeuroBrix's build of Triton for Apple GPUs (Metal), published as the `nbx-triton-apple` wheels. | macOS arm64 wheels |
| [**Model Hub**](https://neurobrix.org/models) | The catalogue of ready-to-run `.nbx` containers, each under its own licence, accepted once at import. | `neurobrix import <model>` |

Training and fine-tuning are next: the same library, the same kernels, the same container format.

## Get started

```bash
pip install neurobrix
neurobrix setup
neurobrix import <model>                      # from the hub at neurobrix.org/models
neurobrix run --model <model> --prompt "..."
```

Prefer a window to a terminal? Download NeuroBrix Studio from [GitHub Releases](https://github.com/NeuroBrix/neurobrix-studio/releases).

## What runs today

**The full, live catalogue is on the [Model Hub](https://neurobrix.org/models). A selection, one engine, one command line:**

- **Language and code:** Qwen3.8-27B, Devstral-Small-2-24B, GLM-4.7-Flash, Qwen3-30B-A3B, Qwen3-Coder-30B-A3B, Qwen2.5-Coder-7B, DeepSeek-Coder-V2-Lite, DeepSeek-MoE-16B, Granite 3.1, TinyLlama
- **Vision-language and omni:** Qwen3-Omni, Qwen3-VL, MiniCPM-o 4.5, Ming-Lite-Omni, GLM-4.1V, Janus-Pro
- **Speech recognition and audio understanding:** Whisper Large, Whisper v3 Turbo, Parakeet, Canary-Qwen, Granite Speech, Voxtral
- **Speech synthesis:** Kokoro, VibeVoice, Orpheus, OpenAudio S1, Chatterbox
- **Image generation:** Z-Image-Turbo, Sana (1K and 4K), PixArt-Σ, PixArt-α, Flex.1
- **Video generation:** Wan 2.1 (text, image and VACE), CogVideoX, Allegro, Open-Sora 2, SANA-Video, Mochi
- **Upscaling:** Real-ESRGAN, HAT, SwinIR, Swin2SR

On language models, our zero-Torch Triton path generates up to 3.9x faster than PyTorch on the same GPU.

## Why one ecosystem

- **Your hardware, your data.** Local, private, under your control: a workstation, a laptop, a server in a closet.
- **Light.** No multi-gigabyte framework behind the engine: our own tensor library replaces it.
- **Open standards.** One container format and one execution model for every model family, documented and open.
- **Hardware-neutral by design.** NVIDIA, AMD, Intel and Apple GPUs on Linux, Windows and macOS, described by a profile of facts rather than special cases in the code.
- **Measured, never assumed.** Kernel settings are certified on real hardware, and every release is validated model by model with the output looked at.
- **Ours, and open.** Engine, tensor library, grammar engine, kernels and certification, all under Apache 2.0.

## Where we are going

A complete, open AI stack that you own end to end: more models, training and fine-tuning, NBX Code and Studio growing together, nbxtensor 2.0 in Rust. See the [roadmap](https://github.com/NeuroBrix/neurobrix/blob/main/docs/roadmap.md).

## Contribute

Everything here is Apache 2.0 and open to contributions.

- **Certify your GPU and share it.** Run `neurobrix autotune certify` on your card and open a pull request with the `certificate` template. See the [engine README](https://github.com/NeuroBrix/neurobrix#certify-your-gpu-and-share-it).
- **Report what breaks** on your hardware, and **request a model** through the [engine's issues](https://github.com/NeuroBrix/neurobrix/issues/new/choose).
- **Code:** read the [contributing guide](https://github.com/NeuroBrix/neurobrix/blob/main/CONTRIBUTING.md).

Built on open source and giving back to it: [Triton](https://github.com/triton-lang/triton), [triton-ext](https://github.com/triton-lang/triton-ext), and the authors of every model on the hub.

## Support NeuroBrix

NeuroBrix is open source and built in the open. If it saves you time or runs your models on the GPU you already own, you can help it grow through [GitHub Sponsors](https://github.com/sponsors/NeuroBrix).
Questions about supporting the project: contact@neurobrix.org

## Citation

If you use NeuroBrix in research or software, please cite the corresponding repository using GitHub's **"Cite this repository"** button or its `CITATION.cff` file: [`neurobrix`](https://github.com/NeuroBrix/neurobrix/blob/main/CITATION.cff), [`nbxtensor`](https://github.com/NeuroBrix/nbxtensor/blob/main/CITATION.cff), [`nbxgrammar`](https://github.com/NeuroBrix/nbxgrammar/blob/main/CITATION.cff).

---

<p align="center">
  <sub>© 2025–2026 Hocine Benkelaya. NeuroBrix engine released under the Apache License 2.0.<br>Developed by <a href="https://www.linkedin.com/in/hocine-benkelaya/">Hocine Benkelaya</a> · Supported and funded by <a href="https://neuralnetworkholding.com">Neural Network Holding Ltd</a> · Commercial distribution by <a href="https://wizworks.io">WizWorks OÜ</a></sub>
</p>
