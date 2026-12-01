# Tiny Checkers — 4KB Python Engine

Alpha-beta checkers engine (English draughts, OpenSpiel dialect) in ≤4,096 bytes of Python, for [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201).

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/azkhabaskara/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/azkhabaskara/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

`main.py` is the whole engine: alpha-beta + transposition table + quiescence through forced captures, fixed node budget (deterministic, no clock). It talks to the env over HTTP and plays up to 24 games a trial against the house ladder.
