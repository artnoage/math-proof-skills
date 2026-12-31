# Three skills for working on mathematical proofs

I start with the argument I find most plausible and try to break the step I trust least.

These are portable editions of three working instructions for AI-assisted mathematics. Each folder stands alone. To use one in Codex, put that folder under your personal skills directory. A reader without an agent can use the same questions on paper.

| When you need to… | Read |
|---|---|
| Choose between competing arguments | [Chains](solve-math-with-chains/SKILL.md) |
| Break one argument into statements you can test | [Reductions](solve-math-with-reductions/SKILL.md) |
| Translate an obstruction into another field | [Reformulations](solve-math-with-reformulations/SKILL.md) |

## A worked example

The [short-interval example](example.md) reconstructs the logic of a proof about polynomial congruences from the public [preprint](https://doi.org/10.5281/zenodo.25710245) and [Lean source](https://github.com/artnoage/polynomial-preimages-lean/tree/f8bf1de19087027091c6304d17ee5b1893d661fc). A reader can check the proposed reduction by hand and compare it with a machine-checked proof.

The preprint appeared on 28 December 2026. All three methods existed by then. The explicit two-stage lemma test and the fresh-solver procedure were added on 30 and 31 December respectively. This example explains the mathematics retrospectively. It makes no claim that the agents executed every instruction or that using the skills guarantees a proof.

## What counts as evidence

A checked implication can still depend on a false premise. A finite search can find a witness and can prove a bounded statement when it exhausts the specified domain. Keep a general assertion open until its proof or refutation is checked. A referee score says how well the argument survived that particular reading.

Vaios Laschos
