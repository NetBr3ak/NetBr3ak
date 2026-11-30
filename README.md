# Szymon Jędryczko

AI engineer in Kraków. Almost 4 years in IT, AI projects at Emitel S.A. since 2025. I build LLM and RAG applications and MCP servers, run models locally and work on computer vision, in Python and Rust.

[Portfolio in English](https://szymonjedryczko.vercel.app/en) · <a href="https://szymonjedryczko.vercel.app/" lang="pl">Portfolio po polsku</a> · [LinkedIn](https://www.linkedin.com/in/szymon-jedryczko)

## Recent work

- **Computer vision:** I detect and segment objects with RF-DETR, then track and classify them. RF-DETR Seg-Large segments a 2560 × 1440 frame in 80–120 ms on one graphics card.
- **RAG:** the model answers from documents. I combine search by meaning with BM25 keyword search, and a reranker sets the order of results. In [my demo](https://tenzanlogic.com/desk/en/ask/), every quote links to its page in the PDF.
- **Local inference:** speculative decoding in llama.cpp sped up an open language model on one graphics card from 63–75 to 97–122 tokens per second.
- **LLM applications and MCP:** I write MCP servers and LLM applications in Python and Rust, with function calling and structured output. The model proposes, code checks the output, and a person approves it.

## What I work with

**LLM and RAG:** llama.cpp, vLLM, Qwen, Gemini API, Qdrant, BM25, RRF, rerankers, embeddings, speculative decoding, MCP, pydantic

**Computer vision and ML:** PyTorch, RF-DETR, RT-DETR, ONNX, TensorRT, TensorRT-LLM, FP16 and INT8 quantization, Triton kernels, OpenCV, whisper.cpp, sherpa-onnx

**Code and data:** Python: FastAPI, pytest, uv; Rust: tokio, hyper, Tauri; TypeScript: React, Next.js; WebAssembly, SQL, PostgreSQL, DuckDB, pandas, Docker, Linux, CI/CD, Playwright

**Security:** prompt-injection defence, OpenID Connect, container hardening, penetration testing

## Open-source contributions

| Project | Status | What I did |
|---|---|---|
| [Astro #18660](https://github.com/withastro/astro/pull/18660) | Merged | I fixed how Astro preloads a variable font for a range of weights and added a regression test. |
| [sherpa-onnx #4171](https://github.com/k2-fsa/sherpa-onnx/pull/4171) | Merged | I added progress reporting to the Rust API for speaker diarization, with a test. |
| [num2words #697](https://github.com/savoirfairelinux/num2words/pull/697) | Open, awaiting review | The fix corrects compound Polish ordinals in the thousands and millions in a library that turns numbers into words, and adds regression tests. |
| [pyhdf #89](https://github.com/fhs/pyhdf/pull/89) | Open, awaiting review | The fix lets pyhdf read and write little-endian numeric datasets in HDF4 files, and adds tests. |
| [OpenClaw #127562](https://github.com/openclaw/openclaw/issues/127562#issuecomment-5382681337) | Issue comment | I explained which request changes invalidate the Amazon Bedrock prompt cache and backed sorting the tools by name. Another contributor wrote the fix. |

## Projects

**[Voxmill](https://tenzanlogic.com/en/voxmill/)** turns speech into text offline
on Apple computers. I wrote it in Rust and TypeScript with Tauri 2 and
whisper.cpp. On FLEURS read speech, its Pro model makes 7.7 errors per 100 words
in Polish and 6.7 in English.
[Method and results](https://tenzanlogic.com/en/voxmill/help/#pliki).

| Project | What it does | Link |
|---|---|---|
| KSeF Guard | A register of invoices issued outside KSeF, Poland's e-invoicing system. It counts the legal deadline for sending each invoice in business days and produces a PDF proof that the deadline was met. Invoice data stays in the browser. | [Live demo, in Polish](https://tenzanlogic.com/ksefguard/) |
| Ask | Answers questions in Polish and English about a fictional company's documents, quotes a sentence with its PDF page and refuses when the evidence is too thin. | [Live demo](https://tenzanlogic.com/desk/en/ask/) |
| TinyServe | A small language model runs in the browser on the graphics card with WebGPU, without a server. The app's views show what the model does at each token. | [Live demo](https://tinyserve.tenzanlogic.com/tinyserve/) |
| Paste Shield | Before you paste a text into a chatbot, it replaces names, email addresses, numbers, API keys and passwords with labels, then puts the real values back into the reply. The AI model runs in the browser. | [Live demo](https://tenzanlogic.com/paste-shield/) |
| AstrOS | A Rust engine computes satellite orbits on the graphics card with WebGPU and draws up to 50,000 objects at once in the browser. 16,738 of them are real objects from the CelesTrak catalogue; the rest are generated. | [Live demo](https://tenzanlogic.com/astros/) |
| hdfour | A Rust reader for HDF4 and HDF-EOS2 files, the formats of some NASA satellite data, with Python and WebAssembly bindings. Tests compare every value with the HDF4 C library. Work in progress. | [Repository](https://github.com/NetBr3ak/hdfour) |
| BETON | A Claude Code plugin: after each edit it runs linters, type checks and the tests related to the change, and rejects shortcuts such as noqa comments and skipped tests. | [Repository](https://github.com/NetBr3ak/beton) |
| Release Field Skills | Three agent skills for release time: does the shipped build install, does a published number describe the shipped program, does an older client or file still work. | [Repository](https://github.com/NetBr3ak/release-field-skills) |
| Millwright | A shop-floor simulator in the browser: eight machines take orders, break down and recover, and a scheduler assigns each next order. | [Live demo](https://tenzanlogic.com/millwright/) |

## Research

**[HSPMN](https://github.com/NetBr3ak/hspmn)**: research code in PyTorch for a draft
paper on a model that routes tokens to Gated DeltaNet or Native Sparse Attention.
The repository also includes dense baselines for comparison.
