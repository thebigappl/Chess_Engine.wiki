The following code gives a rough gist of how Negamax search works.

It attempts to maximise the utility of both players and is a variant of minimax search.

We first check for terminal positions before we evaluate the current depth. These are because scenarios like checkmate and stalemate are leaf nodes in the search tree and search cannot continue any further (intuitively, this marks the end of the game). These are given scores accordingly: checkmate is given a large negative score, this is because checkmate is evaluated from the perspective of the current side to move. If stalemate, intuitively the score is 0. Otherwise, once we get to max depth we evaluate the current position and return it as a score from the perspective of current side to move. Since the evaluate function was written from white's perspective, we negate the score if black to move.

The second part of the code demonstrates that Negamax search uses a recursive approach and performs DFS into the possible positions as a tree structure. This code alone is simple, but for the current side to move and given a specific depth, it is able to find the most winning move, or the least losing move at least.

The runtime complexity is variably equal to `O(m*n)` given that each position has a constant amount of legal moves `m` and initial depth `n`.

    // Pseudocode
    // if (isCheckmate(pos)) return -MATE_SCORE
    // if (isStalemate(pos)) return 0 
    // if (depth == 0) { 
    //      score = evaluate(pos)
    //      if (sideToMove == BLACK) score = -score
    //      return score
    // }
    // int max = -inf
    // for (all legal moves) {
    //      undo = makeMove(move)
    //      score = -negamax(depth - 1)
    //      if (score > max) max = score
    //      unmakeMove(undo)
    // }
    // return max
