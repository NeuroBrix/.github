<p align="center">
  <img src="https://raw.githubusercontent.com/NeuroBrix/neurobrix/main/assets/logo_NeuroBrix.png" alt="NeuroBrix" width="220"/>
</p>

<h1 align="center">NeuroBrix</h1>

<p align="center">
  <strong>An open AI ecosystem that gives every GPU a life.</strong><br/>
  One engine. One container format. Every modality. Your hardware: Linux, Windows and macOS.
</p>

<p align="center">
  <a href="https://neurobrix.org">Website</a> ·
  <a href="https://neurobrix.org/models">Model Hub</a> ·
  <a href="https://github.com/NeuroBrix/neurobrix">Engine</a> ·
  <a href="https://github.com/NeuroBrix/nbxtensor">nbxtensor</a> ·
  <a href="https://github.com/NeuroBrix/nbxgrammar">nbxgrammar</a> ·
  <a href="https://github.com/NeuroBrix/nbx-code">NBX Code</a> ·
  <a href="https://github.com/NeuroBrix/neurobrix-studio">Studio</a> ·
  <a href="https://github.com/NeuroBrix/triton-ext">Triton for Apple GPUs</a>
</p>

<p align="center">
  <a href="https://pypi.org/project/neurobrix/"><img src="https://img.shields.io/pypi/v/neurobrix?color=6366f1&label=neurobrix" alt="neurobrix on PyPI"/></a>
  <a href="https://pypi.org/project/nbxtensor/"><img src="https://img.shields.io/pypi/v/nbxtensor?color=0ea5e9&label=nbxtensor" alt="nbxtensor on PyPI"/></a>
  <a href="https://pypi.org/project/nbxgrammar/"><img src="https://img.shields.io/pypi/v/nbxgrammar?color=f59e0b&label=nbxgrammar" alt="nbxgrammar on PyPI"/></a>
  <a href="https://pypi.org/project/nbx-code/"><img src="https://img.shields.io/pypi/v/nbx-code?color=ec4899&label=nbx-code" alt="nbx-code on PyPI"/></a>
  <a href="https://github.com/NeuroBrix/neurobrix-studio/releases/latest"><img src="https://img.shields.io/github/v/release/NeuroBrix/neurobrix-studio?color=14b8a6&label=Studio" alt="NeuroBrix Studio release"/></a>
  <a href="https://github.com/NeuroBrix/neurobrix/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-22c55e" alt="Apache 2.0"/></a>
  <a href="https://github.com/NeuroBrix/neurobrix/stargazers"><img src="https://img.shields.io/github/stars/NeuroBrix/neurobrix?style=social" alt="Stars"/></a>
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
- **Simple to use.** `pip install neurobrix`, then `neurobrix setup`, import a model, run it. One command line for every modality.
- **Light.** The engine does not drag a multi-gigabyte framework behind it. Our own tensor library replaces it.
- **Open standards.** One container format and one execution model for every model family, documented and open.
- **Hardware-neutral.** Linux, Windows and macOS. NVIDIA, AMD, Intel and Apple GPUs, by design: your GPU is described by a profile of facts, not by special cases in the code. Found a bug on your machine? Report it and we fix it.
- **Measured, never assumed.** Kernel settings are certified on real hardware, and every release is validated model by model through the real entry point, with the output looked at.
- **Ours, and open.** Our own engine, tensor library, grammar engine, kernels and certification, all under Apache 2.0. We study other projects and learn from the best of each.

## The ecosystem

| Project | What it is | Install |
|---|---|---|
| [**NeuroBrix Engine**](https://github.com/NeuroBrix/neurobrix) | The inference engine and its CLI. It reads `.nbx` containers and runs them with two engines: a **Triton engine** built on nbxtensor, without PyTorch, and an optional PyTorch engine. Prism plans memory and placement across your GPUs; tiling splits what does not fit. | **0.7.11** · `pip install neurobrix` + `neurobrix setup` |
| [**nbxtensor**](https://github.com/NeuroBrix/nbxtensor) | The torch-free tensor library behind the Triton engine: tensors, Triton kernels, planned memory and certified tuning, for NVIDIA, AMD, Intel and Apple GPUs. Reactivates the tensor cores of the V100. | **0.1.17** · `pip install nbxtensor` |
| [**nbxgrammar**](https://github.com/NeuroBrix/nbxgrammar) | NeuroBrix's grammar engine for constrained decoding, in Rust (std only): it compiles a JSON Schema, or a model's own tool-call format, into the token mask applied at every step, so a model can only write what the schema allows. Installed with `pip install neurobrix` where its wheels exist (Linux and macOS on x86_64 and ARM64, Windows on x86_64); the engine's OpenAI API uses it for `response_format: json_schema` and forced tool calls. | **0.1.1** · `pip install nbxgrammar` |
| [**NBX Code**](https://github.com/NeuroBrix/nbx-code) (command `nibux`) | The NeuroBrix coding agent, in your terminal, with the models you run yourself: one Rust binary, every command inside a sandbox the operating system enforces, any OpenAI-compatible server. | **0.1.2** · `pip install nbx-code` |
| [**NeuroBrix Studio**](https://github.com/NeuroBrix/neurobrix-studio) | The desktop application for everyone who does not live in a terminal, on Linux, Windows and macOS. A client of the engine, never a second way to run models. | **0.1.3** · [installers](https://github.com/NeuroBrix/neurobrix-studio/releases/tag/v0.1.3) |
| [**triton-ext (NeuroBrix build)**](https://github.com/NeuroBrix/triton-ext) | NeuroBrix's own build of Triton for Apple GPUs (Metal), built and packaged by NeuroBrix from the upstream backend proposal ([triton-ext#126](https://github.com/triton-lang/triton-ext/pull/126)). Ships the `nbx-triton-apple` wheels, so Triton runs on Apple Silicon today. | macOS arm64 wheels |
| [**Model Hub**](https://neurobrix.org/models) | The catalogue of ready-to-run `.nbx` containers (`nbx_container_version: "0.2"`), each under its own licence, accepted once at import. | 54 models |

## NBX Code

The NeuroBrix coding agent. You give it a task in your project, from your terminal, with the command `nibux`, and it works with the models you serve on your own machine. It is one Rust binary (no Node, no Python code), it runs every command inside a sandbox the operating system enforces, and it talks to any OpenAI-compatible server, first of all `neurobrix serve`. Linux, macOS and Windows.

```bash
pip install nbx-code                          # puts nibux on your PATH; brings neurobrix>=0.7.10
nibux engine setup                            # NeuroBrix's own setup for your GPU driver
neurobrix import Qwen/Qwen2.5-Coder-7B-Instruct --accept-license
neurobrix serve --model Qwen/Qwen2.5-Coder-7B-Instruct --http --http-port 8765

cd your-project
nibux chat --base-url http://127.0.0.1:8765/v1 --model Qwen/Qwen2.5-Coder-7B-Instruct
```

NBX Code asks before it writes a file or runs a command. It also works with llama.cpp, Ollama or any OpenAI-compatible server. More at [github.com/NeuroBrix/nbx-code](https://github.com/NeuroBrix/nbx-code).

## NeuroBrix Studio

The desktop application for everyone who does not live in a terminal, on Linux, Windows and macOS: pick a model, make an image, ask a question, on your own GPU. Studio is a client of the engine: it drives `neurobrix` and its serving daemon, never a second way to run models.

Download the installer for your system from the [v0.1.3 release](https://github.com/NeuroBrix/neurobrix-studio/releases/tag/v0.1.3) and check it against `SHA256SUMS.txt`: `.exe` or `.msi` on Windows, `.dmg` on macOS, `.deb`, `.AppImage` or `.rpm` on Linux. Studio installs the engine itself on first launch and keeps it up to date. To install it yourself instead:

```bash
pip install --upgrade neurobrix
neurobrix setup
```

More at [github.com/NeuroBrix/neurobrix-studio](https://github.com/NeuroBrix/neurobrix-studio).

## Get started

```bash
pip install neurobrix                         # the light install: Triton engine, no PyTorch
neurobrix setup                               # picks the build for your GPU
neurobrix import <model>                      # from the hub at neurobrix.org/models
neurobrix run --model <model> --prompt "..."
```

On a Mac, add the Metal build of Triton once:

```bash
python -m nbxtensor install-metal
```

Want the PyTorch engine as well? Run `pip install neurobrix` then `neurobrix setup --branch pytorch`.

## What runs today

**54 models in seven families, one engine, one command line:**

- **Language and code:** Qwen3.8-27B, Devstral-Small-2-24B, GLM-4.7-Flash, Qwen3-30B-A3B, Qwen3-Coder-30B-A3B, Qwen2.5-Coder-7B, DeepSeek-Coder-V2-Lite, DeepSeek-MoE-16B, Granite 3.1, TinyLlama
- **Vision-language and omni:** Qwen3-Omni, Qwen3-VL, MiniCPM-o 4.5, Ming-Lite-Omni, GLM-4.1V, Janus-Pro: models that read, see, hear, speak and draw
- **Speech recognition and audio understanding:** Whisper Large, Whisper v3 Turbo, Parakeet, Canary-Qwen, Granite Speech, Voxtral
- **Speech synthesis:** Kokoro, VibeVoice, Orpheus, OpenAudio S1, Chatterbox
- **Image generation:** Z-Image-Turbo, Sana (1K and 4K), PixArt-Σ, PixArt-α, Flex.1
- **Video generation:** Wan 2.1 (text, image and VACE), CogVideoX, Allegro, Open-Sora 2, SANA-Video, Mochi
- **Upscaling:** Real-ESRGAN, HAT, SwinIR, Swin2SR

Every model is validated through the real entry point, on both engines, with its output looked at; a release re-runs what it changes.

**Serving, today.** `neurobrix serve --http` keeps a model loaded and speaks the OpenAI API: chat with tools and constrained decoding (`response_format: json_schema`, forced tool calls), completions, images, speech and transcription. Long conversations reach past the card into host memory, and a conversation that comes back prefills only what is new.

## Where we are going

NeuroBrix started as an inference engine. It will not stop there: the goal is a complete, open AI stack that you own end to end.

**Next, in order** (no date is promised: each step is published when it is proven on real hardware):

1. **Adding a model becomes a declaration.** The tools that build containers are being reorganised so that a new model is described by an entry (its identity and the envelope it was made for) rather than by new code.
2. **New models.** Coding models first, then more vision-language, speech-synthesis and image-generation models.
3. **NBX Code** grows: 0.1.2 is out, and more agent work follows.
4. **The Intel backend, carried further.** More Intel GPUs, with the reports of the people who run them.
5. **nbxtensor 2.0 in Rust**, then the engine itself.
6. **Training and fine-tuning.**

The full text is the [roadmap](https://github.com/NeuroBrix/neurobrix/blob/main/docs/roadmap.md). The themes behind it:

- **Faster, step by step.** Kernel fusion, graph-level simplification (operations that cancel out are never computed) and per-model tuning. We publish a speed figure only against a vendor reference run on the same machine.
- **Every processor.** AMD and Intel GPUs through Triton, many-core CPUs used to their last core, ARM64 laptops and phones, and accelerators beyond GPUs. Multi-GPU across NVLink, PCIe and network links, chosen from the hardware profile.
- **Community-certified hardware.** The goal: every GPU class is certified once by its owners, shared through a pull request, and served to everyone who has that card.
- **Training.** nbxtensor will grow from inference into training and fine-tuning: the same library, the same certified kernels. A model has an envelope it was trained for; taking it beyond that envelope calls for a fine-tune, and NeuroBrix will do it itself.
- **Agents.** NBX Code (command `nibux`), the NeuroBrix coding agent in Rust, independent of the model, then multimodal assistants that see, hear and speak, all running on your machine.
- **Integration.** A JSON interface for every command, a terminal UI, and NeuroBrix as an engine inside other tools.
- **Studio for everyone.** One installer that brings the engine, the models and a real interface to people who will never open a terminal.
- **Rust, step by step.** The grammar engine first (nbxgrammar, shipped with 0.6.5), then the agent (NBX Code), then nbxtensor 2.0: the tensor library rewritten in Rust for speed and safety; later, the engine itself.
- **An open model standard.** `.nbx` as a common container for any model, any family and any hardware: one format the whole ecosystem can read.

## Contribute

Everything here is Apache 2.0 and open to contributions.

- **Certify your GPU and share it.** Run `neurobrix autotune certify` on your card and open a pull request with the `certificate` template. Every class you certify is served to everyone who has that card. See the [engine README](https://github.com/NeuroBrix/neurobrix#certify-your-gpu-and-share-it).
- **Report what breaks** on your hardware, and **request a model** through the [engine's issues](https://github.com/NeuroBrix/neurobrix/issues/new/choose).
- **Code:** read the [contributing guide](https://github.com/NeuroBrix/neurobrix/blob/main/CONTRIBUTING.md).

Built on open source and giving back to it: [Triton](https://github.com/triton-lang/triton), [triton-ext](https://github.com/triton-lang/triton-ext), and the authors of every model on the hub. We send our fixes upstream.

## Citation

If you use NeuroBrix in research or software, please cite the corresponding repository using GitHub's **"Cite this repository"** button or its `CITATION.cff` file: [`neurobrix`](https://github.com/NeuroBrix/neurobrix/blob/main/CITATION.cff), [`nbxtensor`](https://github.com/NeuroBrix/nbxtensor/blob/main/CITATION.cff), [`nbxgrammar`](https://github.com/NeuroBrix/nbxgrammar/blob/main/CITATION.cff).

---

<p align="center">
  <sub>© 2025–2026 Hocine Benkelaya. NeuroBrix engine released under the Apache License 2.0.<br>Developed by <a href="https://www.linkedin.com/in/hocine-benkelaya/">Hocine Benkelaya</a> · Supported and funded by <a href="https://neuralnetworkholding.com">Neural Network Holding Ltd</a> · Commercial distribution by <a href="https://wizworks.io">WizWorks OÜ</a></sub>
</p>
