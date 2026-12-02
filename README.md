# Chess Move Coach

A chess coach that runs entirely on your phone. Enter your opponent's move and it suggests your best reply and explains why. It can also review whole games and train you to find good moves yourself.

The chess engine is written from scratch in JavaScript, with no chess libraries.

## Features

- **Welcome screen:** continue your last game, or start a new one.
- **Play the coach:** play the computer at four strengths (Beginner, Casual, Club, Strong). The coach reacts like a human coach: a quiet ✓ for good moves, praise for strong finds, a short note when a slightly better move existed (with a **Why?** lesson on request), and it stops the game with a question when a move really costs you. Lessons run in labelled sections on the board: your move, what it allows, the better plan, and a takeaway. It also gives a heads-up when a tactic is waiting, and notices repeated habits.
- **Game helper:** enter your opponent's moves and get your best reply, with hint and training modes.
- **Who's winning bar** under the board, updated after every move.
- **Game review:** paste a game from Chess.com or Lichess for accuracy, a "who was winning" graph, and turning points. Tap any move for a step-by-step walkthrough showing why it was a mistake and what it cost.
- **Warnings** for pieces of yours that are under attack.
- **Load a position** from a FEN.
- **Works offline** as a Home Screen app, and remembers your game.

## How the engine works

| Part | What it does |
|---|---|
| Board | 0x88 board representation (128 squares), Zobrist hashing |
| Move generator | All legal moves incl. castling, en passant and promotion. Verified with perft on 5 standard test positions (e.g. 197,281 positions at depth 4 from the start). |
| Search | Iterative deepening alpha-beta with principal variation search, aspiration windows, a transposition table, null-move pruning, late-move reductions (log-scaled), reverse futility, futility and late-move pruning, check extensions, killer and history move ordering, and quiescence search that skips losing captures. A cache of recent evaluations, and 64-bit position hashing. |
| Evaluation | Tapered middlegame/endgame scores: material, piece-square tables, passed, doubled and isolated pawns, mobility, rooks on open files and the 7th rank, bishop pair, pawn shield and king attack. v3 adds outposts and holes, square-colour weaknesses, and richer passed-pawn scoring. v5 (current) keeps v3's features with every weight re-fitted to Stockfish's judgement (see below). |
| Opening book | About 35 main-line openings |
| Game review | Win% from the evaluation; each move rated by how much win% it loses (inaccuracy 5+, mistake 10+, blunder 15+ points). Accuracy uses the Lichess formula. |

## Measured strength

Each version played matches against **Stockfish 19** with its strength limited to a set rating (`UCI_LimitStrength`), at 0.3 seconds per move, from 8 different openings played once with each colour (16 games per match).

| Version | vs Stockfish 1700 | vs 2100 | vs 2400 | Estimated rating |
|---|---|---|---|---|
| v1 | 59% (9.5/16) | 28% (4.5/16) | n/a | about 1850 |
| v2 | n/a | 56% (9/16) | 63% (10/16) | about 2300 |

Head-to-head at 0.1 seconds per move, **v2 scored 90% against v1** (20 wins, 3 draws, 1 loss), about +370 rating points.

What made the difference (each variant played 24 games against v1):

| v2 variant | Score vs v1 |
|---|---|
| New search, simple v1 scoring | 73% |
| Everything, harsh king-safety penalty | 73% |
| Everything, no king safety | 85% then 75% (re-run) |
| **Everything, softer king safety (final)** | **90%** |

Lessons: the new search (transposition table and pruning) gave most of the gain, and a king-safety rule only helped once its penalty was made gentler.

### v3: thinking in squares, not just moves

v2 lost a 94-move game without a single blunder: it pushed a pawn that left a permanent hole on d5, traded the bishop that guarded its dark squares, and then let a passed pawn through. v3 adds three evaluation features aimed at exactly that:

| Feature | What it scores |
|---|---|
| Outposts and holes | Bonus for a knight or bishop on the 4th–6th rank that no enemy pawn can ever attack (more if a pawn protects it); penalty for squares in front of your king that your pawns can never guard again, and more if an enemy piece sits there |
| Square-colour weaknesses | Extra penalty for those holes when you've lost the bishop of that colour (and more if the opponent still has one); bishops lose a little for each of their own pawns on their colour |
| Passed pawns | Bonuses for connected or protected passers, a clear path to promotion, and kings close to (or far from) the pawn in the endgame |

Each feature on its own against v2 (300 games each at 0.05 s per move, 92 openings, each played with both colours):

| Feature alone | Score vs v2 | Rating difference (95% range) |
|---|---|---|
| Outposts and holes | 52.8% | +20 (−15 to +55) |
| Square-colour weaknesses | 52.2% | +15 (−19 to +50) |
| Passed pawns | 55.3% | +37 (+4 to +71) |

**All three together: 55.0% over 400 games at 0.08 s per move, about +35 rating points (95% range +5 to +65).** In the lost game's key positions, v3 now prefers Stockfish's 11…Be6 to v2's 11…Bf5, and rates White's position after 19.fxg5 and 27.Qf6 much higher, so it sees the holes. The new code is symmetric (identical scores for mirrored positions across about 12,000 test positions) and costs only a few percent of search speed.

### Tuning experiment (not shipped)

We tried fitting all 468 evaluation weights automatically ("Texel tuning") to 86,703 positions from 1,040 fast v3 self-play games. The tuned v4 predicted game results 6.8% better on positions it never saw, but it **lost to v3**: 28.7% over 195 games, about −158 rating points (95% range −210 to −112). A more cautious tuning lost too (38.2% over 152 games, about −84), so the further the weights moved, the worse it played. A control (the same code with v3's weights) played at least as well as v3, so the build wasn't at fault. The likely cause is the data: too few positions, labelled with the results of fast games of v3 against itself. v3 stays the engine.

### v5: weights fitted to Stockfish's judgement (current engine)

The tuning failed because its targets were noisy: who won a fast, mistake-filled game. So Stockfish 19 scored all 86,703 positions at depth 12 (about 50 ms each), and the same tuner fitted v3's 468 weights to those scores instead, with a gentle limit on how far each weight could move.

| | v3 | v4 (fast-game results) | v5 (Stockfish scores) |
|---|---|---|---|
| Gap from Stockfish's score, held-back positions (lower is better) | 0.02966 | 0.02935 | **0.02466** (−16.9%) |
| Against v3 | — | 28.7% over 195 games (about −158) | **51.6% over 400 games (about +11, 95% range −20 to +43)** |

v5 judges positions much more like Stockfish and its weights look like real chess knowledge: passed pawns gain value steadily as they advance, and knight and bishop are worth about the same. Over the board it's level with v3, not a proven gain. It was briefly the app's engine before v6 replaced it.

### v6: faster, smarter search (current engine)

v6 keeps v5's evaluation and changes how it searches. Profiling showed almost half the time went into evaluating positions, so:

- **Speed:** recent evaluations are cached by position hash, and piece values come from one precomputed table instead of several lookups. About 1.5x faster, with identical scores.
- **Hash bug fixed:** the "64-bit" position hash was really 32-bit, because its two halves came from the same linear random-number generator, which made the second half a fixed function of the first. That caused about 3 collisions per 150,000 positions, so the transposition table occasionally used the wrong position's result. A non-linear generator fixed it: zero collisions in 359,000 positions.
- **Search features:** aspiration windows, futility and late-move pruning, log-scaled late-move reductions, and skipping losing captures in the capture search. About one ply deeper in the same time.

| Test (0.08 s per move) | Games | Score | Rating difference (95% range) |
|---|---|---|---|
| Speed and hash fix vs v5 | 110 | 65.0% | +108 (+55 to +166) |
| Search features on vs off | 200 | 63.5% | +96 (+56 to +139) |
| **v6 vs v5** | **199** | **72.1%** | **+165 (+122 to +213)** |

Caveats: 16–24 games per match is a small sample, so each number is roughly ±150 points. The ratings are on Stockfish's own scale and are not the same as Chess.com ratings.

## Files

- `index.html`: the whole app (engine, interface, pieces)
- `manifest.webmanifest`: app name and icon for the Home Screen
- `sw.js`: offline support (bump the version name after changing `index.html`)
- `icon-*.png`: app icons

## Copyright

© 2026 Fazal Mahmood. All rights reserved.

Move Coach is made for learning chess. Using it for help during live games on chess sites breaks their fair-play rules; use it to practise and to review finished games. Not affiliated with Chess.com, Lichess, Apple or the Stockfish project.
