# tiny-checkers-01

A 4 KB checkers engine (8x8 English draughts) in pure Python 3.13 stdlib:
bitboard move generator, PVS + transposition table + killers/history, LMR,
single-reply extension, capture quiescence, and a tuned material+positional
evaluation. 100% deterministic — search is bounded by a fixed node budget,
never by wall-clock time. Built for the make.fun `tiny-checkers-01` bounty.
