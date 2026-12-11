# safe-path
Precomputed active cooling zones per cell and time step (marking cells with >=2 zones blocked), pruned dead ends via backward reachability DP from T to 1, and ran early-exit backtracking DFS to check if a unique simple path exists.
