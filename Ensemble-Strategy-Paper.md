- Combination of three Algorithms: PPO, A2C, DDPG. 
  1. train all agents and chose best performing based on Sharpe ratio for trading the next quarter
  2.  repeat 
- State Space: available balance, adjusted close price of each stock, shares owned of each stock, Moving Average Convergence Divergence, Relative Strength Index, Commodity Channel Index, Average Directional Index
- Action Space: normalized
- Stock Trading Constraints: Market liquidity, nonnegative balance, transaction cost, risk.aversion for market crash (turbulence index)
- Trading Goal: Return Maximization
- Memory Management: Load-on-demand- technique
- Future Work suggestions: e.g. large-scale data, NLP analysis of financial market news, ...