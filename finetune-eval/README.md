# finetune-eval skill

Runs the full Qwen2.5-1.5B finetuning and evaluation pipeline for Slips IDS alert summarization.

## Quick Reference

```bash
/finetune-eval                          # Full pipeline from scratch
/finetune-eval --skip-to 2             # Skip dataset prep, start from training
/finetune-eval --skip-to 3             # Skip training, serve existing model
/finetune-eval --skip-to 4             # Skip training+serve, run inference only
/finetune-eval --skip-to 5             # Re-run judge evaluation on existing inference results
/finetune-eval --skip-to 6             # Re-analyze existing results, generate report only
/finetune-eval --list-steps            # Print phase descriptions and exit
```

## Phases

| N | Phase | Key Output |
|---|-------|------------|
| 1 | Dataset preparation | `filtered_train.json`, `train_dataset.json` |
| 2 | Training (SFT) | `/CEPH/LLM-models/qwen_finetuned/` |
| 3 | Serve model | HTTP server on `localhost:8000` |
| 4 | Inference | `finetuned_eval_results.json` |
| 5 | Judge evaluation + analysis | `results/finetuned_report.md`, `results/finetuned_data.csv` |
| 6 | Improvement report | Printed report + `status/finetune_eval_TIMESTAMP.md` |

`--skip-to N` starts at phase N and runs all remaining phases through to phase 6.

## Notes

- **Phase 1 is deterministic** — it always produces the same output. Skip it with `--skip-to 2` on retraining runs unless the source datasets have changed.
- **Phase 2 takes 30–90 minutes.** Requires a CUDA GPU with ≥12GB VRAM. If OOM, reduce `max_seq_length` in `config.yaml`.
- **Phase 3 runs in the background.** The skill polls `localhost:8000` for up to 5 minutes before proceeding.
- **Phase 5 costs API credits.** Do not retry blindly on failure — check the error first.
- **Baseline to beat:** Qwen2.5 3b base scores 4.38 avg / 15.6% win rate.

## Override Arguments

| Argument | Default | When to use |
|----------|---------|-------------|
| `--model-path PATH` | `/CEPH/LLM-models/qwen_finetuned` | Testing a different checkpoint |
| `--judge MODEL` | `gpt-oss-120b` | Switching judge model |
| `--judge-url URL` | `https://llm.ai.e-infra.cz/v1` | Using a different endpoint |
| `--api-key KEY` | `$OPENAI_API_KEY` | Explicit key override |

## Common Workflows

**Retrain and evaluate from scratch (typical use):**
```
/finetune-eval --skip-to 2
```
Skips dataset prep (unchanged), retrains, runs inference, evaluates, generates report.

**Re-evaluate with a different judge:**
```
/finetune-eval --skip-to 5 --judge gpt-4o --judge-url https://api.openai.com/v1
```

**Just re-read existing results and regenerate the report:**
```
/finetune-eval --skip-to 6
```
