# Awesome LLM Inference Engines — a reading-first registry

> The inference-engine landscape re-sorts every quarter. Most awesome lists answer *"what should I deploy?"* This one answers *"what should I **read**, and in what order, to learn inference-engine design?"* — engines are organized by **design intent** and **code auditability**, not only by benchmarks. A quick-pick matrix at the top serves readers who just want to choose one.

**Why this exists**: the interesting problems in this space (MoE expert offload, tiered storage, batch-1 matvec paths, cache/state management, backend abstraction) are not visible from feature tables or leaderboards. They are visible from code. This registry tells you which codebase teaches which lesson, and which pairs are worth reading *against each other*.

Star counts are a snapshot of **2026-12-13** — this space moves fast; treat them as orientation, not truth.

## Contents

- [Quick pick — what should I deploy?](#quick-pick--what-should-i-deploy)
- [Engines by category](#engines-by-category)
  - [Serving engines (datacenter)](#serving-engines-datacenter)
  - [Local-first engines](#local-first-engines)
  - [Offload & tiered storage (model > RAM + VRAM)](#offload--tiered-storage-model--ram--vram)
  - [New-generation / research-grade engines](#new-generation--research-grade-engines)
- [How to read this space](#how-to-read-this-space) — reading order, criteria, comparative pairs
- [Reading notes](#reading-notes)
- [Contribute](#contribute)

## Quick pick — what should I deploy?

| You want to… | Start with | Then consider |
|---|---|---|
| Serve a cluster / production API | [vLLM](https://github.com/vllm-project/vllm) | [SGLang](https://github.com/sgl-project/sglang), [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) (NVIDIA-heavy), [LMDeploy](https://github.com/InternLM/lmdeploy) |
| Run models on your own machine, easily | [ollama](https://github.com/ollama/ollama) | [llama.cpp](https://github.com/ggml-org/llama.cpp) (one layer down, more control), [MLX](https://github.com/ml-explore/mlx) on Apple silicon |
| Run a model bigger than RAM+VRAM (MoE) | [Strata](https://github.com/Niko1221/Strata) | [KTransformers](https://github.com/kvcache-ai/ktransformers); [FlexLLMGen](https://github.com/FMInference/FlexLLMGen) for the classic lineage |
| On phone / embedded | [MNN](https://github.com/alibaba/MNN) | — |

## Engines by category

### Serving engines (datacenter)

| Engine | Stars | Why it exists / what it teaches |
|---|---|---|
| [vLLM](https://github.com/vllm-project/vllm) | 98.8k | The de-facto standard. PagedAttention, continuous batching, a huge model/backend matrix. Read it to learn how a production serving stack layers scheduler / KV cache / workers / API. Codebase is large — read with a question, not cover-to-cover. |
| [SGLang](https://github.com/sgl-project/sglang) | 39.8k | Frontend-compiler-runtime co-design; RadixAttention automatic prefix caching; strong structured-generation story. Read it to learn how a language frontend shapes engine internals. |
| [AX Engine SGLang](https://github.com/defai-digital/ax-engine-sglang) | 0 (2026-12-21) | Read the DFlash2 replay path to see how a hybrid model commits recurrent state for the accepted prefix after verification. Runs as a CUDA add-on to SGLang. |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | 15.3k | NVIDIA's official stack: in-flight batching, plugin/kernel layering, heavy quantization. Read it to learn vendor-grade kernel orchestration (and its complexity cost). |
| [LMDeploy](https://github.com/InternLM/lmdeploy) | 8.2k | TurboMind engine + compression + serving toolkit. Read it as a second opinion on serving-stack layering, at a more readable size than vLLM. |
| [DeepSpeed](https://github.com/deepspeedai/DeepSpeed) | 43.4k | Training-first, but its inference branch carries the lineage of early system-level offload research. Read selectively for historical context. |

### Local-first engines

| Engine | Stars | Why it exists / what it teaches |
|---|---|---|
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 139.0k | The full-stack local inference reference: ggml tensor library, GGUF format, multi-backend CPU/GPU dispatch, quantization zoo, OpenAI-compatible server. High information density, low signal-to-noise ratio — the living map of the whole territory. Use as a reference manual, not a novel. |
| [ollama](https://github.com/ollama/ollama) | 190.0k | Productized local inference on top of llama.cpp lineage: model management, CLI/serve UX, one-command everything. Read it to learn how an engine becomes a product (and where the engine/product boundary sits). |
| [MLX](https://github.com/ml-explore/mlx) + [mlx-lm](https://github.com/ml-explore/mlx-lm) | 29.5k / 7.9k | Apple's array framework with lazy evaluation and unified memory, plus the LLM layer on top. Read it to learn a clean single-vendor backend design where memory-model assumptions differ from discrete-GPU stacks. |
| [MNN](https://github.com/alibaba/MNN) | 16.8k | Industrial-grade mobile inference: full-spectrum operator coverage, converter toolchain, per-arch SIMD/NPU paths, and an MNN-LLM subsystem with DRAM-Flash hybrid storage. Lowest signal-to-noise of this list for core-design study — but see [comparative pairs](#how-to-read-this-space) for the one chapter worth targeting. |

### Offload & tiered storage (model > RAM + VRAM)

| Engine | Stars | Why it exists / what it teaches |
|---|---|---|
| [Strata](https://github.com/Niko1221/Strata) | 61.9k | "Big AI models on any consumer hardware": SSD→RAM→VRAM tiered expert cache for MoE, prefetch, hot-expert pinning, one-click packaging. The current specialist reference for tiered-storage scheduling. Young and iterating fast — read it with a specific question (e.g. "how is expert eviction implemented?"). |
| [KTransformers](https://github.com/kvcache-ai/ktransformers) | 19.8k | Flexible heterogeneous (CPU+GPU) LLM inference/fine-tuning framework; AMD/Intel CPU optimizations for MoE. The other major school for "amortized experts on CPU, attention on GPU". |
| [FlexLLMGen](https://github.com/FMInference/FlexLLMGen) | 9.3k | The classic high-throughput offload lineage (ICML'23 era). Largely superseded for deployment, still worth reading to understand the original policy-search formulation of offload decisions. |

### New-generation / research-grade engines

| Engine | Stars | Why it exists / what it teaches |
|---|---|---|
| [Shimmy](https://github.com/Michael-A-Kuykendall/shimmy) | 6.1k | Minimalist pure-Rust WebGPU engine, GGUF-native, OpenAI-API compatible. Deliberately narrow scope. The best first codebase to read in this space: you finish knowing what the *minimal necessary components* of an engine are, and what "knowing what you don't support" looks like in code. |
| [Magnitude](https://github.com/magnitude-local-llm/magnitude) | ~1 | Very early hardware-tuned local inference with sparse-MoE GPU plans and a runtime kernel-specialization layer (Seismic). Read it for the "runtime specialization vs static layering" design contrast — if it survives its youth. |
| [Basalt](https://github.com/jesdga95/basalt) | 6.5k | Strata-lineage fork optimized for NVIDIA Blackwell (NVFP4 / low-bit paths). Read it only for hardware-specialization lessons; for general design, read its upstream first — forks mix inherited and specialized logic, and the boundary is rarely labeled. |

## How to read this space

**Criterion.** For learning architecture, rank by `design-intent discernibility × code-size controllability` — not by maturity, stars, or throughput. A small codebase whose boundaries you can hold in your head teaches more per hour than a flagship that requires a week of navigation before the first insight.

**A defensible reading order** (learning value, not deployment value):

```
Shimmy → Magnitude → Strata → llama.cpp → MNN → Basalt
```

1. **Shimmy** builds the frame: what a minimal engine is.
2. **Magnitude** shows layering: engine logic vs numeric execution, and runtime kernel specialization.
3. **Strata** is the specialist seminar: MoE expert cache and tiered storage, read question-first.
4. **llama.cpp** is the living map: targeted consultation, not linear reading — MoE path, cache/state, backend dispatch, GGUF.
5. **MNN** and **Basalt** are on-demand: mobile-industrial practice, and Blackwell specialization, respectively.

**Comparative pairs beat solo reading.** The highest-density exercise is diffing two independent answers to the same question:

- **Strata vs MNN-LLM (DRAM-Flash)** — two implementations of tiered weight storage. Where they differ on eviction, prefetch triggers, and transfer pipelining is where each design intent shows.
- **llama.cpp vs Magnitude** — backend abstraction as static layering vs runtime specialization.
- **Strata vs KTransformers** — SSD-anchored expert streaming vs CPU-resident amortized experts: two schools for the same "doesn't fit" problem.

**Caveats.** Rankings of young projects expire: re-run `git log --oneline | wc -l` and a directory-linecount on anything before committing reading time. Forks dilute signal — prefer upstream for problem-domain lessons.

## Reading notes

Per-engine dossiers (layout, key files, gotchas) will live in [`notes/`](notes/) as they are written — modeled after a measured-registry format: one page per engine, claims tied to file paths and commit hashes.

## Contribute

- PRs welcome. An entry must have: **canonical repo link**, a one-line *why-read* annotation (design lesson, not features), and current star snapshot date.
- No vendor marketing, no benchmark claims without a linked methodology.
- Prefer verifiable statements (file paths, upstream docs) over adjectives.
- New categories need a paragraph justifying what design lesson the category groups together.

---

*Snapshot: 2026-12-13. Stars move; the reading order logic doesn't.*
