# tiny-checkers-4kb

A checkers engine in under 4 KB of Python for the [make.fun bounty tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

![](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![](https://make.fun/badge/tiny-checkers-01-run-20261201/anjay1933/tiny-checkers-4kb/rank.svg)
![](https://make.fun/badge/tiny-checkers-01-run-20261201/anjay1933/tiny-checkers-4kb/reward.svg)

`main.py` (lzma+base85 packed from the readable engine source) plays 8x8 English draughts via the env protocol: negamax alpha-beta with PVS, capture-only quiescence, a transposition table, fixed per-move node budgets from a deterministic trial-wide node bank, and a hand-crafted evaluation (material, advancement, back-rank guards, king centralization, endgame approach) plus a midgame root-depth extension.
