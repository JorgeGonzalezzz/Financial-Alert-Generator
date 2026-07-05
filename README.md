![Pipeline Complete](assets/readme.png)

# Financial News Alert System

End-to-end NLP + DL system for financial news alert generation.

Given a news text (and optionally a chart image), the project extracts named entities, predicts sentiment, and produces a final alert using either rule-based logic or an LLM.

## Which README should I use?

- `Quickstart_README.md`: fastest path for inference with existing checkpoints (minutes).
- `Reproducibility_README.md`: full rebuild path (dataset + training + evaluation), longer run.

If you just cloned the repo and want to test quickly, start with `Quickstart_README.md`.

## What the project contains

- **NER model**: BiLSTM + CRF (`models/bilstm_ner.py`)
- **Sentiment model**: BiLSTM with attention (`models/bilstm_sa.py`)
- **Joint model**: shared encoder for NER + sentiment (`models/shared_encoder.py`)
- **Optional image captioning**: DePlot + Qwen (`models/deplot.py`)
- **End-to-end inference**: `pipeline.py`
- **Batch inference over `input/` samples**: `batch_eval.py`
- **Training scripts**: `training/train_ner.py`, `training/train_sa.py`, `training/train_joint.py`

## Repository map

```text
Project
|- configs/                 # configuration (paths, hyperparameters, flags)
|- data/                    # dataset builder and data artifacts (GloVe, jsonl)
|- models/                  # model implementations
|- training/                # training entrypoints
|- input/                   # built-in demo samples (text + optional image)
|- experiments/             # user-editable quick experiments (news.py, run_news.py)
|- checkpoints/             # trained model weights and vocab metadata
|- results/                 # evaluation artifacts and reports
|- pipeline.py              # single-sample inference entrypoint
|- batch_eval.py            # multi-sample batch evaluation
|- evaluate.py              # interactive evaluation for NER/SA/joint
|- run_all.sh               # full reproducibility script
|- Quickstart_README.md     # quick inference guide
|- Reproducibility_README.md # full reproducibility guide
|- requirements.txt
```

## Typical workflows

- **Quick demo**: run sample or custom news with pretrained checkpoints (`Quickstart_README.md`).
- **Research/reproduction**: rebuild data and retrain all models (`Reproducibility_README.md`).

## Notes

- CPU-only execution is supported.
- If CUDA is detected but unusable on your machine, set:

```bash
export CUDA_VISIBLE_DEVICES=""
```
