---
tags: [llama-cpp, llm, litellm, open-webui, vscode, talos, kubernetes, flux, lan, node-three, deployment, embedding, bge-m3, decision-model, systemone]
date: 2026-12-26
source_count: 0
---

# llama.cpp router on Talos (LAN-only, node-three)

**Status: live and verified 2026-11-03; `gemma3-4b-cpp` added 2026-11-18;
`qwen2.5-7b-cpp` added 2026-12-26. The
2026-11-21 `gemma4-12b-cpp` experiment was dropped: ~1–2 tok/s on CPU.
Ollama was removed on 2026-11-03, so llama.cpp is now the only CPU inference
runtime.** It uses llama.cpp's native
**router mode** so one Deployment serves all six models through LiteLLM.
Open WebUI and a VS Code OpenAI-compatible add-in talk to it through
`llm.lan.otakeessen.com/v1`. In a local A/B test it was about 10% faster than
the Ollama setup it replaced; there is no benchmark automation.

The router loads one model at a time (`--models-max 1`) and unloads the previous
one when a different model is requested. The llama.cpp preset pins an
8192-token context.

**Two additional llama.cpp servers run alongside the router (added 2026-12-08):**

- **`llamacpp-embed`** on **node-three** — a dedicated single-model server for
  **bge-m3** (GGUF Q8_0, 1024-dim, CLS pooling), exposed through LiteLLM as
  `embedding-default`. Brass's hybrid router is its only client. It must be
  separate from the chat router because the router is `--models-max 1` (an
  embedding preset would evict the chat model) and `--pooling` is a per-process
  flag (Brass D-17).
- **`llamacpp-laya`** (421M, `modern-bert`) and **`llamacpp-kev`** (4B,
  `qwen35`) on **node-three** — "decision models" served via llama.cpp's
  TypeSafe-compatible `POST /v1/systemone` API (llama.cpp PR #29818). They are
  experiments; none of the chat tooling consumes them, and they run in parallel
  with the router.

All three reuse the **same pinned llama.cpp image** already used by the router
(`ghcr.io/ggml-org/llama.cpp:server@sha256:10a38e6c…`, build `b12063`, which
predates nothing — `b12063 > b11429`, the first build with `/v1/systemone`).

## Working setup

| Piece | Value |
|-------|-------|
| llama.cpp API (in cluster) | `http://llamacpp.llamacpp.svc.cluster.local:8080/v1` (OpenAI-compatible) |
| llama.cpp LAN entry | through LiteLLM only: `https://llm.lan.otakeessen.com/v1` |
| LiteLLM key | `sk-litellm` (LAN-only dummy, not a security boundary) |
| Model IDs | `llama3.2-3b-cpp`, `qwen2.5-coder-3b-cpp`, `gemma3-1b-cpp`, `gemma3-4b-cpp`, `qwen3.5-4b-cpp`, `qwen2.5-7b-cpp` |
| Node | `node-three` (`192.168.2.235`), i5-9500 (6 cores / 6 threads), ~32 GB RAM, no GPU |
| Image | `ghcr.io/ggml-org/llama.cpp:server@sha256:10a38e6c…` (build `b12063`) |
| Models | six Q4_K_M GGUFs, ~14.8 GB total, on a 20Gi `local-path` PVC |
| Resources | requests `1 CPU / 4Gi`; limits `4800m` / `9Gi` |
| Runtime flags | `c = 8192`, `t = 6`, `np = 1`, `flash-attn = auto`, `jinja = true` (Gemma 3: `false`) |
| Residency | `--models-max 1`: one llama.cpp model loaded at a time |
| Auth | none on llama.cpp; keep the Service ClusterIP-only |

The llama.cpp preset pins `c = 8192`. Everything stays LAN-only: the Cloudflare
tunnel 404s the whole `lan` sub-zone.

## Architecture

```mermaid
flowchart LR
  web["Open WebUI<br/>chat.lan.otakeessen.com"] -->|"LiteLLM Service"| llm["LiteLLM :4000"]
  vsc["VS Code add-in<br/>llm.lan.otakeessen.com/v1"] -->|"HTTPS /v1"| traefik["Traefik<br/>192.168.2.240:443"]
  traefik --> llm
  llm -->|"openai/<model>-cpp"| router["llama.cpp router :8080<br/>(node-three)"]
  router --> child["one child llama-server<br/>loaded on demand"]
  child --> models[("PVC llamacpp-models<br/>/models/*.gguf")]
  llm -->|"embedding-default"| embed["llamacpp-embed :8080<br/>bge-m3 (node-three)"]
  exp["Brass router / experiments<br/>(in-cluster)"] -->|"/v1/systemone"| laya["llamacpp-laya :8080<br/>421M (node-three)"]
  exp -->|"/v1/systemone"| kev["llamacpp-kev :8080<br/>4B (node-three)"]
  llm -->|"traces"| lf["Langfuse"]
```

The router process itself is small. It forwards each OpenAI request to a child
`llama-server` for the requested preset, loading it if needed. The child is
stopped when another model is requested. LiteLLM is the only LAN entry point,
so every call is also traced in Langfuse.

## Models and pinned sources

The initContainer downloads these exact files into `/models`; the preset file
references the same names. The IDs use hyphens rather than a colon because
llama.cpp canonicalizes the tag after the last `:` in a preset name (`3b-cpp`
would become `3b-CPP`), which would break the LiteLLM mapping.

| Model ID | Hugging Face repo / commit | File | Size |
|---|---|---|---|
| `llama3.2-3b-cpp` | `bartowski/Llama-3.2-3B-Instruct-GGUF` @ `5ab33fa…` | `Llama-3.2-3B-Instruct-Q4_K_M.gguf` | 2.02 GB |
| `qwen2.5-coder-3b-cpp` | `Qwen/Qwen2.5-Coder-3B-Instruct-GGUF` @ `f74adce…` | `qwen2.5-coder-3b-instruct-q4_k_m.gguf` | 2.10 GB |
| `gemma3-1b-cpp` | `unsloth/gemma-3-1b-it-GGUF` @ `f0b45be…` | `gemma-3-1b-it-Q4_K_M.gguf` | 0.81 GB |
| `gemma3-4b-cpp` | `unsloth/gemma-3-4b-it-GGUF` @ `5a3566e…` | `gemma-3-4b-it-Q4_K_M.gguf` | 2.49 GB |
| `qwen3.5-4b-cpp` | `unsloth/Qwen3.5-4B-GGUF` @ `e87f176…` | `Qwen3.5-4B-Q4_K_M.gguf` | 2.74 GB |
| `qwen2.5-7b-cpp` | `bartowski/Qwen2.5-7B-Instruct-GGUF` @ `8911e8a…` | `Qwen2.5-7B-Instruct-Q4_K_M.gguf` | 4.68 GB |

Full pinned URLs are in `llamacpp/deployment.yaml`. All six are Q4_K_M GGUF
builds; the exact quant and file are pinned per model.

### Auxiliary servers (embedding + decision experiments)

These run as their own single-model Deployments, not as router presets. Each
initContainer downloads its one GGUF into its own PVC; the full pinned URLs are
in the matching `*-deployment.yaml`.

| Server | Node | Model | HF repo / commit | File | Size |
|---|---|---|---|---|---|
| `llamacpp-embed` | node-three | bge-m3 (Q8_0, 1024-dim, CLS) | `ggml-org/bge-m3-Q8_0-GGUF` @ `9eba04c…` | `bge-m3-q8_0.gguf` | 634 MB |
| `llamacpp-laya` | node-three | Laya 421M (`modern-bert`, decisions) | `ggml-org/Laya-GGUF` @ `83d83a1…` | `Laya-Q8_0.gguf` | 449 MB |
| `llamacpp-kev` | node-three | Kev-4B (`qwen35`, decisions) | `ggml-org/Kev-4B-GGUF` @ `f4624b6…` | `Kev-4B-Q4_K_M.gguf` | 3.03 GB |

`qwen3.5` and `gemma3` can take images, but vision needs an `mmproj` file in a
per-model subdirectory. The initial setup is text-only; the text weights and
chat templates are unaffected.

`gemma4-12b-cpp` was evaluated on 2026-11-21 and removed the same day: a 12B Q4
model on the 6-core i5 managed ~1.8 tok/s generation, too slow for chat. The
preset, downloader and LiteLLM alias were dropped, and the llama-server limits
went back to `4Gi` / `9Gi`.

Both Gemma 3 presets set `jinja = false`, so llama.cpp uses its built-in Gemma
template instead of the model's Jinja template. Gemma 3's template hard-fails on
two consecutive `user` turns, and Open WebUI produces that payload when a retry
follows a failed answer (it drops the empty/errored assistant turn). The
built-in template accepts consecutive user turns. Gemma 3 does not support tool
calling, so disabling Jinja loses nothing.

## Manifest map

All paths are under `infra/clusters/talos/apps/llamacpp/`:

| File | Role |
|------|------|
| `namespace.yaml` | namespace `llamacpp` |
| `pvc.yaml` | 20Gi `local-path` GGUF store |
| `configmap.yaml` | `models.ini` router presets (IDs, paths, runtime flags) |
| `deployment.yaml` | pinned Hugging Face downloader + router-mode `llama-server` |
| `service.yaml` | ClusterIP `llamacpp:8080` |
| `embed-pvc.yaml` / `embed-deployment.yaml` / `embed-service.yaml` | bge-m3 embedding server on node-three; Service `llamacpp-embed:8080` |
| `laya-pvc.yaml` / `laya-deployment.yaml` / `laya-service.yaml` | Laya 421M decision server on node-three; Service `llamacpp-laya:8080` |
| `kev-pvc.yaml` / `kev-deployment.yaml` / `kev-service.yaml` | Kev-4B decision server on node-three; Service `llamacpp-kev:8080` |
| `kustomization.yaml` | resources |

`apps/kustomization.yaml` lists `llamacpp` so Flux reconciles it after
`infrastructure`. LiteLLM gets six `-cpp` aliases **plus `embedding-default`**
from `litellm/configmap.yaml`; bump `homelab/litellm-config-version` on the
LiteLLM Deployment when that ConfigMap changes (currently `"10"`). Likewise, bump
`homelab/llamacpp-preset-version` when `models.ini` changes: the router reads
the file at start and does not watch the mounted ConfigMap. `POST
/models/reload` on the router also re-reads it. The three auxiliary Deployments
need no version annotation — each model URL lives in its own pod template, so a
change rolls the pod on its own.

## Use it

### Open WebUI

Start a **new chat** and pick `llama3.2-3b-cpp` (or another `-cpp` model). The
first request to a cold model loads it, so it takes longer than the next one.

### VS Code add-in

Any extension that speaks the OpenAI API (Continue, Cline, Roo Code, …):

```text
Base URL: https://llm.lan.otakeessen.com/v1
API key:  sk-litellm
Model:    llama3.2-3b-cpp   (or qwen2.5-coder-3b-cpp / gemma3-1b-cpp / gemma3-4b-cpp / qwen3.5-4b-cpp / qwen2.5-7b-cpp)
```

The machine must resolve
`llm.lan.otakeessen.com` to `192.168.2.240` (Pi-hole) and trust the Let's
Encrypt wildcard; use the VPN if you are off-LAN. Set a generous request
timeout for the first cold start.

Notes for coding add-ins:

- `qwen2.5-coder-3b-cpp` and `llama3.2-3b-cpp` support tool calling through
  llama.cpp's Jinja template; `gemma3-1b-cpp` and `gemma3-4b-cpp` do not.
- The llama.cpp context is 8192. Large editor context can still be truncated;
  keep the add-in's context small on CPU.
- `qwen3.5-4b-cpp` and `qwen2.5-7b-cpp` are the strongest of the local models;
  the 7B is slower on the 6-core CPU but usually more capable.

### OpenAI-compatible API

```bash
kubectl -n llamacpp run --rm curl -- -s \
  http://llamacpp:8080/v1/models

kubectl -n litellm run --rm curl -- -s \
  http://litellm:4000/v1/chat/completions \
  -H 'Authorization: Bearer sk-litellm' \
  -H 'Content-Type: application/json' \
  -d '{"model":"llama3.2-3b-cpp","messages":[{"role":"user","content":"hi"}],"max_tokens":64}'
```

### Embeddings (`embedding-default`)

Brass (and anything else that needs vectors) calls the OpenAI-compatible
embeddings endpoint through LiteLLM. Direct server:

```bash
kubectl -n llamacpp run --rm curl -- -s \
  http://llamacpp-embed:8080/v1/embeddings \
  -H 'Content-Type: application/json' \
  -d '{"model":"bge-m3","input":["kubernetes cluster troubleshooting"]}' \
  | jq '.data[0].embedding | length'      # expect 1024
```

Through LiteLLM (the alias Brass is configured with):

```bash
kubectl -n litellm run --rm curl -- -s \
  http://litellm:4000/v1/embeddings \
  -H 'Authorization: Bearer sk-litellm' \
  -H 'Content-Type: application/json' \
  -d '{"model":"embedding-default","input":["kubernetes cluster troubleshooting"]}' \
  | jq '.data[0].embedding | length'      # expect 1024
```

bge-m3 uses CLS pooling and needs no query/document prefixes. If quality looks
degenerate (all similarities near 1), try `--pooling mean` and compare on known
pairs before keeping it.

### Decision models (`/v1/systemone`)

Laya and Kev answer **typed questions** about a `state` in a single pass and
return calibrated probabilities — they do **not** generate text and are not
reachable through LiteLLM (it only proxies OpenAI-style paths). Call them
directly on their Services:

```bash
kubectl -n llamacpp run --rm curl -- -s \
  http://llamacpp-laya:8080/v1/systemone \
  -H 'Content-Type: application/json' \
  -d '{
    "state": "I was charged twice for order #4471 and want a refund.",
    "questions": {
      "intent": {"type": "choice", "instructions": "What does the customer want?",
                 "criteria": {"refund": "wants money back", "track": "wants order status", "other": null}},
      "urgent": {"type": "noul", "instructions": "Does this need a human within the hour?"}
    }
  }' | jq .answers
```

Swap `llamacpp-laya` for `llamacpp-kev` to compare the 421M encoder with the 4B
model on the same request. Question types are `choice` (object of options),
`score` (array of 2–10 levels) and `noul` (yes/no). Response shape:
`answers.<id>.{choice|noul|score, probabilities, confidence}` and a `usage`
block. A non-decision model returns `501`; a malformed request returns `400`.

For ad-hoc use from a laptop, port-forward instead of running a pod:

```bash
kubectl -n llamacpp port-forward svc/llamacpp-laya 8080:8080
# then curl http://localhost:8080/v1/systemone ...
```

## Verify

```bash
kubectl -n llamacpp get pod -o wide
kubectl -n llamacpp logs deploy/llamacpp -c download-models
kubectl -n llamacpp logs deploy/llamacpp -c llama-server

# The router lists all six preset IDs.
kubectl -n llamacpp run --rm curl -- -s http://llamacpp:8080/v1/models

# LiteLLM lists the six -cpp models plus embedding-default.
kubectl -n litellm run --rm curl -- -s \
  http://litellm:4000/v1/models -H 'Authorization: Bearer sk-litellm'

# Auxiliary servers: pods Ready, and the decision models advertise
# output_modalities ["decisions"] on /v1/models even before first load.
kubectl -n llamacpp get pods -l app=llamacpp-embed -o wide
kubectl -n llamacpp get pods -l app=llamacpp-laya -o wide
kubectl -n llamacpp get pods -l app=llamacpp-kev -o wide
kubectl -n llamacpp run --rm curl -- -s http://llamacpp-laya:8080/v1/models | jq
```

Then send one request per model. The first request for a model should show the
router loading a child instance; the next request to that model is fast. Request
a different model and check that the previous child is stopped. Ask each
decision server one `/v1/systemone` question (above) and confirm it returns
`answers` rather than `501`.

## Caveats

- Everything shares `node-three` (32 GiB RAM / 6 vCPU): the Omarchy VM, the chat
  router, and the three auxiliary servers. Memory **limits** sum to roughly
  27 GiB (router 9 + VM 6 + Kev 8 + Laya 2 + embed 2) against ~30.6 GiB
  allocatable, and **requests** to roughly 16 GiB, so it fits — but CPU is the
  real bottleneck: the VM, router and Kev (4-CPU limits each) all compete for 6
  cores when busy. They are rarely all busy at once, and the embedder is a short
  query per Brass turn. If experiments start contending badly, drop Kev to
  `-t 2` / trim its limits. **Do not move these to `node-one`**: it is the
  weakest node (4 cores / ~15.5 GiB) and already near its CPU-request ceiling
  (~97%).
- `node-two` (6 cores / ~23 GiB, ~40% CPU requests) is the spare capacity if
  node-three ever gets tight — move a server there by changing its
  `nodeSelector`.
- Decision models (`/v1/systemone`) do not generate text; the chat models and
  Open WebUI cannot use them. LiteLLM does not proxy that path — call the
  Services directly. Laya evaluates the whole prompt in one `--ubatch-size`
  batch (2048 here), so very long `state` payloads are truncated; Kev is causal
  and pays per-token prefill like the chat models.
- One llama.cpp model is resident at a time. Switching models pays a cold-start
  load; Open WebUI and LiteLLM are unaffected.
- Retrying a failed answer in the **same** Open WebUI chat used to return
  `400 ... Conversation roles must alternate user/assistant/...` for
  `gemma3-1b-cpp` and `gemma3-4b-cpp` only. Open WebUI drops the empty/errored
  assistant turn when rebuilding the payload, so the retry is `[user, user]`,
  which the Gemma 3 Jinja template rejects. The preset now disables Jinja for
  those two models; llama.cpp's built-in Gemma template tolerates it. Starting a
  new chat also works, but the fix lets the poisoned chat recover.
- A heavy generation saturates the 6-core node; concurrent generations share
  the CPU limit and both slow down.
- `--models-memory-margin` only helps device memory; host (CPU) memory is
  treated as unlimited. `--models-max 1` is what protects the ~24 GB node.
- The router has no authentication. Keep `llamacpp` ClusterIP-only and never add
  it to `apps/cloudflared/configmap.yaml`.
- `local-path` is node-bound and not backed up. Losing `node-three` means
  re-downloading the GGUFs (the initContainer does this automatically).
- The ~10% speedup over the old Ollama setup was a manual, single-node
  observation, not a controlled benchmark; treat it as indicative.
