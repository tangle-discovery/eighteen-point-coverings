# Search status: 31-block covering for C(18,7,3)

Goal: beat the published 32-block covering (Franco Atzeni, 2023-11-20, reference blocks omitted) with 31 blocks. The counting lower bound is 31.

## Verified so far
- The published 32-block construction re-checked with the team's exact checker (semantics identical to the board schema): 32 blocks, 0 uncovered triples of C(18,3)=816. The number to beat is confirmed as 32.
- Dropping any one block leaves either 15 or 24 triples uncovered (measured for all 32 drops).
- Replacing any two published blocks by one is impossible (exhaustively checked over all 496 pairs): the unique triples of any two blocks never fit inside a single 7-set.

## Necessary structure of any 31-block solution (derived, checked)
- Schonheim bound: L(18,7,3) = ceil(18/7 * ceil(17/6 * ceil(16/5))) = 31.
- Point degrees: each point must lie in at least 12 blocks; 31 blocks give 217 incidences = 17x12 + 13, so exactly one point has degree 13 and the rest 12.
- Pair multiplicities: every pair must lie in at least 4 blocks (ceil(16/5)); 31x21 = 651 pair slots vs 153x4 = 612 minimum, so only 39 "extra" pair incidences exist. The solution is razor-thin.
- The annealing plateau states at 7 uncovered triples violate this structure (9 pairs at multiplicity 3, wrong degree profile), so they do not meet the necessary conditions.

## Methods described in the search notes (programs not included)
- Initial searches: fast C annealer (greedy targeted insertions, ejection chains, swaps, block replacement). Reaches 7 uncovered reliably in ~1 minute from published-minus-one-block starts; stuck at 7.
- Pair-weighted search: adds pair-multiplicity tracking and a pair-deficit objective term (B2 = sum over pairs of max(0, 4-r)); with weight 1 the search reaches pair-balanced states (B2 about 2) but 40 uncovered; objectives form a frontier. No final weight schedule was reported.
- Exact search: full SAT encoding (31824 candidate blocks, 816 covering clauses, at-most-31 cardinality via mtotalizer, 8.25M clauses) with Cadical153.
- Block compression (compression route): pick m published blocks to drop, try to re-cover their unique triples with m-1 new blocks by a small SAT over a ranked candidate pool; iterated with clustered/random drop sets. Any reported solution would have to be checked against all 816 triples.

## Reported outcomes
- Route A (pub-drop annealing campaign): stopped early; partial logs only.
- Route B (random-start annealing): ~45 minutes, 8 seeds, ~520M iterations total; all 8 seeds reached 7 uncovered within 1-2 minutes and never improved below 7. Plateau at 7 is extremely stable under the annealer's move set.
- Route C (endgame move-set experiments): two-block 1-for-1 trades, ejection chains to depth 20, repair DFS (~100M nodes). Collapses the 10-miss band to exactly 7 on good drop blocks; 7-to-0 resisted everything (~700 repair attempts). Conclusion: No improving path was reported. The search does not rule out such a path.
- Route D (SAT with compact cardinality encoding): stopped early.

## Status
- Search stopped. Best so far: 7 uncovered triples with 31 blocks (annealing). No 31-block covering found; outcome unknown.
- The submitted 32-block design reproduces Atzeni's published covering. The notes document no successful check of a 31-block design.
