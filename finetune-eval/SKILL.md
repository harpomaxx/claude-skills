---
name: finetune-eval
description: Orchestrates the full Qwen Slips IDS finetuning pipeline: dataset prep → training → inference → LLM-as-judge evaluation → improvement report. Use when retraining or evaluating the finetuned model.
argument-hint: [--model-path PATH] [--judge MODEL] [--judge-url URL] [--api-key KEY] [--skip-to N] [--list-steps]
allowed-tools: Bash, Read, Write, Glob
---

# /finetune-eval — Qwen Slips IDS Finetuning → Evaluation Pipeline

Orchestrates the full pipeline: dataset preparation → training → inference → LLM-as-judge evaluation → improvement report.

## Arguments (all optional)

| Argument | Default | Description |
|----------|---------|-------------|
| `--model-path PATH` | `/home/harpo/CEPH/LLM-models/qwen_finetuned` | Finetuned model path for serving and inference |
| `--judge MODEL` | `gpt-oss-120b` | Judge model name for evaluate_summaries.py |
| `--judge-url URL` | `https://llm.ai.e-infra.cz/v1` | Base URL for the judge API |
| `--api-key KEY` | `$OPENAI_API_KEY` env var | API key for the judge endpoint |
| `--skip-to N` | `1` | Skip to phase N (2=train, 3=serve, 4=infer, 5=eval, 6=report) |
| `--list-steps` | — | Print the description of each phase and exit. No pipeline runs. |

## If `--list-steps` is provided

Print the following and stop — do not execute any phase:

```
Finetuning & Evaluation Pipeline — Phase Reference

  Phase 1 — Dataset Preparation
    filter_dataset.py      Filters 532 raw incidents by quality (score ≥ 4, token length 50–400).
                           Outputs filtered_train.json (90%) and filtered_eval.json (10%).
    select_best_responses.py  Picks the highest-scored model response per incident as ground truth.
                           Outputs train_dataset.json and eval_dataset.json in conversation format.

  Phase 2 — Training
    train_qwen.py          Fine-tunes Qwen2.5-1.5B with Unsloth + LoRA (SFT mode by default).
                           Reads config.yaml for all hyperparameters. Saves checkpoint to output_dir.

  Phase 3 — Serve Model
    serve_model.py         Loads the finetuned checkpoint and starts an OpenAI-compatible HTTP
                           server on localhost:8000. Runs in background; polled for readiness.

  Phase 4 — Inference
    run_finetuned_inference.py  Sends each incident in filtered_eval.json to the local model API.
                           Writes responses as llm_finetuned_analysis into finetuned_eval_results.json.

  Phase 5 — Judge Evaluation + Analysis
    evaluate_summaries.py  LLM-as-judge: ranks all 5 model responses per incident (GPT-4o,
                           GPT-4o-mini, Qwen2.5, Qwen2.5 3b, Finetuned). Writes finetuned_results.json.
    analyze_results.py     Computes win rate, avg score, position distribution — overall, by
                           category (Malware/Normal), and by complexity (simple/medium/complex).
                           Writes finetuned_report.md and finetuned_data.csv.

  Phase 6 — Improvement Report
    (Claude analysis)      Reads finetuned_report.md and finetuned_data.csv. Compares finetuned
                           model against the Qwen2.5 3b baseline (4.38 avg score, 15.6% win rate).
                           Identifies weakest complexity tier and category, then outputs concrete
                           suggestions for data, training config, and next steps.
                           Saves a timestamped summary to status/finetune_eval_TIMESTAMP.md.

Use --skip-to N to jump directly to any phase when earlier outputs already exist.
```

---

## Environment Constants

Use these paths throughout — never hardcode them inline:

- `WORK_DIR` = `/home/harpo/dropbox/unsloth-scripts`
- `ALERT_DIR` = `/home/harpo/dropbox/alert_summary`
- `PYTHON` = `WORK_DIR/venv/bin/python3`
- `STATUS_DIR` = `WORK_DIR/status`
- `SERVE_URL` = `http://localhost:8000/v1`

---

## Rules

1. Always use `PYTHON` (the venv interpreter), never bare `python3`.
2. After every script, verify its expected output file exists. If missing, **stop and report the exact path expected**.
3. Print a section header before each phase: `=== PHASE N: Name ===`
4. Record the start timestamp at the beginning: `date +%Y%m%d_%H%M%S`
5. Save a timestamped status summary to `STATUS_DIR/finetune_eval_TIMESTAMP.md` at the end of Phase 6.
6. Handle `--skip-to N`: skip all phases before N, but always verify that the expected input files for phase N exist before proceeding.

---

## Phase 1: Dataset Preparation

**Skip condition:** `--skip-to 2` or higher — verify `WORK_DIR/train_dataset.json` and `WORK_DIR/eval_dataset.json` exist.

### Step 1.1 — Filter dataset

```bash
cd WORK_DIR && PYTHON filter_dataset.py
```

Expected outputs — check both exist before continuing:
- `WORK_DIR/filtered_train.json`
- `WORK_DIR/filtered_eval.json`

Print the train/eval counts from stdout.

### Step 1.2 — Select best responses

```bash
cd WORK_DIR && PYTHON select_best_responses.py
```

Expected outputs:
- `WORK_DIR/train_dataset.json`
- `WORK_DIR/eval_dataset.json`

Print the chosen model distribution from stdout.

---

## Phase 2: Training

**Skip condition:** `--skip-to 3` or higher — verify `MODEL_PATH` directory exists and is non-empty.

### Pre-flight

Verify these files exist:
- `WORK_DIR/train_dataset.json`
- `WORK_DIR/eval_dataset.json`
- `WORK_DIR/config.yaml`

### Step 2.1 — Train

```bash
cd WORK_DIR && PYTHON train_qwen.py
```

This is long-running (30–90 minutes). Let it run and show output.

### Post-training check

Verify `MODEL_PATH/` exists and is non-empty:

```bash
ls MODEL_PATH/
```

If missing or empty, report the failure and suggest:
- If OOM: reduce `max_seq_length` from 4096 to 2048 in `config.yaml`, or run a smoke test with `max_steps: 100`
- Check `nvidia-smi` for available VRAM

---

## Phase 3: Serve Model

**Skip condition:** `--skip-to 4` or higher — verify the server is already running by polling `SERVE_URL/models`. If it responds, proceed to Phase 4.

### Step 3.1 — Launch server in background

Check CUDA availability first:

```bash
PYTHON -c "import torch; print(torch.cuda.is_available())"
```

If CUDA is available:
```bash
# run_in_background=true
cd WORK_DIR && PYTHON serve_model.py MODEL_PATH --device cuda --quant 4bit
```

If CUDA is not available:
```bash
# run_in_background=true
cd WORK_DIR && PYTHON serve_model.py MODEL_PATH --device cpu
```

### Step 3.2 — Readiness polling

Poll up to 30 times with 10-second intervals (5 minutes total):

```bash
curl -s --max-time 5 http://localhost:8000/v1/models
```

- If response contains `"data"`: server is ready — proceed.
- If all 30 attempts fail: stop and report. Suggest:
  - Check VRAM: `nvidia-smi`
  - Check port conflict: `lsof -i :8000`
  - Try without quantization or with `--device cpu`

Print: `Server ready. Model loaded on localhost:8000.`

---

## Phase 4: Inference

**Skip condition:** `--skip-to 5` or higher — verify `WORK_DIR/finetuned_eval_results.json` exists.

### Pre-flight

Verify `WORK_DIR/filtered_eval.json` exists.

### Step 4.1 — Run inference

```bash
cd WORK_DIR && PYTHON run_finetuned_inference.py \
  --input filtered_eval.json \
  --output finetuned_eval_results.json \
  --url SERVE_URL \
  --model-name finetuned \
  --max-tokens 512 \
  --max-input-tokens 4096
```

Expected output: `WORK_DIR/finetuned_eval_results.json`

Print the count of records written. If the count is less than `filtered_eval.json`, note that some entries were skipped due to input length.

---

## Phase 5: Judge Evaluation + Analysis

**Skip condition:** `--skip-to 6` — verify `ALERT_DIR/results/finetuned_report.md` and `ALERT_DIR/results/finetuned_data.csv` exist.

### Step 5.1 — LLM-as-judge evaluation

```bash
cd ALERT_DIR && PYTHON evaluate_summaries.py \
  --input WORK_DIR/finetuned_eval_results.json \
  --output results/finetuned_results.json \
  --judge JUDGE_MODEL \
  --base-url JUDGE_URL \
  --api-key API_KEY
```

Expected output: `ALERT_DIR/results/finetuned_results.json`

This step costs API credits — do not retry blindly if it fails. Check the error carefully first.

### Step 5.2 — Analyze results

```bash
cd ALERT_DIR && PYTHON analyze_results.py \
  --results results/finetuned_results.json \
  --summary results/finetuned_report.md \
  --csv results/finetuned_data.csv
```

Expected outputs:
- `ALERT_DIR/results/finetuned_report.md`
- `ALERT_DIR/results/finetuned_data.csv`

---

## Phase 6: Improvement Report (Claude Analysis)

**Skip condition:** none — always run this phase.

### Step 6.1 — Read outputs

Read both files in full:
- `ALERT_DIR/results/finetuned_report.md`
- `ALERT_DIR/results/finetuned_data.csv`

### Step 6.2 — Compute metrics

Extract for the Finetuned model from the report:
- `avg_score`, `win_rate`, `avg_position`

Known baseline (Qwen2.5 3b base):
- avg_score = 4.38, win_rate = 15.6%

Compute:
- `score_delta` = finetuned_avg_score − 4.38
- `win_rate_delta` = finetuned_win_rate − 15.6%

From the CSV, group rows by `event_count`:
- simple: < 500, medium: 500–1999, complex: ≥ 2000

For each group and for Malware/Normal, compute finetuned avg score and win rate.
Identify the weakest tier and category.

### Step 6.3 — Output structured report

Print the following:

---
# Finetuned Model Improvement Report
**Run Date:** [timestamp]
**Model:** [MODEL_PATH]
**Judge:** [JUDGE_MODEL]
**Incidents Evaluated:** [N]

## Performance vs Baseline

| Metric | Finetuned | Qwen2.5 3b (base) | Delta |
|--------|-----------|-------------------|-------|
| Avg Score | X.XX | 4.38 | ±X.XX |
| Win Rate | X.X% | 15.6% | ±X.X% |
| Avg Position | X.XX | — | — |

**Verdict:** [IMPROVED / REGRESSED / EQUIVALENT] vs base Qwen2.5 3b

## Complexity Breakdown

| Complexity | Events | Finetuned Score | Finetuned Win Rate | vs Baseline |
|------------|--------|----------------|-------------------|-------------|
| Simple | <500 | | | |
| Medium | 500–1999 | | | |
| Complex | ≥2000 | | | |

[Identify weakest tier and explain probable cause.]

## Category Breakdown

| Category | Finetuned Score | vs Baseline |
|----------|----------------|-------------|
| Malware | | |
| Normal | | |

[Note any large gap and explain likely cause.]

## Improvement Suggestions

### Data
- If complex is weakest: verify training examples with event_count ≥ 2000 are not truncated at seq_len 4096
- If one category dominates failures: check class balance in `filtered_train.json` and oversample in `filter_dataset.py`
- General: run `create_preference_dataset.py` and add a DPO stage

### Training Config (`config.yaml`)
- score_delta < 0 (regression): reduce `num_train_epochs` to 2, add `lora_dropout: 0.05`, reduce `lora_r` to 8
- score_delta 0–0.5 (small improvement): increase `lora_alpha` to 64, lower `learning_rate` to 0.0001
- score_delta > 1.0 (strong improvement): proceed to DPO with `mode: dpo`

### Next Steps (Priority Order)
1. [Highest-leverage action based on the analysis]
2. [Second action]
3. [Third action]

---

### Step 6.4 — Save status summary

Write to `STATUS_DIR/finetune_eval_TIMESTAMP.md`:

```markdown
# Finetune Eval Run — TIMESTAMP
- Model: MODEL_PATH
- Judge: JUDGE_MODEL
- Incidents: N
- Finetuned avg score: X.XX (delta: ±X.XX vs baseline 4.38)
- Finetuned win rate: X.X% (delta: ±X.X% vs baseline 15.6%)
- Verdict: IMPROVED / REGRESSED / EQUIVALENT
- Weakest tier: simple / medium / complex
- Top suggestion: [one line]
- Full report: ALERT_DIR/results/finetuned_report.md
```
