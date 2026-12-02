# Nova Checkers

A compact, deterministic English draughts engine for the
[make.fun tiny checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=7625vhxg).

[![Tiny checkers bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Practice rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Hxk-user6/makefun-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward status](https://make.fun/badge/tiny-checkers-01-run-20261201/Hxk-user6/makefun-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

`main.py` is a standalone Python 3.13 engine: a 32-dark-square bitboard,
compulsory full-capture generation, and deterministic fixed-budget negamax
with alpha-beta pruning and a transposition table. It speaks only the contest
env protocol and uses only the standard library.
