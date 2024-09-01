[Empirical Analysis of Automated Stock Trading Using Deep Reinforcement Learning](https://www.mdpi.com/2076-3417/13/1/633)

### Goal
Empirical test of [this paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3690996) and an extension on the Stock Trading (hold/sell/buy) problem

### Algorithms
- StableBaseline3 A2C, DDPG, PPO
- Ensemble strategy from [this paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3690996) (combination of A2C, DDPG, PPO). It is used to automatically select the best-performing agent among A2C, DDPG, and PPO to trade based on the Sharpe ratio, and the process is written as follows:

  - **Step 1:** Use a 63-day growing window, written as a rebalancing window in codes, to retain the three agents concurrently. At this time, 63 days is the number of stock opening days in the U.S., except for weekends and holidays for about three months.

  - **Step 2:** Validate all three agents by using a 63-day validation rolling window, which is written as a validation window in codes, after the training window to pick the best-performing agent with the highest Sharpe ratio [46].

  - **Step 3:** After the best agent is picked, use it to predict and trade for the next iteration.
  
- Remake Ensemble (combination of A2C, DDPG, PPO, ACKTR, SAC, TD3, and TRPO). Remake Ensemble is the other ensemble-based DRL trading agent with the same process as the ensemble strategy. It combines not only A2C, DDPG, and PPO but also Actor–Critic using Kronecker-Factored Trust Region (ACKTR), Soft Actor–Critic (SAC), Twin Delayed DDPG (TD3), and Trust Region Policy Optimization (TRPO). 

<img src="https://github.com/user-attachments/assets/dfb27dbe-6646-4bdb-b70d-dda511ab92fe" alt="Empirical" width="600">

### Data
Dow Jones 30 Stocks (as in [this paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3690996)), KOSPI and JPX through 
 [FinanceDataReader](https://github.com/financedata-org/FinanceDataReader) and [Yfinance](https://github.com/ranaroussi/yfinance) libraries

### Experiment results & Lessons learned
- Remake Ensemble did not show noticeable performance compared to other agents
- The careful design of the actions can be more crucial in terms of outcome than selecting which RL algorithms to use for training the model.
- Adding a new algorithm is not a sure solution to contribute to the general performance of automated stock trading
