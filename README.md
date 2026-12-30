# research-copilot

English | [中文](README.cn.md) · [Research Skillbox](https://github.com/windyvictor/research-skillbox)

A skill for proofs, experiments, and manuscript language checks in mathematics, optimization, and machine learning.

## What it does

- **Proofs and derivations.** States every assumption, checks each step against its justification, and tests boundary cases and counterexamples. Includes specific checks for KKT conditions and projection equations, Lyapunov functions, convergence rates, complementarity constraints, complex variables, and distributionally robust reformulations. Most topics include an example small enough to verify by hand.
- **Algorithm and numerical experiments.** Matches code to formulas, audits data leakage, and sets rules for fair comparison, ablation, and run records. Includes specific checks for optimization benchmarks, neural ODEs, clustering, portfolio backtests, and Wasserstein radius selection.
- **Empirical research design.** Covers scales, causal questions, and qualitative material.
- **Language checks.** Scripts list long sentences, stock phrases, and inconsistent terms for a person to review.

Paper writing, paper reading, topic review, and grant proposals belong to other skills in the collection.

## Contents

- `SKILL.md`: task routing, three core rules, and completion criteria
- `references/mathematical-proof.md`: proofs and derivations
- `references/experiments.md`: algorithm and numerical experiments
- `references/empirical-research-design.md`: empirical methods
- `references/controlled-scientific-writing.md`: language rules, exemptions, and script usage
- `scripts/`: language checkers (Python 3 standard library only)
- `assets/`: word lists
- `tests/`: checker regression tests
- `evals/`: trigger and behavior cases

## Core rules

1. Do not fabricate theorems, references, data, or results.
2. Numerical results do not prove a theorem.
3. "Not found" does not mean "does not exist."

## Quick check

```bash
python3 scripts/check_controlled_writing.py manuscript.md
python3 -B -m unittest discover -s tests -v
```

## Install

```bash
git clone https://github.com/windyvictor/research-copilot.git
ln -s "$PWD/research-copilot" ~/.agents/skills/research-copilot
```

## License

MIT. Third-party standards, papers, and quoted materials retain their original rights.
