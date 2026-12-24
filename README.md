# AccessFix local model — Qwen3.5-2B

A LoRA adapter for **Qwen3.5-2B** fine-tuned on the expanded AccessFix dataset. This repository
contains the 2B adapter and its test results only. Training data, evaluation data, test fixtures,
test runner and the previous 9B adapter are not included.

## Contents

| Path | What it is |
|---|---|
| `adapter/accessfix-qwen3.5-2b-lora-q8_0.gguf` | Final fine-tuned 2B LoRA adapter, Q8_0 GGUF |
| `results/base-2b.json` | Raw 135-example eval for the untouched 2B base, final prompt |
| `results/fine-tuned-2b.json` | Raw 135-example eval for the final 2B, final prompt |
| `results/base-9b.json` | Raw 135-example eval for the 9B base reference, earlier prompt |
| `results/e2e-summary.json` | End-to-end results |
| `REPORT.md` | Test results and known gaps |

## Base model

The adapter is trained on **Qwen3.5-2B**, quantization **Q4_K_M**. The base weights are not
redistributed here. From Ollama, use `ollama pull qwen3.5:2b`; the model includes the GGUF and its
vision projector. For llama.cpp you need:

```text
Qwen3.5-2B-Q4_K_M.gguf
mmproj-F16.gguf
```

## Run with llama.cpp

```bash
llama-server \
  -m Qwen3.5-2B-Q4_K_M.gguf \
  --mmproj mmproj-F16.gguf \
  --lora adapter/accessfix-qwen3.5-2b-lora-q8_0.gguf \
  --host 127.0.0.1 --port 11500 -c 4096 -ngl 99 --reasoning-budget 0
```

The adapter is text-only; the base model supplies the vision projector. For Ollama you need a merged
build of the adapter.

## Training

- Base: Qwen3.5-2B, Q4_K_M
- Dataset: 659 text examples (11 real + 648 synthetic)
  - 48 single-title reserve-button cases
  - 64 multi-book reserve-button cases
  - 24 label-distractor cases with reserve buttons on the same page
- LoRA rank 16, 15,630,336 trainable parameters
- 3 epochs, packing enabled, max length 2048, offload 8 layers
- 1002 steps, 11m52s, training loss 0.02762
- Final model: `accessfix-qwen3.5-2b`

The prompt now explicitly covers plain-HTML literal attributes and labels that use the nearest
visible item title.

## Test result

| Check | Base 2B | Final 2B | Base 9B (reference) |
|---|---:|---:|---:|
| Text eval target changes | 79/135 | **135/135** | 135/135 |
| Exact oldText / newText | 52 / 6 | 133 / 131 | 98 / 47 |
| Demo shop | 0/38* | **38/38** | 38/38* |
| Held-out library | 8/9* | **9/9** | 9/9* |
| Light contrast | 4/11* | **11/11** | 11/11* |
| Dark contrast | 3/4* | **4/4** | 4/4* |

`*` Base 2B and 9B end-to-end figures were measured before the final prompt update; the base 2B
text eval was rerun with the final prompt. The final 2B end-to-end figures are current.

The final library run fixes both reserve buttons: **Reserve Dune** and **Reserve Emma**. The static
135-example text eval still has one exact mismatch when both reserve buttons are unlabelled in the
same prompt; the pipeline labels the first before the second. Other exact-editing gaps remain in
the library document-title wording and some link/heading wording. See [REPORT.md](REPORT.md).

The 9B base is not installed on this PC; AccessFix is configured to use the 2B.

## Limitations

- The 2B model was trained on synthetic and demo-shop data; some exact wording still differs from
  the 9B reference.
- The adapter is text-only; the base model supplies vision.
- The 2B model was trained with a 2048-token sequence cap.
- Verification in these tests uses AccessFix's axe-based verifier; human review is still needed for
  wording and design decisions.

## Licences

- The base model, Qwen3.5-2B, is Apache-2.0; see `LICENSE-APACHE`.
- The AccessFix source and data this work derives from are MIT; see `LICENSE-ACCESSFIX`.
- The adapter is a derivative of Qwen3.5-2B and is distributed under Apache-2.0.
