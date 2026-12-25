<a href="https://szymonjedryczko.vercel.app/en">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./banners/github-dark.svg">
    <img src="./banners/github-light.svg" width="100%" alt="Szymon Jędryczko, AI Solutions Engineer">
  </picture>
</a>

I am an AI Solutions Engineer. I build applications that find answers in documents and show the source, so the answer can be checked. I also run language models on the user's own hardware, and detect and track objects in video. I write Python and Rust.

[Portfolio in English](https://szymonjedryczko.vercel.app/en) · <a href="https://szymonjedryczko.vercel.app/" lang="pl">Portfolio po polsku</a> · [LinkedIn](https://www.linkedin.com/in/szymon-jedryczko)

## What I build

- **Answers from documents (RAG).** You ask in plain language, and the program shows the file and page the answer came from. It searches by meaning and by keyword (BM25), then a second model, a reranker, orders the passages by relevance.
- **Language models on your own hardware.** I run open-weight models with llama.cpp on a local graphics card, so the documents stay out of the cloud. To try one in your browser, open [llm.wasm](https://netbr3ak.github.io/llm.wasm/); the first chat downloads 1.21 GB.
- **Objects in video.** A detection model, RF-DETR, finds objects and marks their outlines. The program then follows each object through the video and assigns it a class.
- **Data access for language models (MCP).** I write MCP servers that give a model read-only access to data.

## Open source

| Change | What I did |
|---|---|
| [Astro #18660](https://github.com/withastro/astro/pull/18660), merged 16 November 2026 | Fixed preloading of variable fonts when a page requests a range of weights, with a regression test. |
| [sherpa-onnx #4171](https://github.com/k2-fsa/sherpa-onnx/pull/4171), merged 27 November 2026 | Added progress reporting to the Rust API for speaker labelling (diarization), with a test. |
| [num2words #697](https://github.com/savoirfairelinux/num2words/pull/697), open, awaiting review | Corrects Polish ordinal numbers for whole thousands and millions. Without the change, the ordinal of 110,000 raises an error and the ordinal of 121,000 is misspelt. |
| [pyhdf #89](https://github.com/fhs/pyhdf/pull/89), open, awaiting review | Lets pyhdf read and write little-endian numeric datasets in HDF4 files. |

## Projects

These are my own projects, not client work. The ones on tenzanlogic.com belong to my software studio, Tenzan Logic.

| Project | What it does |
|---|---|
| [Paste Shield](https://tenzanlogic.com/paste-shield/) | Replaces the names, email addresses, card numbers and API keys it finds with labels, in your browser. It can miss some, so check the text before you share it. Paste the reply back to restore the values. |
| [Millwright](https://tenzanlogic.com/millwright/) | A production scheduling simulator with an invented factory of eight machines. Break one and watch the plan change. |
| [Helio](https://helio.tenzanlogic.com/helio/en/) | Finds inverters that stopped and estimates the lost energy and revenue. Example: one rooftop installation in the USA, public data, 2015. |
| [AstrOS](https://tenzanlogic.com/astros/) | Shows satellites and space debris on their orbits in your browser, calculated from the CelesTrak catalogue. Find the International Space Station. Rust and WebGPU. |
| [llm.wasm](https://netbr3ak.github.io/llm.wasm/) | Chat with Qwen3.5-2B in a browser tab. The first chat downloads a 1.21 GB model. [Source code](https://github.com/NetBr3ak/llm.wasm) |
| [Voxmill](https://tenzanlogic.com/en/voxmill/) | A cloud service that turns a meeting recording into a transcript with speaker labels. In development, not available yet. |
| [hdfour](https://github.com/NetBr3ak/hdfour) | Reads HDF4 and HDF-EOS2 files, used for some NASA satellite data, without the HDF4 C library. Rust, with Python and WebAssembly bindings. Work in progress. |
| [BETON](https://github.com/NetBr3ak/beton) | A plugin for Claude Code. Runs linters, type checks and related tests after each edit and rejects shortcuts such as skipped tests. |
| [Release Field Skills](https://github.com/NetBr3ak/release-field-skills) | Three agent skills that check a release: whether the shipped build installs, whether a published benchmark describes it, and whether older clients and files still work. |

## Research

[HSPMN](https://github.com/NetBr3ak/hspmn) is PyTorch research code for an unpublished manuscript on language models that combine recurrent layers with attention. An error in the training labels made the models learn the wrong target, so the recorded results are not valid as language-model results. The code is fixed, but the training has not been repeated yet. The README gives the details.

## Tools

- **LLM and RAG:** llama.cpp, vLLM, Qwen, Gemini API, Qdrant, BM25, rerankers, embeddings, MCP, Pydantic
- **Computer vision and audio:** PyTorch, RF-DETR, ONNX, TensorRT (FP16, INT8), OpenCV, whisper.cpp, sherpa-onnx
- **Code:** Python (FastAPI, pytest, uv), Rust (tokio, hyper, Tauri), TypeScript (React, Next.js), WebAssembly, SQL, Docker, Linux
- **Security:** prompt-injection defence, OpenID Connect, container hardening, penetration testing
