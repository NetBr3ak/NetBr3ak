<a href="https://szymonjedryczko.vercel.app/en">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./banners/github-dark.svg">
    <img src="./banners/github-light.svg" width="100%" alt="Szymon Jędryczko, AI Solutions Engineer">
  </picture>
</a>

I am an AI Solutions Engineer. I build applications that find answers in documents and recognise objects in camera footage, and I measure how well they work. I write Python and Rust.

[Portfolio in English](https://szymonjedryczko.vercel.app/en) · <a href="https://szymonjedryczko.vercel.app/" lang="pl">Portfolio po polsku</a> · [LinkedIn](https://www.linkedin.com/in/szymon-jedryczko)

## What I build

- **Answers from documents (RAG).** You ask in plain language, and the program shows the file and page the answer came from. I use hybrid search, which combines semantic search with BM25 keyword search. A reranker then puts the best match first.
- **Camera footage turned into data.** RF-DETR detects and segments objects, then the program tracks and classifies them.
- **Local language models.** I run open-weight models on a local GPU, so documents stay out of the cloud. Speculative decoding in llama.cpp speeds them up.
- **LLM applications and MCP servers.** Code checks the model's answer first, then a person approves it. The MCP servers give the model read-only access to data.

## Open source

| Change | What I did |
|---|---|
| [Astro #18660](https://github.com/withastro/astro/pull/18660), merged | Fixed preloading of variable fonts when a page requests a range of weights, with a regression test. |
| [sherpa-onnx #4171](https://github.com/k2-fsa/sherpa-onnx/pull/4171), merged | Added progress reporting to the Rust API for speaker labelling (diarization), with a test. |
| [num2words #697](https://github.com/savoirfairelinux/num2words/pull/697), open, awaiting review | Corrects compound Polish ordinals for thousands and millions. |
| [pyhdf #89](https://github.com/fhs/pyhdf/pull/89), open, awaiting review | Lets pyhdf read and write little-endian numeric datasets in HDF4 files. |

## Projects

| Project | What it does |
|---|---|
| [Paste Shield](https://tenzanlogic.com/paste-shield/) | Replaces names, email addresses and API keys with labels in your browser. Check the text before sharing it because detection can miss details. Paste the reply back to restore the values. |
| [Millwright](https://tenzanlogic.com/millwright/) | A production scheduling simulator. Stop one of eight machines and see which stations take over its orders. |
| [Helio](https://helio.tenzanlogic.com/helio/en/) | Estimates how much energy and revenue a solar installation lost while an inverter was offline. |
| [AstrOS](https://tenzanlogic.com/astros/) | Uses Rust and WebGPU to plot satellite orbits and space debris in your browser from CelesTrak data. Find the ISS and check the age of the orbital data. |
| [llm.wasm](https://netbr3ak.github.io/llm.wasm/) | Runs Qwen3.5-2B in your browser. The first chat requires a 1.21 GB model download. [Source code](https://github.com/NetBr3ak/llm.wasm) |
| [Voxmill](https://tenzanlogic.com/en/voxmill/) | Turns meeting recordings into transcripts with speaker labels. The cloud version is in development. |
| [hdfour](https://github.com/NetBr3ak/hdfour) | Reads HDF4 and HDF-EOS2 files, the formats of some NASA satellite data. Rust, with Python and WebAssembly bindings. Work in progress. |
| [BETON](https://github.com/NetBr3ak/beton) | Runs linters, type checks and related tests after each Claude Code edit, and rejects shortcuts such as skipped tests. |
| [Release Field Skills](https://github.com/NetBr3ak/release-field-skills) | Three agent skills that check a release before it ships. |

## Research

[HSPMN](https://github.com/NetBr3ak/hspmn) is PyTorch research code for a draft paper on a model that routes tokens to Gated DeltaNet or Native Sparse Attention, with dense baselines for comparison.

## Tools

- **LLM and RAG:** llama.cpp, vLLM, Qwen, Gemini API, Qdrant, BM25, rerankers, embeddings, MCP, Pydantic
- **Computer vision and ML:** PyTorch, RF-DETR, ONNX, TensorRT (FP16, INT8), OpenCV, whisper.cpp, sherpa-onnx
- **Code:** Python (FastAPI, pytest, uv), Rust (tokio, hyper, Tauri), TypeScript (React, Next.js), WebAssembly, SQL, Docker, Linux
- **Security:** prompt-injection defence, OpenID Connect, container hardening, penetration testing
