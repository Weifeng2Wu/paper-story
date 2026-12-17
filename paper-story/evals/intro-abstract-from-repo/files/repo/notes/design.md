# Why ECD (design notes, M. — not for the paper as-is)

- CAD-style contrastive decoding contrasts the whole output against a context-free pass. It helps
  faithfulness but costs ROUGE and doubles latency because every token needs two forward passes.
- Pilot (results/pilot_entity_errors.csv): hallucinated entities concentrate where the model's copy
  distribution over the source is flat (high copy entropy). Low-entropy entity tokens are almost always fine.
- So: only contrast on entity spans, and scale the contrast by copy entropy. ~11% of tokens get the
  second pass -> 1.14x latency instead of ~2x.
- abl-B shows it's not just "contrast fewer tokens": random spans of the same size give almost nothing.
- Weakness: CNN/DM ROUGE-L slightly lower than beam5 for BART (41.0 vs 41.2) and Llama greedy (36.3 vs 36.5). Entity
  tagging uses spaCy en_core_web_trf; on non-news text tagging is worse (not tested).
- Only English news. No dialogue/meeting summarization tested.
