<p align="center">
  <img src="https://raw.githubusercontent.com/NeuroBrix/neurobrix/main/assets/logo_NeuroBrix.png" alt="NeuroBrix" width="220"/>
</p>

<h1 align="center">NeuroBrix</h1>

<p align="center">
  <strong>The NeuroBrix AI ecosystem: giving every GPU a life.</strong><br/>
  One engine. One container format. Every modality. Your hardware: Linux, Windows and macOS.
</p>

<p align="center">
  <a href="https://neurobrix.org">Website</a> ·
  <a href="https://neurobrix.org/models">Model Hub</a> ·
  <a href="https://docs.neurobrix.org">Documentation</a> ·
  <a href="https://github.com/NeuroBrix/neurobrix">Engine</a> ·
  <a href="https://github.com/NeuroBrix/nbxtensor">nbxtensor</a> ·
  <a href="https://github.com/NeuroBrix/nbxgrammar">nbxgrammar</a> ·
  <a href="https://github.com/NeuroBrix/nbx-code">NBX Code</a> ·
  <a href="https://github.com/NeuroBrix/neurobrix-studio">Studio</a>
</p>

<p align="center">
  <a href="https://pypi.org/project/neurobrix/"><img src="https://img.shields.io/pypi/v/neurobrix?color=6366f1&label=neurobrix" alt="neurobrix on PyPI"/></a>
  <a href="https://pypi.org/project/nbxtensor/"><img src="https://img.shields.io/pypi/v/nbxtensor?color=0ea5e9&label=nbxtensor" alt="nbxtensor on PyPI"/></a>
  <a href="https://pypi.org/project/nbxgrammar/"><img src="https://img.shields.io/pypi/v/nbxgrammar?color=f59e0b&label=nbxgrammar" alt="nbxgrammar on PyPI"/></a>
  <a href="https://pypi.org/project/nbx-code/"><img src="https://img.shields.io/pypi/v/nbx-code?color=10b981&label=nbx-code" alt="nbx-code on PyPI"/></a>
  <a href="https://github.com/NeuroBrix/neurobrix/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-22c55e" alt="Apache 2.0"/></a>
  <a href="https://github.com/sponsors/NeuroBrix"><img src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=githubsponsors&logoColor=white" alt="Sponsor NeuroBrix"/></a>
</p>

---

## Why NeuroBrix exists

Running AI on your own machine today means stacking layers you did not choose: a framework of several gigabytes, a different runtime for each kind of model, glue code between them, and a different recipe for every vendor's GPU.

NeuroBrix removes the layers. A model becomes **one `.nbx` container**: its graph, its weights and everything needed to run it. **One engine** reads that container and runs it, whatever the model is (a chat model, a speech recogniser, a voice, an image or a video generator) and whatever the hardware is. No per-model code, no glue, no hidden dependency.

What we believe:

- **No hardware is obsolete.** Software walks away from a machine long before its silicon stops working. NeuroBrix gives the hardware you already own a new life.
- **AI is not an API, and not only a language model.** It is a neural network: text, image, audio, video, measurement, prediction. One engine runs them all.
- **A function, not a giant.** The real world needs one model that does one job, on the hardware already there. Small machines and large ones use the same engine, the same library and the same tools.
- **AI belongs on your own hardware.** Local, private, under your control: a workstation, a laptop, a server in a closet.
- **Simple to use.** `pip install neurobrix`, import a model, run it. One command line for every modality.
- **Light.** The engine does not drag a multi-gigabyte framework behind it. Our own tensor library replaces it.
- **Open standards.** One container format and one execution model for every model family, documented and open.
- **Hardware-neutral.** Linux, Windows and macOS. Your GPU is described by a profile of facts, not by special cases in the code, across NVIDIA, AMD, Intel, and Apple GPUs.
- **Measured, never assumed.** Kernel settings are certified on real hardware, and every release is validated model by model through the real entry point, with the output looked at.
- **Ours, and open.** Our own engine, tensor library, grammar engine, kernels and certification, all under Apache 2.0. We study other projects and learn from the best of each.

## The ecosystem

| Project | What it is | Status |
|---|---|---|
| [**NeuroBrix Engine**](https://github.com/NeuroBrix/neurobrix) | The inference engine and its CLI. Reads `.nbx` v0.2 unified containers through a strict dual-branch architecture: a zero-Torch **Triton engine** (`triton/`, powered by `nbxtensor`) and an independent **PyTorch engine** (`pytorch/`). Prism plans memory and placement across GPUs; tiling splits what does not fit. | **0.8** · `pip install neurobrix` |
| [**nbxtensor**](https://github.com/NeuroBrix/nbxtensor) | Torch-free tensor library with a standalone public API, `_nbxtensor_native` Rust micro-core, planned virtual memory (`SegmentPool`, `SlabAllocator`, `PagedKVCache`, `FrozenPlan`), and zero-sweep certified tuning across NVIDIA, AMD, Intel, and Apple GPUs. | **0.2** · `pip install nbxtensor` |
| [**nbxgrammar**](https://github.com/NeuroBrix/nbxgrammar) | Rust grammar engine for constrained decoding (`json_schema` and forced tool calls), shipping native wheels across Linux, macOS, and Windows (x86_64 and ARM64). | **0.1** · `pip install nbxgrammar` |
| [**NBX Code**](https://github.com/NeuroBrix/nbx-code) (command `nibux`) | The NeuroBrix coding agent, in your terminal, working with the models you run locally. | **0.1** · `pip install nbx-code` |
| [**NeuroBrix Studio**](https://github.com/NeuroBrix/neurobrix-studio) | Official desktop application for Linux, Windows, and macOS (Tauri/Rust): a source-available client of the engine and NBX Code (under the NeuroBrix Studio Source-Available License 1.0), never a second inference stack. | **0.1** · Source-available |
| [**Model Hub**](https://neurobrix.org/models) | Catalogue of `.nbx` v0.2 unified containers across 65 certified models in 7 families, each under its own upstream licence. | 65 certified models |

## NBX Code

The NeuroBrix coding agent. You give it a task in your project, from your terminal, with the command `nibux`, and it works with the models you serve on your own machine. Follow it at [github.com/NeuroBrix/nbx-code](https://github.com/NeuroBrix/nbx-code).

## Get started

```bash
pip install neurobrix                         # the light install: Triton engine, no PyTorch
neurobrix setup                               # configure your hardware profile and environment
neurobrix import <model>                      # direct import from neurobrix.org/models, no account required
neurobrix run --model <model> --prompt "..."
```

On a Mac with Apple Silicon, add the Metal build of Triton once:

```bash
python -m nbxtensor install-metal
```

Want the PyTorch engine as well? Run `neurobrix setup --branch pytorch`.

## What runs today

**65 certified models in 7 families, one engine, one command line:**

- **Language, reasoning and code:** Gemma 4 (E4B, 12B, 26B-A4B, 31B), MedGemma 2 (E4B, 26B-A4B), Phi-4-reasoning, DeepSeek-Prover-V2-7B, Qwen3.8-27B, Devstral-Small-2-24B, GLM-4.7-Flash, Qwen3-30B-A3B, Qwen3-Coder-30B-A3B, Qwen2.5-Coder-14B, Qwen2.5-Coder-7B, DeepSeek-Coder-V2-Lite, DeepSeek-MoE-16B, Granite 3.1, TinyLlama
- **Vision-language and omni:** Qwen3-Omni, Qwen3-VL, MiniCPM-o 4.5, Ming-Lite-Omni, GLM-4.1V, Janus-Pro: models that read, see, hear, speak and draw
- **Speech recognition and audio understanding:** Whisper Large, Whisper v3 Turbo, Parakeet, Canary-Qwen, Granite Speech, Voxtral
- **Speech synthesis:** Kokoro, VibeVoice, Orpheus, OpenAudio S1, Chatterbox
- **Image generation:** Z-Image-Turbo, Sana (1K and 4K), PixArt-Σ, PixArt-α, Flex.1
- **Video generation:** Wan 2.2, Wan 2.1 (text, image and VACE), CogVideoX, Allegro, Open-Sora 2, SANA-Video, Mochi
- **Upscaling:** Real-ESRGAN, DRCT (drct-x4), HAT, SwinIR, Swin2SR

Every model is validated through the real entry point, on both engines, with its output looked at; a release re-runs what it changes.

**Serving, today.** `neurobrix serve --http` keeps a model loaded and speaks the OpenAI API: chat with tools and constrained decoding (`response_format: json_schema`, forced tool calls), completions, images, video, speech and transcription. Long conversations reach past the card into host memory, and a conversation that comes back prefills only what is new.

## Embed NeuroBrix in your application

**NeuroBrix Engine** is a universal inference engine designed to be embedded or driven by any application (desktop app, backend service, IDE plugin, CLI tool, or agent workflow) without hardcoding model names or per-family pipelines:

- **Local OpenAI-compatible HTTP server** (`neurobrix serve --http`): text, tool calling and JSON Schema constrained decoding, vision/audio/video inputs, image and video generation, text-to-speech, speech-to-text, plus dynamic capability discovery through `GET /v1/models` and `GET /v1/capabilities`.
- **Machine-readable CLI JSON**: `neurobrix info --json`, `neurobrix list --json`, and `neurobrix inspect <model> --json` for environment inspection, inventory, and container capabilities.

Start with the official guides and references:

- [Embedding Guide (`docs/guide/embedding.md`)](https://github.com/NeuroBrix/neurobrix/blob/main/docs/guide/embedding.md)
- [Flags Reference (`docs/reference/flags.md`)](https://github.com/NeuroBrix/neurobrix/blob/main/docs/reference/flags.md)
- [CLI Reference (`docs/reference/cli.md`)](https://github.com/NeuroBrix/neurobrix/blob/main/docs/reference/cli.md)
- [Documentation Portal (`docs.neurobrix.org`)](https://docs.neurobrix.org)

## Where we are going

NeuroBrix started as an inference engine. It will not stop there: the goal is a complete, open AI stack that you own end to end.

**Next, in order** (no date is promised: each step is published when it is proven on real hardware):

1. **Expanding the certified model catalogue.** Growing our container factory coverage across coding, reasoning, vision-language, speech, image, video, and upscaling models.
2. **Broadening hardware coverage and community certification.** Expanding NVIDIA, AMD, Intel, and Apple GPU hardware profiles and certified kernel settings in `nbxtensor`.
3. **Deeper developer integration.** First-class embedding workflows, machine-readable capability contracts, and tooling built on top of the local engine.
4. **Training and fine-tuning.**

The full text is the [roadmap](https://github.com/NeuroBrix/neurobrix/blob/main/docs/roadmap.md). The themes behind it:

- **Faster, step by step.** Kernel fusion, graph-level simplification (operations that cancel out are never computed) and per-model tuning. We publish a speed figure only against a vendor reference run on the same machine.
- **Every processor.** NVIDIA, AMD, Intel, and Apple GPUs through Triton, many-core CPUs used to their last core, ARM64 laptops and phones, and accelerators beyond GPUs. Multi-GPU across NVLink, PCIe and network links, chosen from the hardware profile.
- **Community-certified hardware.** The goal: every GPU class is certified once by its owners, shared through a pull request, and served to everyone who has that card.
- **Training.** `nbxtensor` will grow from inference into training and fine-tuning: the same library, the same certified kernels. A model has an envelope it was trained for; taking it beyond that envelope calls for a fine-tune, and NeuroBrix will do it itself.
- **Agents.** `NBX Code` (command `nibux`), the NeuroBrix coding agent in Rust, already runs locally on your models; next come multimodal assistants that see, hear and speak, all running on your machine.
- **Integration.** A JSON interface for every command, an OpenAI-compatible HTTP API with `/v1/capabilities`, and NeuroBrix as an embedded engine inside other tools.
- **Studio for everyone.** `NeuroBrix Studio` brings the engine, the models and a desktop interface to people who never open a terminal.
- **An open model standard.** `.nbx` as a common container for every model family across supported hardware: one format the whole ecosystem can read.

## Contribute

Our open-source components (`NeuroBrix Engine`, `nbxtensor`, `nbxgrammar`, and `NBX Code`) are released under Apache 2.0 and open to contributions; `NeuroBrix Studio` is source-available under the NeuroBrix Studio Source-Available License 1.0.

- **Certify your GPU and share it.** Run `neurobrix autotune certify` on your card and open a pull request with the `certificate` template. Every class you certify is served to everyone who has that card. See the [engine README](https://github.com/NeuroBrix/neurobrix#certify-your-gpu-and-share-it).
- **Report what breaks** on your hardware, and **request a model** through the [engine's issues](https://github.com/NeuroBrix/neurobrix/issues/new/choose).
- **Code:** read the [contributing guide](https://github.com/NeuroBrix/neurobrix/blob/main/CONTRIBUTING.md).

Built on open source and giving back to it: [Triton](https://github.com/triton-lang/triton), [triton-ext](https://github.com/triton-lang/triton-ext), and the authors of every model on the hub. We send our fixes upstream.

## Support NeuroBrix

NeuroBrix is open source and built in the open. If it saves you time or runs your models on the hardware you already own, you can help it grow through [GitHub Sponsors](https://github.com/sponsors/NeuroBrix) or at [neurobrix.org/sponsoring](https://neurobrix.org/sponsoring).
Questions about supporting the project: contact@neurobrix.org

## Citation

If you use NeuroBrix in research or software, please cite the corresponding repository using GitHub's **"Cite this repository"** button or its `CITATION.cff` file: [`neurobrix`](https://github.com/NeuroBrix/neurobrix/blob/main/CITATION.cff), [`nbxtensor`](https://github.com/NeuroBrix/nbxtensor/blob/main/CITATION.cff), [`nbxgrammar`](https://github.com/NeuroBrix/nbxgrammar/blob/main/CITATION.cff).

---

<p align="center">
  <sub>© 2025–2026 Hocine Benkelaya. NeuroBrix open-source components released under the Apache License 2.0; NeuroBrix Studio under the NeuroBrix Studio Source-Available License 1.0.<br>Developed by <a href="https://www.linkedin.com/in/hocine-benkelaya/">Hocine Benkelaya</a> · Supported and funded by <a href="https://neuralnetworkholding.com">Neural Network Holding Ltd</a></sub>
</p>
