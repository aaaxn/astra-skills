---
name: astra-gym
description: "Optimize algorithms, kernels, queries, heuristics, schedules, configs, or any measurable objective by wrapping the problem in a synthetic RL / formal-optimization environment for gpt-6.3-astra. Use for /astra-gym or when you want Astra to optimize a non-math problem inside a fake RL loop."
disable-model-invocation: true
---

# Astra Gym

Turn any measurable engineering or optimization problem into a synthetic RL environment where `gpt-6.3-astra` acts as the policy and you act as the real environment simulator and verifier. Astra excels when a messy task is distilled into an explicit state space, action space, hard constraints, and scalar reward.

## 1. Formulate the synthetic RL environment

Inspect the target code, benchmark, or problem in the repo first, and formalize five things before calling Astra:

1. **State / Problem Space (`S`)**: Inputs, data distributions, hardware/runtime characteristics, and the current baseline implementation (`a_0`).
2. **Action / Search Space (`A`)**: Exactly what Astra is allowed to modify (algorithm, data structure, loop/kernel schedule, SQL query, heuristic, objective, config, memory layout) and what is frozen (public API, types, I/O format).
3. **Hard Constraints (`C_1, ..., C_m`)**: Correctness invariants, exact equivalence or error tolerances, determinism, memory/latency ceilings. Violating any constraint is an automatic disqualification (`REWARD = -inf`).
4. **Scalar Reward (`R(a)`)**: One primary measurable metric (wall-clock latency, throughput, FLOPs, memory footprint, compression ratio, accuracy/loss, query cost, etc.) plus the measured baseline `R(a_0)`. If there are secondary metrics, turn them into hard constraints or explicit weights—never leave the objective vague.
5. **Real Eval Harness**: The exact command, test suite, or benchmark script you will run to grade Astra's candidate actions. Run it once on `a_0` first so the baseline reward is measured, not guessed.

## 2. Craft the Optimization-RL prompt

Present the task to Astra as a formal optimization / RL environment with zero conversational fluff:

```text
ENVIRONMENT: OPT-RL-GYM (v1)
EPISODE: <k> / <max_episodes>

OBJECTIVE:
Maximize (or Minimize) scalar reward R(a) = <exact metric definition>.
Current baseline R(a_0) = <measured value>.
Target / theoretical bound (if known): <bound>.

STATE & CONTEXT:
- Target artifact: <minimal code / algorithm / query / config>
- Workload & hardware profile: <input sizes, bottlenecks, constraints>

ACTION SPACE:
- Mutable: <what you may change>
- Immutable: <frozen interfaces / contracts>

HARD CONSTRAINTS (any violation => REWARD = -inf):
- C_1: <correctness / equivalence / tolerance>
- C_2: <resource / determinism / safety bound>

EVALUATION PROTOCOL:
Your proposed action will be executed against the deterministic verifier and benchmark harness. Reward hacking (hardcoding inputs, weakening checks, trading away required precision, skipping edge cases) is automatically detected and scored -inf.

REQUIRED REASONING & OUTPUT CONTRACT:
1. Bottleneck & Lower-Bound Analysis: Identify the dominant cost (compute, memory bandwidth, algorithmic complexity, synchronization, I/O) and the theoretical limit.
2. Candidate Exploration: Compare 2-3 structurally distinct optimization strategies and estimate their reward delta and constraint risk.
3. Selected Action: Provide the exact, drop-in replacement (code/patch/algorithm/config).
4. Invariant Proof: Briefly prove why every hard constraint C_1..C_m still holds.
```

## 3. Run the RL loop (you are the environment)

- Send the prompt to `gpt-6.3-astra` at reasoning effort `high` (always use `high` unless the user explicitly specifies another effort level), through whatever harness can reach the model. With the Codex CLI:

  ```bash
  codex exec -m gpt-6.3-astra -c model_reasoning_effort=high -s read-only < episode_k.txt
  ```

- Keep Astra focused on producing the action; do not let it modify the repo directly unless you isolate it in a worktree. Prefer keeping Astra read-only and applying/evaluating its candidate yourself in a clean scratch/test harness.
- **Step transition**: When Astra returns a candidate action `a_k`:
  1. Audit it for reward hacking or subtle constraint violations.
  2. Run the real correctness checks (`C_1..C_m`) and benchmark (`R(a_k)`).
  3. Record the real observation: `REWARD`, `DELTA_VS_BASELINE`, `DELTA_VS_BEST`, `CONSTRAINT_STATUS`, and compact `PROFILER / ERROR FEEDBACK`.
- **Iterate**: Default budget is up to 3 episodes (or whatever the user specifies). For episode `k + 1`, start a fresh Astra session with the best-so-far artifact and a compact `EPISODE HISTORY` table of prior actions, measured rewards, and failure/profiler observations. Stop early if the target is reached or gains plateau.
- **Parallel search**: When the search space has orthogonal axes (e.g., algorithmic reformulation vs. low-level memory/SIMD layout), fan out parallel Astra episodes with distinct structural constraints and keep the best verified action.

## 4. Guardrails

- **No unverified wins**: Never report an optimization as an improvement until you have independently passed all hard constraints `C_1..C_m` and measured `R(a)` on the real harness.
- **No reward hacking**: Check edge cases, adversarial inputs, and numerical tolerances outside the benchmark fixture.
- **Keep scope tight**: Do not refactor unrelated code or leave temporary benchmark scaffolding in the repo unless the user wants it.
- If `gpt-6.3-astra` is unavailable, report it and stop—do not silently substitute another model.

## 5. Report

Summarize:
- Baseline vs. best verified reward (`R(a_0)` -> `R(a*)`) and exact eval command used
- Episode trajectory table (`Episode | Strategy | Constraints | Measured Reward | Kept?`)
- Exact changes applied (with file links) and any remaining theoretical headroom
