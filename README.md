# Szymon Jędryczko

AI engineer in Kraków with almost 4 years in IT (since January 2023). Since April 2025 I have taken AI projects at Emitel S.A. from idea to production: LLM applications, RAG, MCP servers, local inference and computer vision, in Python and Rust. In my vision system, RF-DETR Seg-Large segments a 2560 × 1440 frame in 80–120 ms on one graphics card, and I publish every number with the method used to measure it.

[Portfolio in English](https://szymonjedryczko.vercel.app/en) · <a href="https://szymonjedryczko.vercel.app/" lang="pl">Portfolio po polsku</a> · [LinkedIn](https://www.linkedin.com/in/szymon-jedryczko)

## Recent work

- **Computer vision:** I built an RF-DETR system for camera streams that detects, tracks and classifies objects and reads licence plates. A separate RF-DETR Large detector, fine-tuned on 1,439 images, reaches 77.2% mAP@50 on 147 held-out test images.
- **MCP servers in Rust:** I built read-only MCP servers, the services that give AI assistants access to company data, and ported most of them from Python to Rust. Each of the 97 reference replies matches the Python version byte for byte. Tuning and a result cache raised one Rust server from 198 to 427 requests per second, and to 283 without the cache (load test: 2 cores, 64 concurrent connections, 1,751 cases).
- **Local inference:** speculative decoding in llama.cpp sped up an open language model on one graphics card from 63–75 to 97–122 tokens per second (measured before and after the change).
- **LLM apps in production:** an IT service desk assistant drafts tickets from Polish descriptions with LLM function calling. Checks in code validate the model's output, and a ticket goes ahead only after the user confirms it. A mobile app that drafts expenses from voice or text and a risk analysis app also run in production.

## What I work with

**LLM and RAG:** llama.cpp, vLLM, Qwen, Gemini API, Qdrant, BM25, RRF, rerankers, embeddings, speculative decoding, MCP, pydantic

**Computer vision and ML:** PyTorch, RF-DETR, RT-DETR, ONNX, TensorRT, TensorRT-LLM, FP16 and INT8 quantization, Triton kernels, OpenCV, whisper.cpp, sherpa-onnx

**Code and data:** Python (FastAPI, pytest, uv), Rust (tokio, hyper, Tauri), TypeScript (React, Next.js), WebAssembly, SQL, PostgreSQL, DuckDB, pandas, Docker, Linux, CI/CD, Playwright

**Security:** prompt-injection defence, OpenID Connect, container hardening, penetration testing (Burp Suite, Metasploit, Nmap)

## Open-source contributions

| Project | Status | What I did |
|---|---|---|
| [Astro #18660](https://github.com/withastro/astro/pull/18660) | Merged on 16 November 2026 | I reproduced and fixed a variable font preload bug, then added a regression test. |
| [sherpa-onnx #4171](https://github.com/k2-fsa/sherpa-onnx/pull/4171) | Merged on 27 November 2026 | I added progress reporting to the Rust API for speaker diarization (who spoke when), with a test. |
| [num2words #697](https://github.com/savoirfairelinux/num2words/pull/697) | Open, awaiting review | The library raised an error for Polish ordinals such as 110,000 and built a wrong form for 121,000. My fix builds the correct compound form and adds regression tests. |
| [pyhdf #89](https://github.com/fhs/pyhdf/pull/89) | Open, awaiting review | pyhdf refused to read or write numeric SDS datasets in HDF4 files when their type carried the little-endian flag. My fix clears that flag when it picks the buffer type, and adds tests. |
| [OpenClaw #127562](https://github.com/openclaw/openclaw/issues/127562#issuecomment-5382681337) | Issue comment; fix by another contributor, shipped in 2026.10.5 | In the issue on Amazon Bedrock prompt-cache misses, I explained which request changes invalidate the cache and backed sorting the tools by name. The 2026.10.5 release notes thank the author of the fix, me and one other person. |

## Projects

**[Voxmill](https://tenzanlogic.com/en/voxmill/)** is an app that turns speech
into text offline on Apple computers. I wrote the app in Rust and TypeScript
using Tauri 2 and whisper.cpp. In September 2026 I measured the Pro model on FLEURS read
speech: a word error rate (WER) of 7.7% for 758 Polish recordings and 6.7% for
647 English recordings. WER counts errors per 100 reference words. I did not
measure meetings or interviews.
[Method and results](https://tenzanlogic.com/en/voxmill/help/#pliki).

| Project | What it does | Link |
|---|---|---|
| KSeF Guard | A register of invoices issued outside KSeF, Poland's e-invoicing system. It counts the legal deadline for sending each invoice in business days, holidays included, and produces a PDF proof that the deadline was met. Invoice data stays in the browser. | [Live demo, in Polish](https://tenzanlogic.com/ksefguard/) |
| Ask | Answers questions in Polish and English about a fictional company's documents, quotes a sentence with its PDF page and refuses when the evidence is too thin. | [Live demo](https://tenzanlogic.com/desk/en/ask/) |
| TinyServe | A small language model runs in the browser on the graphics card (WebGPU), with no server. Seven views show what the model does at each token. | [Live demo](https://tinyserve.tenzanlogic.com/tinyserve/) |
| Paste Shield | Before you paste a text into a chatbot, it replaces names, email addresses, numbers, API keys and passwords with labels, then puts the real values back into the reply. The AI model runs in the browser. | [Live demo](https://tenzanlogic.com/paste-shield/) |
| AstrOS | A Rust engine computes satellite orbits on the graphics card and draws up to 50,000 objects at once in the browser. | [Live demo](https://tenzanlogic.com/astros/) |
| hdfour | A read-only HDF4 and HDF-EOS2 reader in Rust, with Python and WebAssembly bindings. Golden tests compare every value with the HDF4 C library, byte for byte. Release v0.1.0, work in progress. | [Repository](https://github.com/NetBr3ak/hdfour) |
| BETON | Runs installed linters, type checkers and relevant tests after edits in Claude Code. It follows local Python imports to find affected tests and rejects shortcuts such as noqa comments and skipped tests. | [Repository](https://github.com/NetBr3ak/beton) |
| Release Field Skills | Three agent skills for release time: does the shipped build install, does a published number describe the shipped program, does an older client or file still work. | [Repository](https://github.com/NetBr3ak/release-field-skills) |
| Millwright | A shop-floor simulator in the browser: eight machines take orders, break down and recover, and a scheduler assigns each next order. | [Live demo](https://tenzanlogic.com/millwright/) |

## Research

**[HSPMN](https://github.com/NetBr3ak/hspmn)** (2026): research code in PyTorch
for an unreviewed draft paper on a model that routes tokens to Gated DeltaNet or
Native Sparse Attention, with dense baselines for comparison and tests that run
on a CPU.
