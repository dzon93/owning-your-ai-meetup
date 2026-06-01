# Why Owning Your AI Matters
### Running Open-Source LLMs Locally for Real-World Development

*AI Week by Startit - Go Meetup, May 28th*

---

## 1. Introduction

- Who am I and what do I work on
- What this talk is about: practical local AI tooling for backend developers
- What you will walk away with: a clear picture of how to run your own LLM stack from hardware to daily workflow

### Who am I?
- Senior Backend Engineer at Finbet - Go (90%) and Python (10%)
- Currently working on TRI - backend for a betting platform (Go)
- Previous experience: various backend services on products and internal tools, some machine learning experience from a computer vision project, some DevOps experience
- Not an ML researcher or data scientist - this talk is from the perspective of a software engineer who wants to use LLMs as tools in their workflow, not build or train them
- General tinkerer - I like to understand how things work under the hood and get my hands dirty with new tech, but I also care about practical applications and real-world constraints.
- "You're telling me you don't have a home server?"

### What this talk is about
- The rise of open-weight LLMs and local inference tools has made it possible for developers to run powerful language models on their own hardware
- This talk will cover the why and how of owning your AI tools, with a focus on coding assistants like Claude Code that can run with local models instead of cloud APIs
- We'll go through the basics of LLMs, how to orchestrate them with agents and harnesses, what hardware and models to choose, and how to set it all up for a real-world development workflow
- The goal is to give you a clear roadmap for how to get started with local AI tooling, and to demystify the process so you can make informed decisions about when and how to use local vs cloud AI in your projects.

### What you will walk away with
- A solid understanding of the benefits and trade-offs of running LLMs locally vs using cloud APIs
- A practical introduction to how LLMs work and what it takes to run them on
- Saved searches on kupujemprodajem.com for "RTX3090" and "Macbook Pro 64GB"

---

## 2. Owning Your Tools: Why Does It Matter?

- Your code is your intellectual property - every prompt you send to a cloud API is data leaving your machine
- Privacy, compliance, and confidentiality concerns in real projects (NDA code, unreleased features, customer data) - do we reeeeeeally trust them?
- Vendor lock-in, rate limits, pricing changes, and service outages
  - <img alt="alteringthedeal" height="400" src="assets/darth.jpg" title="alteringthedeal" width="600"/>
- The case for local-first AI: full control, offline capability, reproducibility
  - <img alt="sonnetremoval" height="280" src="assets/sonnet45.jpeg" title="sonnetremoval" width="400"/>
- "Local AI" is not a step backward - it is a deliberate engineering choice

---

## 3. LLMs in Short

*A pragmatic intro for software developers, not ML engineers.*

### What does an LLM actually do?

At its core, an LLM does one thing: **given everything that came before, predict the most likely next word.**

Do that millions of times in a row and you get a coherent response.

```
"The capital of France is ___"  →  "Paris"
"func main() { fmt.Print ___"  →  `ln("Hello, World!")`
```

### Training vs Inference

- **Training**: feed the model enormous amounts of text, adjust billions of internal weights until it gets good at predicting the next word. Takes months, costs millions, done by somebody else.
- **Inference**: given a prompt, run the trained weights forward to generate a response. This is all *you* need to care about.

You are not training anything, you are running a very large mathematical function.

### Key concepts

- **Parameters** - the weights learned during training. "7B model" = 7 billion numbers. More parameters ≈ more capable, but also heavier to run.
- **Context window** - how much text the model can "see" at once (prompt + response). Think of it as working memory. Bigger = better for large codebases, but costs more compute.
- **Quantisation** - compress the model's weights from 32-bit floats down to 4- or 8-bit integers. Lose a little quality, gain a lot of speed and cut memory usage dramatically. A quantised 14B model can fit where a full-precision 7B couldn't.

### Why this matters for you

- You don't need to understand backpropagation to use these models
- You do need to understand the constraints: VRAM, context size, and tokens/sec, as well as model configuration parameters
- A well-quantised smaller model often beats a larger one for focused coding tasks

---

## 4. Orchestrating LLMs: Agents and Harnesses

*This is the part that makes an LLM actually useful for software engineering.*

### The raw model is surprisingly limited

If you spin up a model through llama.cpp or Ollama and talk to it directly, all it sees is:

```
<system prompt>
<your message>
<optional chat history>
```

A raw model **cannot**:
- read files
- edit code
- run tests
- check git history
- execute commands
- remember what it did five minutes ago

It can only predict text. Everything else is added by the layer around it.

- <img alt="claude" height="983" src="assets/claudecode.png" title="claude" width="937"/>

---

### The harness: an AI operating system

Tools like Claude Code, Cursor, Aider, and OpenCode are mostly **orchestration layers** around a general-purpose model. They wrap the model in a loop:

```
1. User asks a task
2. Harness gathers relevant context from the project
3. Harness builds a large prompt (much larger than your message)
4. Model responds with text or a tool request
5. Harness executes the tool
6. Result is fed back to the model
7. Repeat until done
```

This is called an **agent loop** (or tool loop, or harness). It's not AI magic - it's a while loop with an LLM inside.

---

### Tool calling: how the model "acts"

Modern LLMs are trained to emit structured tool requests. When a model wants to read a file it outputs something like:

```json
{
  "tool": "read_file",
  "args": { "path": "auth/handler.go" }
}
```

The harness intercepts this, runs `cat auth/handler.go`, and feeds the result back:

```
TOOL RESULT:
package auth
...
```

The model now "knows" the file contents - but **the model didn't read anything**. The harness did, and stuffed the result into the next prompt.

Common tools a coding harness exposes: `read_file`, `write_file`, `grep`, `bash`, `git_diff`, `run_tests`.

---

### The hidden prompt: context engineering

Something most people don't realise: **your actual message is a tiny fraction of what the model receives.**

A real prompt sent to a model by Claude Code looks more like:

```
SYSTEM:
You are an expert software engineer.
Follow repo conventions. Prefer minimal diffs. Never break tests.
Use tools instead of guessing.

TOOLS AVAILABLE:
- read_file, write_file, grep, bash, git_diff ...

PROJECT INFO:
Repository structure: [tree of your project]
Important files: [CLAUDE.md, go.mod, ...]
Recent git commits: [last 5 commits]

USER:
Fix the login bug
```

Your three words arrive wrapped in 20,000-200,000 tokens of hidden context. **This is why the same model behaves completely differently** depending on whether you use the raw API, ChatGPT, Claude Code, or Cursor.

Context engineering - deciding *what* to include in the prompt - is arguably more important than which model you pick.

Claude Code system prompts [here](https://github.com/Piebald-AI/claude-code-system-prompts/tree/main/system-prompts).

---

### The agent loop in practice

A single task like "fix the failing test" might involve dozens of model calls:

```
Model  →  run_tests
Harness→  (executes go test ./...)
Result →  3 tests failed in auth_test.go

Model  →  read_file auth/handler.go
Harness→  (reads file)
Result →  [file contents]

Model  →  write_file auth/handler.go  ← applies a patch
Harness→  (writes the diff)

Model  →  run_tests
Harness→  (executes go test ./...)
Result →  all tests pass ✓
```

The model never "ran" anything. It issued instructions. The harness executed them and reported back. This loop is what makes it feel autonomous.

---

### Why local models feel worse without a harness

A raw local model may actually be smart enough for your task - but without orchestration it has no context, no tools, and no loop. Once you connect the same model to a proper harness (Claude Code, OpenCode, Aider), it suddenly feels dramatically better.

> A mediocre model with excellent tooling can outperform a great model with bad tooling on real engineering tasks.

---

### MCP: standardising the tool layer

Anthropic introduced **MCP (Model Context Protocol)** to standardise how models talk to tools. Instead of every harness hardcoding integrations, any MCP-compatible server can expose tools - filesystem, git, databases, Kubernetes, Jira, Slack.

The model says `call kubernetes.list_pods`, and whichever MCP server is connected handles it. This is how you end up with a local model that can query your database or open a PR - not because the model is smarter, but because the harness has the right plugins.

---

### The architecture in one picture

```
              You
               |
               v
   +-------------------------+                
   |                         |---> Git
   |  Claude Code / OpenCode |---> Terminal / bash    
   |  (the harness)          |---> Filesystem         
   |                         |---> Search / grep / LSP 
   +-------------------------+
               |
               v
          Base LLM
     (Claude / Qwen / GPT)
```

The coding assistant is mostly: **orchestration, retrieval, tool execution, and prompt engineering**.
The LLM is the reasoning engine underneath → and it can be a local one.

---

## 5. Hardware Choice: Realistic Expectations

### The one constraint that rules them all: VRAM

GPU memory is the bottleneck. The entire model must fit in VRAM during inference - if it doesn't fit, it spills to system RAM and becomes 10–20× slower. Everything else (CPU speed, disk speed, RAM) is secondary.

```
Required VRAM ≈ model file size + KV cache for your context length
```

The KV cache grows with context length. Longer conversations = more VRAM consumed at runtime.

---

### Platform trade-offs

| Platform | Pros | Cons |
|---|---|---|
| **NVIDIA GPU** | Best performance, wide tool support | Expensive, power hungry |
| **Apple Silicon (M-series)** | Unified memory = large effective VRAM, efficient | MPS backend, not all tools optimised |
| **AMD GPU** | Cheaper than NVIDIA | ROCm support is patchy, more setup pain |
| **CPU only** | Anything works | Slow - 5–10× slower than GPU, painful for interactive use |

---

### Rough tiers by hardware

| Hardware | VRAM | Realistic models | Tokens/sec (approx) |
|---|---|---|---|
| Laptop / iGPU | 0 GB (CPU) | 1–4B, Q4 | 3–8 t/s |
| RTX 3060 / 4060 | 12 GB | 9B Q4, 14B Q4 | 25–50 t/s |
| RTX 3080 / 4070 Ti | 16 GB | 14B Q4, 27B Q4 | 35–65 t/s |
| RTX 3090 / 4090 / A5000 | 24 GB | Qwen3.6-27B Q4 (~18 GB), 35B-A3B Q4 (~23 GB) | 50–90 t/s |
| M2/M3 Max (64 GB) | 64 GB unified | 70B Q4 | 30–50 t/s |

**For interactive use, you want at least ~20 tokens/sec.** Below that, coding assistants feel sluggish.

---

### What I actually run

- **RTX A5000 24 GB** → Qwen3.6 27B (Q4) day-to-day agent work
- **RTX 3060 12 GB** → Qwen3.5 9B (Q4) for smaller tasks

---

### What to buy today (if you're shopping)

- **Best value for coding assistant work**: RTX 3090 24GB (used, ~€500–600) - fits 32B models comfortably
- **Sweet spot new GPU**: RTX 4070 Super 12GB or RTX 4060 Ti 16GB
- **Apple Silicon**: M3 Max / M4 Max with 64GB unified memory - excellent for local LLMs, no separate VRAM limit, used M1 Max with 64GB can be found for good prices
- **Avoid**: anything below 8 GB VRAM if you want models good enough for real coding tasks

---

## 6. Software Choice

### LLM inference: llama.cpp, Ollama, vLLM

These are the servers that load a model file and expose it as an API your tools can talk to. Choosing one is mostly about how much control vs convenience you want.

---

#### llama.cpp

- <img alt="llamacpp" height="600" src="assets/llamacpp.png" title="llamacpp" width="900"/>

The foundational piece of the whole local LLM ecosystem. Written in C++, runs on CPU and GPU, and is the reason consumer hardware can run these models at all.

- Loads **GGUF** model files (the standard quantised format)
- Runs on NVIDIA (CUDA), AMD (ROCm), Apple Silicon (Metal), and CPU
- Exposes an **OpenAI-compatible HTTP API** - any tool that speaks OpenAI can point at it
- Most control: every inference parameter is configurable
- Actively developed, large community, broad model support

```bash
llama-server \
  --model ./Qwen3-27B-UD-Q4_K_XL.gguf \
  --ctx-size 131072 \
  --n-gpu-layers 99 \
  --port 8002
# → OpenAI-compatible API on localhost:8002
```

**Best for**: power users, multi-GPU setups, custom inference parameters, production-like local setups.

---

#### Ollama

A user-friendly wrapper around llama.cpp (and other backends). Handles model download, storage, and serving behind a simple CLI. Good for getting started quickly.

- One command to pull and run a model: `ollama run qwen2.5-coder:14b`
- Manages model files for you (~/.ollama/models)
- Also exposes an OpenAI-compatible API on port 11434
- Less control over inference parameters than raw llama.cpp
- Model library at ollama.com/library - curated, versioned models

```bash
ollama pull qwen2.5-coder:14b
ollama serve
# → API on localhost:11434
```

**Best for**: getting started, local experimentation, developers who don't want to manage GGUF files manually.

---

#### vLLM

Production-grade Python inference server. Uses **PagedAttention** for efficient KV cache management, enabling much better throughput under load - built for serving multiple concurrent users.

- Significantly higher throughput than llama.cpp for concurrent requests
- Requires more setup: Python environment, CUDA dependencies
- Does not use GGUF - loads HuggingFace format models (heavier)
- OpenAI-compatible API
- Overkill for a single-developer local setup, but the right choice if you're serving a team

**Best for**: team-shared inference server, CI pipelines, any scenario with concurrent users.

---

### Agent harnesses: Claude Code, OpenCode, Aider, Continue

These are the tools that wrap the model in an agent loop and make it actually useful for coding. They all support pointing at a local inference server.

---

#### Claude Code

Anthropic's official CLI coding agent. The one used in this demo. Terminal-first, deeply integrated with your shell and filesystem.

- Redirect to a local model with two env vars: `ANTHROPIC_BASE_URL` and `ANTHROPIC_API_KEY`
- Strong MCP support - extend it with custom tools (databases, APIs, Kubernetes...)
- Designed for Anthropic's Claude models, but works surprisingly well with capable local models
- Actively developed, frequently updated
- **Paid product** (Anthropic account required), but the local model routing is free - you only pay if it hits the Anthropic API

```bash
ANTHROPIC_BASE_URL=http://localhost:8002 \
ANTHROPIC_API_KEY=local \
claude
```

**Best for**: developers already using Claude Code who want to swap in a local model.

---

#### OpenCode

An open-source Claude Code alternative. Terminal UI, same agent loop concept, OpenAI-compatible by default.

- Fully open-source, no account required
- Targets OpenAI-compatible APIs natively - local llama.cpp / Ollama is a first-class citizen
- Actively developed (relatively new project, moving fast)
- Slightly less polished than Claude Code, but improving quickly

**Best for**: those who want a fully open stack with no proprietary components.

---

#### Aider

One of the oldest and most established local-first coding assistants. git-aware - it automatically commits changes as it works.

- Works well with a wide range of models, including weak ones
- Built-in git integration: every edit is a commit, easy to review and revert
- Supports multiple files, repository maps, and code search
- OpenAI-compatible API support
- More opinionated workflow than Claude Code

```bash
aider --model openai/qwen-local \
      --openai-api-base http://localhost:8002/v1 \
      --openai-api-key local
```

**Best for**: developers who want granular git-based review of every AI change.

---

#### Continue

A VS Code and JetBrains **IDE extension** rather than a terminal tool. Provides inline autocomplete, chat sidebar, and agent mode - all pointing at a local model.

- Runs inside your editor - no terminal context switching
- Supports multiple simultaneous model configs (e.g. fast local model for autocomplete, stronger model for chat)
- OpenAI-compatible, Ollama native support built in
- Good for teams: config can be shared via a `config.yaml` in the repo

**Best for**: developers who prefer to stay in the IDE and want local autocomplete alongside a local chat/agent.

---

## 7. Model Choice: What Are Your Options?

### Open-weight ≠ open-source

"Open-weight" means the weights are publicly available for download and local inference. The training data and full training code may not be published. Licences vary - always check before using in a commercial product.

---

### Models worth knowing for coding

| Model                     | Sizes | Strengths |
|---------------------------|---|---|
| **Qwen3.6** (Alibaba)     | 27B, 35B-A3B (MoE) | Multimodal, hybrid thinking, 256K context, top coding benchmarks. 27B fits on 24 GB GPU |
| **Qwen3.5** (Alibaba)     | 0.8B–397B | Hybrid thinking, 256K context — use for smaller GPU tiers (0.8B–9B) |
| **Qwen3 Coder** (Alibaba) | 1.5B–32B | Coding-specialised, FIM support, very competitive |
| **Gemma 4** (Google)      | 1B–27B | Good quality/size ratio, permissive licence |


---

### Dense vs MoE: two very different architectures

You'll see model names like `35B-A3B` or `236B-A22B` in the wild. The `A3B` / `A22B` suffix is the tell: this is a **Mixture of Experts** (MoE) model, and it behaves very differently from a standard dense model.

---

#### Dense models: all parameters, all the time

A standard ("dense") model like Qwen3.6-27B activates **all 27 billion parameters for every single token** it generates. Every layer, every weight — fully engaged, every step.

```
Input token
    │
    ▼
Layer 1  → all 27B params active
Layer 2  → all 27B params active
Layer 3  → all 27B params active
...
Layer N  → all 27B params active
    │
    ▼
Output token
```

This is predictable: the VRAM cost is fixed, and every parameter contributes to every prediction.

---

#### MoE models: many experts, few active

A Mixture of Experts model has a much larger total parameter count, but most of those parameters are **dormant for any given token**. The model is divided into many "expert" sub-networks. For each token, a small **router** decides which experts are relevant and activates only those.

```
Input token
    │
    ▼
Router: "this looks like code, route to experts 3, 7, and 12"
    │
    ├──▶ Expert 3  (active)
    ├──▶ Expert 7  (active)
    └──▶ Expert 12 (active)
         [Experts 1,2,4,5,6,8,9,10,11... dormant this token]
    │
    ▼
Output token
```

`Qwen3.6-35B-A3B` means: **35 billion total parameters**, but only **~3 billion active per token**. The other 32B are sitting in VRAM, doing nothing for that token.

---

#### What this means in practice

| | Dense 27B | MoE 35B-A3B |
|---|---|---|
| **Total parameters** | 27B | 35B |
| **Active per token** | 27B | ~3B |
| **VRAM needed** | ~18 GB (Q4) | ~19 GB (Q4) — full model must still fit |
| **Tokens/sec** | moderate | higher — less compute per token |
| **Quality** | good | often better than the dense equivalent |
| **Behaviour** | consistent | can be slightly less predictable across domains |

The **catch**: the entire model still has to fit in VRAM, even though most of it is dormant. You load 35B worth of weights, you just don't use all of them simultaneously. MoE models are heavier to store but cheaper to run — it's a storage vs. compute trade-off.

---

#### Why MoE models punch above their weight

Because experts can specialise. One cluster of experts might become very good at code; another at reasoning; another at language translation. The router learns to dispatch tokens to the right specialists. The 35B-A3B MoE model often outperforms the dense 27B on coding benchmarks despite using fewer active parameters per token — the specialisation matters.

---

#### What a model actually looks like on disk

A trained model is essentially a very large collection of numbers - the **weights** (parameters) learned during training. Every single one of those numbers describes some small piece of learned behaviour. A "9B" model has ~9 billion of them.

By default, each weight is stored as a **32-bit float (F32)** - 4 bytes per number. That's how they come out of training. A 9B model at full precision:

```
9,000,000,000 parameters × 4 bytes = ~36 GB
```

That doesn't fit in any consumer GPU. In practice, models are distributed in **F16** (16-bit, 2 bytes) as the baseline "full quality" release format:

```
9B × 2 bytes = ~18 GB  (still doesn't fit in most consumer GPUs)
```

---

#### What quantisation does

Quantisation maps those 16-bit floating point weights to a much smaller integer representation. Instead of storing `0.3741287...`, you store `6` - and keep a small scale factor per group to approximately recover the original value.

```
F16  →  full quality,     2 bytes/param  →  9B = ~18 GB
Q8   →  near lossless,    1 byte/param   →  9B = ~9.5 GB
Q4   →  ~1% degradation,  0.5 bytes/param→  9B = ~5.5 GB
Q2   →  noticeable loss,  0.25 bytes/param→ 9B = ~2.5 GB
```

The quality loss at Q4 is real but tiny - on coding benchmarks the difference between F16 and Q4 is typically under 1–2%. You're trading an almost imperceptible drop in quality for a 3–4× reduction in size. **Q4 is the sweet spot for almost every local use case.**

---

#### Dynamic quantisation: not all layers are equal

Standard ("static") quantisation applies the same bit-width uniformly to every layer in the network:

```
Standard Q4:  [Q4][Q4][Q4][Q4][Q4]...[Q4][Q4]
```

But some layers are much more sensitive to precision loss than others - particularly the attention layers near the input and output of the network. Quantising those aggressively hurts quality disproportionately.

**Dynamic quantisation** (Unsloth's UD format) identifies the most sensitive layers and keeps them at higher precision, while compressing the less critical ones more aggressively:

```
Unsloth UD-Q4:  [Q8][Q8][Q4][Q4]...[Q4][Q8][Q8]
                  ↑↑                        ↑↑
              critical layers stay at Q8
```

The result: `UD-Q4_K_XL` approaches Q8 quality but stays at Q4 size. On benchmarks, the gap between Unsloth UD-Q4 and Q8 is typically **<1%**. When you're picking a GGUF file from Hugging Face, prefer `UD-Q4_K_XL` or `UD-Q4_K_M` over plain `Q4_K_M` if available.

---

#### The other half: KV cache

The model weights are only part of the VRAM equation. During inference the model also needs to store the **KV cache** - the intermediate attention state for every token in your context window.

```
KV cache size ≈ context_length × num_layers × head_dim × 2 × bytes_per_element
```

This grows linearly with context length and can be substantial:

| Model | Quant | Model size | + 32K ctx KV | + 128K ctx KV |
|---|---|---|---|---|
| Qwen 9B | UD-Q4_K_XL | ~5.5 GB | ~0.7 GB | ~2.5 GB |
| Qwen3.6 27B | UD-Q4_K_XL | ~15 GB | ~3.0 GB | ~5.0 GB |
| Qwen 4B | UD-Q4_K_XL | ~2.5 GB | ~0.3 GB | ~1.2 GB |

The KV cache is also quantisable. llama.cpp supports `--cache-type-k q8_0` and `--cache-type-v q8_0` to quantise the cache itself, cutting its size roughly in half with minimal quality impact. Useful when you need a large context window but VRAM is tight.

---

#### Putting it together: concrete examples on real hardware

**RTX 3060 12 GB - what fits?**

```
Qwen 9B UD-Q4_K_XL:
  model    ~5.5 GB
  128K KV  ~2.5 GB
  total    ~8.0 GB  ✅ fits, 4 GB headroom

Qwen 9B Q8:
  model    ~9.5 GB
  128K KV  ~2.5 GB
  total    ~12 GB   ⚠️ barely fits, no headroom for long context

Qwen 27B Q4:
  model    ~15 GB
  total    >15 GB   ❌ doesn't fit
```

**RTX 3090 / A5000 24 GB - what fits?**

```
Qwen3.6 27B UD-Q4_K_XL:
  model    ~15 GB
  64K KV   ~3.0 GB
  total    ~18 GB   ✅ fits comfortably, 6 GB headroom

Qwen3.6 27B UD-Q4_K_XL with 128K context:
  model    ~15 GB
  128K KV  ~5.0 GB
  total    ~20 GB   ✅ fits

Qwen3.6 35B-A3B UD-Q4_K_XL (MoE):
  model    ~17 GB
  64K KV   ~2.0 GB  (MoE = fewer active layers per token = smaller KV)
  total    ~19 GB   ✅ fits — benchmarks above the dense 27B

Qwen3.6 27B Q8:
  model    ~30 GB
  total    >30 GB   ❌ doesn't fit
```

The practical takeaway: **Q4 quantisation is what makes 24 GB GPUs viable for 27–35B models**, which is the quality tier where local models become genuinely competitive with cloud APIs for coding tasks. Unsloth confirms Qwen3.6-27B UD-Q4_K_XL runs on 18 GB setups — a 24 GB card runs it with room to spare.

---

### How to pick a model

1. **VRAM first** - if it doesn't fit, nothing else matters
2. **Context window** - coding agents accumulate long conversations; 64K minimum, 128K preferred
3. **Thinking / reasoning mode** - models like Qwen3.5 and DeepSeek-R1 have an explicit reasoning mode for complex tasks
4. **Benchmark scores** - HumanEval, SWE-bench, and LiveCodeBench are the relevant ones for coding
5. **Licence** - check if commercial use is allowed

---

### Where to find models

- **Hugging Face** (huggingface.co) - the canonical source, filter by GGUF format
- **Ollama library** (ollama.com/library) - curated, one-command pull
- **Unsloth** - best dynamic quantisation GGUF files

---

## 7. Usage: Putting It All Together

### The stack

```
Claude Code CLI  (the harness)
        |
        v  OpenAI-compatible API
llama.cpp server  (inference)
        |
        v
Qwen3.5 9B GGUF  (the model, on your GPU)
```

The key insight: llama.cpp exposes an **OpenAI-compatible HTTP API**. Tools like Claude Code that can target a custom API endpoint will talk to it without any modification.

---

### Step 1: Download a model

```bash
hf download unsloth/Qwen3.6-27B-GGUF \
    --local-dir unsloth/Qwen3.6-27B-GGUF \
    --include "*mmproj-F16*" \
    --include "*UD-Q4_K_XL*" 
```

---

### Step 2: Run the inference server

```bash
llama-server \
  --model ./Qwen3.6-27B-UD-Q4_K_XL.gguf \
  --ctx-size 131072 \
  --n-gpu-layers 999 \          # offload all layers to GPU
  --port 8002 \
  --chat-template-kwargs '{"enable_thinking":true}'
```

Or with Docker:
```yaml
services:
  llama-cpp:
    image: ghcr.io/ggml-org/llama.cpp:server-cuda
    container_name: llama-qwen36-27b
    restart: unless-stopped

    runtime: nvidia

    ports:
      - 8005:8080

    volumes:
      - /crucial:/models:ro

    environment:
      NVIDIA_VISIBLE_DEVICES: "1"  # RTX A5000 24GB
      NVIDIA_DRIVER_CAPABILITIES: compute,utility

    command: >
      -m /models/unsloth/Qwen3.6-27B-GGUF/Qwen3.6-27B-UD-Q4_K_XL.gguf
      --alias "unsloth/Qwen3.6-27B"
      --host 0.0.0.0
      --port 8080
      --n-gpu-layers 999
      --ctx-size 180224
      --seed 3407
      --temp 0.7
      --flash-attn on
      --cache-type-k q8_0
      --cache-type-v q8_0
      --top-p 0.8
      --top-k 20
      --min-p 0.0
      --presence-penalty 1.5
      --repeat-penalty 1.0
      --parallel 1
      --batch-size 2048
      --ubatch-size 512
      --chat-template-kwargs '{"enable_thinking":true}'

    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 120s
```

The server is now listening on `localhost:8002` with an OpenAI-compatible API.

---

### Understanding the parameters

The docker-compose above has a lot of flags. Here's what each one does and why it matters.

---

#### Hardware / server parameters

These control how the model is loaded and how the server behaves. Get these wrong and the model either doesn't fit or runs at a fraction of its potential speed.

**`--n-gpu-layers 999`**
How many transformer layers to offload to the GPU. `999` means "all of them" — effectively "use GPU for everything". Set to `0` for CPU-only inference (much slower). Set to a lower number (e.g. `20`) to partially offload when the model doesn't fully fit in VRAM — the rest runs on CPU. All layers on GPU = maximum speed.

**`--ctx-size 180224`**
The maximum context window: how many tokens the model can hold in memory at once (your prompt + all conversation history + the response). Larger = more conversation fits, but also more VRAM used for the KV cache. This is the single most impactful parameter on VRAM after the model size itself. Start smaller if you're running tight:
```
64K  context → reasonable for most coding sessions
128K context → comfortable for long agent sessions
180K context → maximum for Qwen3.6-27B on 24 GB (with Q8 KV cache)
```

**`--flash-attn on`**
Enables Flash Attention — a more memory-efficient algorithm for the attention computation. Uses significantly less VRAM, especially at long context lengths, with no quality change. Always turn this on if your build supports it.

**`--cache-type-k q8_0` / `--cache-type-v q8_0`**
Quantises the KV cache itself to 8-bit. The KV cache stores intermediate attention states — at long contexts it can consume several GB. Quantising it roughly halves that cost with minimal quality impact. Directly enables larger context on tight VRAM budgets.

**`--batch-size 2048` / `--ubatch-size 512`**
How many tokens are processed together in a single GPU pass. Larger batches = higher GPU utilisation = faster prompt processing (prefill). For an interactive single-user setup these defaults are fine; only tune these if you're serving multiple concurrent users.

**`--parallel 1`**
Number of concurrent request slots. `1` = one conversation at a time, all VRAM dedicated to it. Increase if you're serving multiple users, but each slot requires its own KV cache allocation.

**`--seed 3407`**
Fixed random seed — makes outputs reproducible for the same input. Useful for debugging. Remove it (or set to `-1`) for non-deterministic production use.

---

#### Sampling parameters

These control how the model picks the next token. After the model computes a probability distribution over its entire vocabulary (~32K+ tokens), these parameters decide which token actually gets chosen.

The model starts with something like this for every token it generates:

```
Token     Raw probability
──────────────────────────
return    35%
result    20%
temp      12%
a          8%
b          7%
fib        5%
memo       4%
...30K+   <9% (noise)
```

Without any sampling parameters, the model always picks the top token (greedy). Sampling parameters shape this distribution before the final pick.

---

**`--top-k 20`**
Immediately discards every token except the top-k most probable. This eliminates noise from the long tail of unlikely tokens before anything else runs.

```
top-k = 5:  only {return, result, temp, a, b} survive
            everything else → probability 0
```

Lower top-k = more focused, less surprising. For coding: `top-k 10–20`. For creative writing: `top-k 40–50`.

---

**`--top-p 0.8`**
Nucleus sampling. Add up tokens from highest to lowest probability until the cumulative sum reaches p. Adaptively keeps a smaller pool when one token dominates, a larger pool when probabilities are spread out.

```
top-p = 0.8:
  return (35%) → sum = 35% ✅
  result (20%) → sum = 55% ✅
  temp   (12%) → sum = 67% ✅
  a       (8%) → sum = 75% ✅
  b       (7%) → sum = 82% ❌ exceeds 0.8, cut here
```

Top-k and top-p are usually applied together. Top-k first eliminates the noise tail; top-p then adaptively limits the final pool.

---

**`--temp 0.7`**
Temperature re-scales the probabilities before the final pick. Intuitively:

```
temp < 1.0  →  amplifies differences  →  the likely stays likely, unlikely gets squashed
             →  more deterministic, focused
temp = 1.0  →  no change (baseline)
temp > 1.0  →  compresses differences  →  unlikely tokens get more chances
             →  more random, creative
```

```
temp = 0.3, top token had 35% → now has ~85%  (nearly deterministic)
temp = 0.7, top token had 35% → now has ~50%  (balanced)
temp = 1.5, top token had 35% → now has ~46%  (quite random)
```

For coding tasks: `0.6–0.7`. For creative tasks: `1.0–1.5`. For precise math/code generation: `0.1–0.3`.

---

**`--min-p 0.0`**
A floor threshold: discard any token whose probability is below `min_p × (probability of the top token)`. An alternative to top-p that scales relative to the current best token. At `0.0` it's off. Most setups use either top-p or min-p, not both.

---

**`--presence-penalty 1.5`**
Applies a flat penalty to every token that has already appeared anywhere in the conversation. Discourages the model from re-introducing the same topics or words. Useful to fight repetition in long agentic sessions. For thinking mode, keep this at `0.0`–`1.5` — too high and it disrupts the reasoning chain.

**`--repeat-penalty 1.0`**
Penalises tokens based on how recently they appeared. `1.0` = disabled. Values above `1.0` reduce local repetition (same phrase in consecutive sentences). Less blunt than presence-penalty; usually safe to leave at `1.0` and use presence-penalty instead.

---

#### Presets by use case

| | Agent / thinking | Autocomplete | Code generation | Creative |
|---|---|---|---|---|
| `temperature` | 0.7 | 0.6 | 0.3 | 1.2 |
| `top-p` | 0.8 | 0.95 | 0.7 | 0.95 |
| `top-k` | 20 | 20 | 10 | 40 |
| `presence-penalty` | 1.5 | 0.0 | 0.0 | 0.5 |

---

#### Quick troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Output loops / repeats | Temperature too low, no presence penalty | Raise temp to `0.7+`, add `presence-penalty 1.0` |
| Output is incoherent / random | Temperature too high | Lower temp to `0.5–0.6` |
| Model ignores earlier context | Temperature too high | Lower temp to `0.4–0.5` |
| OOM / crashes on long sessions | ctx-size too large for VRAM | Reduce `--ctx-size`, or enable `--cache-type-k q8_0` |
| Slow to start generating (high TTFT) | ctx-size too large for short tasks | Use a smaller ctx-size for autocomplete (2K–8K) |

---

### Connecting the agent

```bash
ANTHROPIC_BASE_URL=http://localhost:8002 \
ANTHROPIC_API_KEY=local \
claude
```

Claude Code now sends all requests to your local model. No data leaves your machine.

---

### Things to be aware of

- **Thinking mode takes tokens** - a 9B model in thinking mode generates an internal scratchpad before answering. It's slower but noticeably better on complex multi-step tasks. Budget for it.
- **Context fills up fast** - agents are chatty. With a 128K context window, a long coding session can get expensive. Some harnesses automatically summarise history; others don't.
- **Smaller models struggle with long dependency chains** - a 9B model can lose the thread on tasks with many interdependent steps. Break complex tasks into smaller ones.
- **Autocomplete needs a separate, faster model** - don't use your agent model for inline completions. Run a smaller, lower-latency model (4B, no thinking) on a separate port.

---

### When local vs when cloud

| Use local when... | Use cloud when... |
|---|---|
| Working with proprietary / NDA code | You need the absolute best quality |
| High-volume repetitive tasks | Task requires very long context (>200K) |
| Offline / restricted network | You need multimodal (images, PDFs) |
| You want full reproducibility | Deadline pressure, no time to debug setup |
| Learning / experimenting | One-off complex reasoning task |

Local and cloud aren't mutually exclusive. Many developers run local for day-to-day work and reach for a cloud model for the hardest problems.

<img alt="local" height="400" src="assets/localllm.png" title="local" width="600"/>

---

## 8. A Real-World Example: Documenting 500 Undocumented Endpoints

*A story about using a local LLM on proprietary code.*

### The problem

We have a large internal Go service — the backend for a betting platform UI. It has grown organically over several years and accumulated roughly **500 HTTP endpoints** across dozens of handler files and tens of thousands of lines of code, 10% of them had API documentation.

We have an internal tool called `swaggergen` that generates an OpenAPI 3.0 JSON file from Go code. It works by parsing imported Go packages via AST (Abstract Syntax Tree) resolution. But to use it, you need to write a Go descriptor file `web_backend.go` that maps every route to its request/response types using a custom descriptor format built on top of Go structs.

Writing that file by hand for 500 endpoints would take days and most of my leftover sanity. And because there is a LOT of it, I would have burned through my Copilto credits in a heartbeat.

**This is exactly the use case local LLMs are built for.**

---

### The approach: batching and context management

Reading all 500 handlers into one prompt was never an option, a 128K context window would overflow, and the model would lose coherence, so the solution was to break the problem into **22 batches of ~20 routes each**.

Each batch was a self-contained prompt containing:
1. The list of routes in the batch and their handler function names
2. The actual Go handler source code (functions only, no package internals)
3. Detailed instructions about the exact output format expected

Each batch was processed in a **completely fresh model context**, no carryover between batches which prevented context poisoning and kept each invocation focused on exactly what it needed to do.

---

### The instructions: telling the model what to do

The hardest part wasn't writing the script, it was writing the instructions.

The model needed to understand:
- The exact Go struct types it could use for request/response (`sw.PathDescriptor`, `sw.RRDescriptor`, etc.)
- The rules for inferring endpoints from handler code (path params, query params, request body decoding, response marshalling)
- The exact output format, no prose, imports, package declaration, just map literal entries that can be pasted directly into the final file
- Which variables were already in scope and should not be re-declared
- How the internal AST resolver works, so it wouldn't use `map[string]interface{}{}` as a `Ref` value (the AST can't follow a map type)

This is a case where **the prompt is the product**, the model quality matters less than giving it a precise, unambiguous specification.

---

### The automation: three files

```
CLAUDE.md        ← system instructions injected automatically by the harness
run_batches.sh   ← loops over batch files, runs each as a fresh claude --print session
assemble.py      ← merges all 22 outputs into a single compilable uibackend.go
```

```bash
# run_batches.sh — key excerpt
export ANTHROPIC_BASE_URL="http://localhost:8002"  # local model
export ANTHROPIC_API_KEY='sk-no-key-required'

for batch_file in batches/batch_*.txt; do
    out="output/batch_$(printf '%03d' $n).go.txt"
    # Each invocation is a completely fresh context window
    claude --print "$(cat $batch_file)" > "$out"
    sleep 2
done
```

The `--print` flag runs Claude Code non-interactively: it takes the prompt, runs the agent loop once, prints the output, and exits. No interactive session or state carried over, each batch gets a blank slate.

The Python assembly script then strips any stray markdown fences the model might have added, aligns the outputs, and writes the final Go file, ready to `go build` and run through `swaggergen`.

---

### Phase 2: fixing compilation errors

The first pass generated all 22 batches. When assembled and compiled, the output had a predictable set of errors, primarily type resolution failures where the model had used `map[string]interface{}{}` as a `Ref` value in cases where it couldn't identify the correct named type.

A second set of model instructions described the error class, the fix procedure for each case (named type, anonymous struct, opaque response), and how to locate the relevant handler source to determine the right type. The model worked through the errors systematically, reading handler code and replacing broken refs with the correct typed variables.

This two-phase approach, **generate first, fix second** is a pattern that works well with local models, don't try to do everything in one perfect pass.

Not gonna' lie, it took me a good two days of prompt tuning and iteration to get the instructions right enough that the model could fix its own mistakes reliably. But once it did, the final swagger file was clean, well-typed, and compilable. Some manual review and a few edge-case fixes were needed, but the bulk of the work was done by the model.

---

### What made it work

- **Local model = no data boundary concerns.** All proprietary handler code stayed on the machine.
- **Batching solved the context problem.** 22 × 20 routes is trivially manageable; 500 routes in one shot is not.
- **The instructions were the hard part.** A well-specified prompt with concrete examples, exact output format requirements, and explicit rules about what not to do dramatically reduced the error rate.
- **Fresh context per batch.** No accumulated confusion, no hallucinations from earlier batches bleeding into later ones.
- **Automation around the model.** The shell script and assembly script did the boring parts — iterating, file management, format normalisation. The model only had to think.

---

### The takeaway

A task like this, mechanically but intelligently transforming several thousand lines of undocumented handler code into a typed descriptor file is exactly where local LLMs shine:

- The task is well-defined and repetitive
- The code is proprietary
- The quality bar is "compilable and mostly correct, fixable in a second pass"
- The throughput requirement is modest (a few tokens/sec is fine for a batch job)

A 27B local model on a 24 GB GPU ran all 22 batches unattended overnight. The result needed some targeted fixes and a lot of swearing, and the swagger file was done.

---

*Thank you - questions welcome*
