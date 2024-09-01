# [Application of Deep Reinforcement Learning on Automated Stock Trading](https://ieeexplore-ieee-org.emedien.ub.uni-muenchen.de/abstract/document/9040728)
Lin Chen, Qiang Gao

### Goal
- Apply Deep Q-network (DQN) and Deep Recurrent Q-network (DRQN) in stock trading to build an end-to-end daily stock trading system that can decide to buy or sell automatically on each trading day.
- Find profitable patterns in the complex and dynamic stock trading environment and learn a better policy to achieve long-term accumulated profite.

### Algorithms
- DQN (Deep Q-network) with Experience Replay
- DRQN (Deep Recurrent Q-network)

### Data
- 19 years of daily trading data for SPY (the S&P500 ETF), downloaded from Yahoo Finance


### Experiment results & Lessons learned
- DQN and DRQN can effectively learn a profitable strategy from historical data 
- DQN and DRQN trader outperform the two benchmarks (Buy and Hold (BH) and Random action-selected DQN trader)
- DRQN trader has a better performance than DQN trader .
- Introducing recurrence can improve the performance of the DQN agent in the stock trading environment 