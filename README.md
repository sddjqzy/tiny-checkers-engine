# Tiny checkers engine (4 KB of Python)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sddjqzy/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sddjqzy/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

English draughts engine for tiny-checkers-01-run-20261201: alpha-beta
search with transposition table, killer/history move ordering and
capture quiescence, to a fixed node budget (12,000 nodes a move) so
every trial replays deterministically. Material + piece-square eval
(man 100, king 150). Plays through the env at MAKEFUN_ENV_URL.
No model calls, no clock in the search.

`main.py` is the whole engine (3,623 bytes): a zlib/base64 payload
with a one-line unpacker, as the rules allow. MIT licensed.
