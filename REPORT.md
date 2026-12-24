# Base vs fine-tuned 2B — test report

Date: 24 December 2026

## Why the model was trained

The untouched Qwen3.5-2B base did not score full marks. With the earlier prompt it scored 83/135
on the text eval and its end-to-end runs were demo 0/38, library 8/9, light contrast 4/11, and dark
contrast 3/4. With the final prompt it scores **79/135** target changes (52 exact `oldText`,
6 exact `newText`, 135 no-error responses). The fine-tune was therefore triggered.

## Final training run

- Base: Qwen3.5-2B, Q4_K_M
- Dataset: 659 text examples (11 real + 648 synthetic)
  - 48 single-title reserve-button cases
  - 64 multi-book reserve-button cases
  - 24 label-distractor cases with reserve buttons on the same page
- LoRA: rank 16, 15,630,336 trainable parameters
- 3 epochs, packing enabled, max length 2048, offload 8 layers
- 1002 optimizer steps, 11m52s, training loss 0.02762
- Final Ollama model: `accessfix-qwen3.5-2b`
- Adapter in this repository: `adapter/accessfix-qwen3.5-2b-lora-q8_0.gguf`

The prompt explicitly covers plain-HTML literal attributes and labels that use the nearest visible
item title. The training examples that use those rules are generated with the current runtime
prompt.

## Text eval (135 examples, current prompt)

| Metric | Base 2B | Final fine-tuned 2B | 9B base (earlier prompt) |
|---|---:|---:|---:|
| No errors | 135 | 135 | 135 |
| Target change | 79 | **135** | 135 |
| Exact `oldText` | 52 | 133 | 98 |
| Exact `newText` | 6 | 131 | 47 |

The library reserve buttons are fixed in the end-to-end run:

- `index.html:17` -> **button "Reserve Dune"**
- `index.html:21` -> **button "Reserve Emma"**

One static text-eval case is still exact-mismatched: when both reserve buttons are unlabelled in the
same prompt, the second button still copies the first title. In the real pipeline the first button
is labelled before the second is processed, and the second then gets the correct title. Other
exact-editing gaps remain in the library document-title wording and some link/heading wording.

## End-to-end tests

| Test | Final fine-tuned 2B | 9B base (earlier prompt) |
|---|---|---|
| Demo shop | **38/38**, clean | 38/38, clean |
| Held-out library | **9/9**, both reserve buttons correct | 9/9, clean |
| Light contrast fixture | **11/11**, clean | 11/11, clean |
| Dark contrast fixture | **4/4**, clean | 4/4, clean |

The earlier base-2B end-to-end run, before the prompt update, was demo 0/38, library 8/9, light
contrast 4/11, and dark contrast 3/4. It was not rerun after the prompt update.

## Conclusion

The final fine-tuned 2B matches the 9B base on the current end-to-end suite and gets all 135 target
changes in the text eval. It still has a 131/135 exact `newText` score on the static eval, including
the both-buttons-unlabelled edge case above. The 9B base is not included in this repository; the 2B
is the model kept on this PC.

## Result files

- `results/base-2b.json`: raw base-2B eval with the final prompt.
- `results/fine-tuned-2b.json`: raw final-2B eval with the final prompt.
- `results/base-9b.json`: raw base-9B reference eval from the earlier prompt.
- `results/e2e-summary.json`: end-to-end summary.

## Possible next steps

1. Add more cases where both reserve buttons are unlabelled so the static prompt is disambiguated
   without the pipeline's sequential labelling.
2. Re-run the base-2B and base-9B end-to-end suites under the final prompt if a fully consistent
   historical comparison is needed.
