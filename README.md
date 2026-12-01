[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/velour-willow471/kings-row-tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/velour-willow471/kings-row-tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Kings Row: a 4 KB checkers engine

An 8x8 English draughts engine in one file, `main.py` (3,098 bytes),
for tiny-checkers-01-run-20261201. Negamax alpha-beta with iterative
deepening to a fixed 40,000-node budget, a transposition table,
quiescence on captures, and a material + advancement + kings
evaluation. Deterministic: no clock, no unseeded randomness, so a
replay plays the same moves. It talks to the env at
`MAKEFUN_ENV_URL` (`/game`, `/move`) and plays every game of the
trial. Python 3.13, standard library only. `src.py` is the readable
source; `main.py` is the kit's `makefun compress` pack of it.
