# Szymon Jędryczko

I build AI applications for employees and customers: document search that
combines meaning with keyword matching, assistants whose drafts a person
approves, and language models hosted on local hardware.

[Portfolio in English](https://szymonjedryczko.vercel.app/en) · <a href="https://szymonjedryczko.vercel.app/" lang="pl">Portfolio po polsku</a> · [LinkedIn](https://www.linkedin.com/in/szymon-jedryczko)

## Selected open-source work

| Project | What you can inspect |
|---|---|
| [Astro #18660](https://github.com/withastro/astro/pull/18660) | I reproduced and fixed a variable font preload bug, then added a regression test. The change was merged. |
| [hdfour](https://github.com/NetBr3ak/hdfour) | A read-only HDF4 and HDF-EOS2 reader in Rust, with Python and WebAssembly bindings. Tests compare its output with the reference HDF4 C library. |
| [BETON](https://github.com/NetBr3ak/beton) | Runs installed linters, type checkers and relevant tests after edits in Claude Code. It can follow local Python imports to find affected tests. |

## Outside work

**[Voxmill](https://tenzanlogic.com/en/voxmill/)** is an app that turns speech
into text offline on Apple computers. I wrote the app in Rust and TypeScript
using Tauri 2 and whisper.cpp. In September 2026 I measured Pro on FLEURS read
speech: a word error rate (WER) of 7.7% for 758 Polish recordings and 6.7% for
647 English recordings. WER counts errors per 100 reference words. I did not
measure meetings or interviews.
[Method and results](https://tenzanlogic.com/en/voxmill/help/#pliki).

**[HSPMN](https://github.com/NetBr3ak/hspmn)** (hybrid language models, 2026).
In an unreviewed draft paper, I described a model that routes tokens to Gated
DeltaNet or Native Sparse Attention. When reviewing the results,
I found incorrectly shifted training targets and access to future tokens.
Version 5.1.0 fixes the reference code. I have not repeated training at the
original scale. I retracted the claimed 3.32x speedup. An earlier report listed
0.95x for HSPMN v3.0 against a compiled dense model. That comparison predates
the fixes.
[Reproduction status](https://github.com/NetBr3ak/hspmn#reproduction-status).
