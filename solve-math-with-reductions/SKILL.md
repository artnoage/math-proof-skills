---
name: solve-math-with-reductions
description: Turn a mathematical proof plan into a tree of precise implications. Check the premises for consistency, seek counterexamples to weak lemmas and track what remains open.
---

# Check a reduction

State the target exactly. When using Lean, compare the formal target with the source, including boundary cases. Search for already verified instances before creating another node.

## Break one claim into smaller claims

Propose a small set of explicit hypotheses, usually two to four. For each, record how it compares to the target in strength, why it seems plausible and the case you most doubt. A repackaging of the goal needs a substantive new method before it earns another round of work.

Prove the implication from these hypotheses to the target separately. For a formal implication, compile it under the intended toolchain and inspect its assumptions. For a written argument, request an independent line-by-line check when authorized. Preserve an explicit list of unresolved inputs.

## Try to refute the weakest input

For a statement of the form $\forall x,\ H(x)\Rightarrow C(x)$, keep the complete domain and quantifiers.

1. Find an instance satisfying all of $H$ together. If the premises are contradictory, explain the vacuity and check their intended meaning. For a contradiction proof, distinguish the background hypotheses from the supposed counterexample.
2. Allow the variables to vary again and look for $H(x)\land\neg C(x)$. Try a hand example, exact enumeration or a suitable local solver. Verify a hit in the original definitions. Record the domain and computational limits. A bounded miss, timeout or unknown leaves any untested cases open.
3. For an assertion that some constant bounds every ratio, a single large ratio forces a lower bound on that constant. A refutation must defeat every admissible constant. For an eventual conclusion, preserve the threshold quantifier.

Keep every genuine witness and replay it against repairs. A false sufficient condition can leave the original claim entirely open.

## Maintain the proof tree

For each node record its statement, parent implication, status, evidence, reviewer and next check. Use separate branches for alternative reductions. A branch closes when its implication and all premises are established. The parent closes if one complete branch works. Stop subdividing when another split leaves the same obstruction in a single assumption.

## Deliver and review

Report the root verdict and the smallest unresolved leaves. Separate inference validity, premise status and formal verification. Ask independent reviewers, when authorized, to reconstruct the implication, test edge cases, and try to invalidate the claimed closure. Seek each available provider's judgment within its capabilities. A 5 out of 10 means the reader still has to supply a substantive step. An 8 means the dependencies are checkable and the limitations explicit. Report evidence for each score, median and range, and mark unverified dimensions as such.
