Notes from the author (for you, the writing assistant):
- Core idea: the GRPO gradient for a prompt scales with sqrt(p(1-p)) of its pass rate p (Theorem 1), so prompts with p near 0 or 1 give ~no gradient. 58% of prompts are in that state by step 200 (Fig. 3). VarSel estimates each prompt's current reward variance from recent rollouts and spends rollouts on high-variance prompts.
- Closest prior work: static curricula (difficulty fixed before training) and DAPO's dynamic sampling (filters zero-variance groups AFTER generating them, so it still pays for those rollouts).
- Target: ICML. Please polish the intro; keep the citation keys and labels.
