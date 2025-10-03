# Official LongBench v2 Evaluation Environment

Purpose
- Document how we ran the official LongBench v2 evaluation using the vendored scripts `longbench/pred.py` and `longbench/result.py`, in a way suitable for thesis Methods and reproducibility.

Scope and naming
- Benchmark name in the thesis: LongBench v2.
- Canonical evaluation phrase: “official LongBench v2 harness with fixed evaluation settings”.
- Do not mix results from any custom strict pipeline here; that belongs in the Appendix (diagnostic only).

Requirements
- Vendored LongBench repository under `longbench/` (pinned commit stored in `longbench.COMMIT`).
- OpenAI‑compatible inference server (e.g., vLLM) serving the target model.
- Model mapping and max length declared in:
  - `longbench/config/model2path.json`
  - `longbench/config/model2maxlen.json`

Quick start

1) Serve the model with vLLM (examples)
```bash
# Baseline (HF model)
vllm serve <hf-model-id> \
  --api-key token-abc123 \
  --max_model_len 131072 \
  --trust-remote-code

# Fine‑tuned checkpoint (local path)
vllm serve <local-model-or-path> \
  --api-key token-abc123 \
  --max_model_len 131072 \
  --trust-remote-code
```

2) Map the model key
- Edit `longbench/config/model2path.json` to map a short key (e.g., `Gemma-3-4B-IT`) to the HF id or local path.
- Edit `longbench/config/model2maxlen.json` to set the model’s context window (e.g., `131072`).

3) Run inference with `pred.py`
```bash
cd longbench
python pred.py --model <model-key> --n_proc 4
```
- `pred.py` calls the OpenAI‑compatible server; update URL/API key in the script if needed.
- For the thesis, keep the default prompt `longbench/prompts/0shot.txt` and use fixed evaluation settings (no CoT, no RAG, no altered prompts).

4) Aggregate with `result.py`
```bash
cd longbench
python result.py
```
- Writes aggregate metrics to `longbench/result.txt` and per‑item outputs under `longbench/results/`.

Inputs and outputs
- Inputs (configured once):
  - `longbench/config/model2path.json`
  - `longbench/config/model2maxlen.json`
  - `longbench/prompts/0shot.txt`
- Per‑item outputs:
  - `longbench/results/<model-key>.jsonl` (one JSON object per item: id, domain, length, difficulty, gold answer, model response; the harness extracts the letter answer.)
- Aggregates:
  - `longbench/result.txt` (overall and bucketed accuracies for the evaluated model).

Provenance to record in the thesis
- Harness commit: contents of `longbench.COMMIT`.
- Script and prompt: `longbench/pred.py`, `longbench/result.py`, `longbench/prompts/0shot.txt`.
- Evaluation date and run id: timestamp and path to the outputs directory (in this repo, the canonical run directory is `outputs/evals/longbench_v1/20250917_141834`; folder name is legacy, but in text write “LongBench v2 official harness”).
- Server parameters: base URL, `--max_model_len`, number of processes used.
- Any caps applied by the harness (e.g., trim cap to avoid template overflow) should be noted.

Notes and cautions
- Keep the same harness settings across all compared models.
- In our analysis, invalid responses are counted as incorrect.
- Coverage is omitted because the official per‑item schema does not expose coverage fields.
- The `longbench_v1` folder name in this repository is historical; in the thesis text always write “LongBench v2 official harness with fixed evaluation settings”.

