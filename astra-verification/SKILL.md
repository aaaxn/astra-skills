---
name: astra-verification
description: "Verify math, proofs, derivations, numerical formulas, gradients, probability/stats, and mathematical code invariants by delegating to gpt-6.3-astra inside a strict formal-math RL environment prompt. Use for /astra-verification or when you want Astra to rigorously audit math in a repo."
disable-model-invocation: true
---

# Astra Verification

Use `gpt-6.3-astra` as a formal mathematical verifier by stripping away repo noise and framing the review as a strict mathematical RL / proof-grading environment. You own problem extraction, environment framing, and independent verification of Astra's findings. Astra owns the raw mathematical proof and refutation work.

## 1. Extract and isolate the math

Do not dump raw files or vague "check if this repo is right" prompts onto Astra. Read the target code, papers, notebooks, or LaTeX yourself first, and extract a self-contained mathematical specification:

- **Definitions & domains**: Every symbol, set, tensor shape, index convention, dtype/precision, and sign convention.
- **Assumptions & preconditions**: Distributional assumptions, regularity/differentiability, positive-definiteness, boundary conditions, independence, normalization.
- **Claims to verify (`P_1, ..., P_k`)**: Exact equations, theorems, bounds, gradient formulas, complexity claims, or invariants that the code relies on.
- **Code-to-math slice**: Include only the minimal exact code snippets implementing those formulas, annotated with line numbers and variable-to-symbol mappings.

If the target spans several independent claims or modules, split them into separate environments and run separate Astra sessions in parallel rather than bundling unrelated proofs into one prompt.

## 2. Craft the Math-RL environment prompt

Frame the delegate prompt so Astra operates in formal mathematical verification mode with zero conversational filler:

```text
ENVIRONMENT: FORMAL-MATH-VERIFY-RL (v1)
MODE: STRICT PROOF & COUNTEREXAMPLE VERIFIER

TASK:
Verify each proposition P_1..P_k and audit code-to-math equivalence against the exact snippets provided.

SPECIFICATION:
- Domains & Notation: <exact definitions, shapes, sign conventions>
- Assumptions: <explicit hypotheses>
- Propositions:
  - P_1: <exact mathematical claim>
  - ...
- Implementation Slice:
  <minimal code with file:line and symbol mapping>

REWARD & GRADING PROTOCOL:
- +1.0 per claim ONLY IF you provide either:
  (a) A complete, step-by-step derivation/proof with every algebraic, analytic, and boundary condition justified, OR
  (b) An explicit, minimal, numerically/symbolically checked counterexample that refutes the claim or breaks code-to-math equivalence.
- 0.0 (HARD FAIL) for:
  - Hand-waving ("clearly", "trivially", "by symmetry" without proof),
  - Skipping edge/degenerate cases (0, empty set, singular/rank-deficient matrices, NaN/Inf, sign flips, off-by-one indices, missing constants/factors of 2, log-space underflow, numerical cancellation),
  - Confusing necessary vs. sufficient conditions or silently adding unstated assumptions.

REQUIRED ADVERSARIAL PASS:
Before finalizing each verdict, actively try to falsify your own proof and test extreme/degenerate parameter values.

OUTPUT CONTRACT:
For each P_i:
1. Verdict: PROVED | REFUTED | UNDERSPECIFIED
2. Derivation or Minimal Counterexample (exact values/expressions)
3. Code-vs-Math Equivalence Audit (line-by-line match or exact divergence)
4. Hidden Assumptions / Numerical Hazards (only concrete, non-trivial ones)
```

Adapt the template to the domain (e.g., measure theory, convex optimization, ML gradients/losses, numerical linear algebra, cryptography, probability, discrete math). Keep it crisp, symbolic, and unambiguous.

## 3. Delegate to Astra

- Send the prompt to `gpt-6.3-astra` at reasoning effort `high` (always use `high` unless the user explicitly specifies another effort level), through whatever harness can reach the model. With the Codex CLI:

  ```bash
  codex exec -m gpt-6.3-astra -c model_reasoning_effort=high -s read-only < verify_env.txt
  ```

- Keep Astra read-only and self-contained; give it the extracted spec directly so it does not waste budget wandering the repo.
- If `gpt-6.3-astra` is unavailable, report it and stop—do not silently substitute another model.

## 4. Independently verify Astra's findings

Treat Astra's output as a strong mathematical witness, not gospel:

- Check every `REFUTED` verdict and counterexample against the real code. When possible, run a quick Python/SymPy/NumPy check to confirm counterexamples, gradients (e.g., finite differences / autograd), or algebraic identities.
- Separate real bugs in the repo from extraction errors in your own spec. If your spec dropped a precondition that exists in the code, fix the spec and re-verify in a new Astra session.
- Do not edit product code unless the user asked you to fix what you find. If you do fix a bug, run a fresh verification round on the updated code.

## 5. Report

Return a concise summary:
- Table of propositions: `Claim | Verdict | Code Location | Key Finding / Counterexample`
- Concrete bugs or mathematical discrepancies confirmed in the repo (with exact file links and minimal counterexamples)
- Unverified assumptions, numerical edge cases, or bounds left out of scope
