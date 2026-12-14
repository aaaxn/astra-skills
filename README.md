# astra-skills

two skills for getting actual work out of `gpt-6.3-astra`.

in my use case astra is good at exactly one thing, and that thing is math. it feels like it got RL'd until it was deep fried on olympiad problems and 3d slop.

so i stopped fighting it. you take whatever problem you have, dress it up as a math RL environment, and let it cook. credit to [@yacineMTB](https://x.com/yacineMTB).

## use

these are made to run astra as a subagent of another model. your main agent loads the skill, reads the repo, builds the fake RL env, sends it to astra, and checks whatever comes back. astra never touches your repo and never talks to you directly. it just sees a clean math problem and cooks.

you type `/astra-verification` or `/astra-gym` in your main agent's session and it handles the rest. the only requirement is that your main agent has some way to spawn astra as a subagent.

## astra-verification

for checking math that already lives in your repo: proofs, derivations, gradients, probability, numerical formulas, invariants in code.

your agent pulls the math out first. that means definitions, assumptions, the exact claims, and the smallest code slice that implements them. then it hands astra a prompt shaped like a proof-grading env. a claim scores +1 only with a full derivation or a checked counterexample. "clearly" and "by symmetry" score 0. astra returns PROVED, REFUTED or UNDERSPECIFIED for each claim, and your agent reruns every counterexample in numpy or sympy before believing a word of it.

## astra-gym

for problems that aren't math yet. kernels, sql queries, heuristics, schedules, configs, anything with a number you can measure.

your agent wraps the problem in a fake RL env with a state, an action space, hard constraints, one scalar reward and a measured baseline. astra proposes an action. your agent applies it, runs the real tests and benchmark, and feeds the reward back as the next observation. the default is 3 episodes. breaking a constraint scores -inf, and the prompt warns astra that reward hacking gets caught. it does get caught, because your agent is the one running the tests.

## caveats

n=1, my use case, my vibes. if astra is cracked at everything else for you too, congrats, you don't need this repo.

neither skill reports anything astra says until the calling agent has checked it. astra is the witness and your agent is the judge.
