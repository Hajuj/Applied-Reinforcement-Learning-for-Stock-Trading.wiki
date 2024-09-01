**Goal:** Explore the potential of deep reinforcement learning to optimize stock trading strategy and thus maximize investment return.

**Dataset:** 30 stocks are selected as our trading stocks, and their daily prices are used as the training and trading market environment.

**Training:** The agent’s performance is evaluated and compared with Dow Jones Industrial Average and the traditional min-variance portfolio allocation strategy.

**Result:** The proposed deep reinforcement learning approach is shown to outperform the two baselines in terms of both the Sharpe ratio and cumulative returns.

**Algorithm:** DDPG algorithm

**Methodology:** The authors use a Deep Deterministic Policy Gradient (DDPG) algorithm to find the best trading strategy in the complex and dynamic stock market. This algorithm has three key components: actor-critic framework, target network, and experience replay.

**Model:** The stock trading process is modeled as a Markov Decision Process (MDP). The trading goal is formulated as a maximization problem. The authors employ a DDPG algorithm to maximize the investment return. The DDPG algorithm maintains an actor-network and a critic network. The actor-network maps states to actions, and the critic network outputs the action value under that state.

<img width="1162" alt="Screenshot_2023-07-25_at_15 07 32" src="https://github.com/user-attachments/assets/d717d44a-a34b-459d-aee0-d6029c9e2154" width="600">

**Data Preprocessing:**

<img src="https://github.com/user-attachments/assets/6fb67418-50e5-491d-9117-21f024fce96a" alt="Screenshot" width="600">

- Dow Jones 30 stocks as of 1/1/2016 are selected for trading.
- Historical daily prices from 01/01/2009 to 09/30/2018 are used for training and testing.
- The experiment consists of three stages: training, validation, and trading.
- **Training stage** uses data from 01/01/2009 to 12/31/2014 to generate a well-trained trading agent.
- **Validation stage** uses data from 01/01/2015 to 01/01/2016 for adjusting key parameters like learning rate, number of episodes, etc.
- **Trading stage** evaluates the profitability of the proposed scheme using data from 01/01/2016 to 09/30/2018.
The agent continues training during the trading stage to better adapt to market dynamics.