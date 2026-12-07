# Tiny checkers engine

A checkers engine (8x8 English draughts) in 4 KB of Python: alpha-beta
search with iterative deepening to a fixed node budget, quiescence on
captures, transposition table, killer/history move ordering, and a
material + piece-square evaluation. Deterministic: fixed node counts,
no clock, no randomness. Plays the make.fun env protocol
(POST /game, /move) at MAKEFUN_ENV_URL.

Entry for make.fun competition tiny-checkers-01-run-20261201.
