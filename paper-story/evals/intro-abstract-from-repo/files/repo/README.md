# ecd-sum (internal)

Entity-span contrastive decoding for abstractive summarization. Goal: fewer hallucinated entities
(names, numbers, dates, places) without retraining the summarizer.

Status: main runs done (V3 = final config). Paper target: ACL 2027 long.

## Layout
- `ecd/decode.py` — decoding loop. `--mode ecd` turns on span contrast.
- `configs/` — V1 (contrast every token), V2 (contrast on entity spans, fixed alpha), V3 (entity spans + adaptive alpha from copy entropy).
- `results/` — main table, ablation, pilot diagnostic, human eval, speed.
- `notes/` — design notes and meeting notes.

## Run
    python -m ecd.run --cfg configs/v3.yaml --data xsum
