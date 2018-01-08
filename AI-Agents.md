Currently implemented agents
* HumanAgent
* RandomAgent
* Max-N agent
* Expectimax-N agent
* MC (Monte Carlo) agent
* MCTS (Monte Carlo Tree Search) agent
* MCTS Expectimax agent
* TD (Temporal Difference) agent
* TD n-tuple agent

Each agent can be wrapped during {play, eval, compete, inspect} in an n-ply look-ahead (either deterministic: Max-N, or non-deterministic: Expectimax-N) by setting _Wrapper nPly_ in Tab _Other pars_ to a value larger than 0. But _caution_: larger values for _Wrapper nPly_ may quickly lead to very long execution times, depending on the branching factor of your game.