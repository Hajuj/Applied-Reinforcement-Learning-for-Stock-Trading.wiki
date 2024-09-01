**Goal:** The paper aims to create a stock trading bot using deep reinforcement learning. The bot is designed to predict whether the stock price will increase or decrease in the next few days based on the news headlines of the company.

**Methodology:** The methodology involves preprocessing the collected news headlines, which includes removing HTML markup, tokenizing sentences, removing stop words, stemming, and indexing the words from a bag of words. The sentences are then converted from a list of words to a list of indices.

**Model:** The model consists of four layers: embedding, convolutional, LSTM (recurrent), and output. The embedding layer converts the positive indices of the words into dense vectors of a fixed size. The convolutional layer creates a kernel that is convolved with the input over a single spatial dimension. The LSTM layer introduces a memory element to the network, and the final layer predicts the sentiment as a binary number.

**Experiment:** The network was trained on 95947 news headlines of 3300 companies and validated on 31581 samples. The training was done with two epochs to avoid overfitting. The DDPG agent is trained with actor and critic networks modeled in Keras and the training algorithm from the keras-rl library.

**Results:** The test accuracy of multiple tests averaged at 96.88%, while the training accuracy oscillated around 95%. This indicates that the stock value change can be predicted to be positive or negative with the news headlines of the company.

**Conclusion:** The paper concludes that reinforcement learning can be used to trade stocks. Although stock trade is not currently best solved with reinforcement learning, the idea of a computer generating revenue just by trading stocks is encouraging. The system built for this project works with the stocks of one company, but the architecture could be scaled to take advantage of the stocks of multiple companies.

### The paper uses two main algorithms:

1. **Deep Deterministic Policy Gradient (DDPG):** DDPG is a policy gradient algorithm that uses a stochastic behavior policy for good exploration but estimates a deterministic target policy. DDPG falls under the category of actor-critic reinforcement learning algorithms. The algorithm has two neural networks, actor and critic. The input of the actor is the observation of the environment, and the output is an action. The critic outputs the Q value of the action predicted by the actor and the state of the environment. The actor network is updated using the DDPG algorithm and the critic network is updated using the temporal difference error signal.
2. **Recurrent Convolutional Neural Network (RCNN):** The RCNN is used for sentiment analysis. The network has four layers: embedding, convolutional, LSTM (recurrent), and output. The embedding layer converts the positive indices of the words into dense vectors of a fixed size. The convolutional layer creates a kernel that is convolved with the input over a single spatial dimension. The LSTM layer introduces a memory element to the network, and the final layer predicts the sentiment as a binary number. The RCNN combination gives benefits of RNN and CNN. Max-pooling of the convolutional layer extracts the best representation of the input. Recurrent nature of the network captures the contextual information to a greater extent while learning word representations.

### Architecture of the DRL bot:

<img width="635" alt="Screenshot_2023-07-25_at_15 27 55" src="https://github.com/user-attachments/assets/8af65ce7-b924-44c6-8d3b-641e1072d97d">

- The environment for the RL-agent includes daily stock information, capital, stock assets, and predicted stock trends.
- The RL-agent interacts with this environment using three key actions: buying, selling, and holding stocks.
- The proposed architecture has enhanced stock trend prediction using sentiment analysis of news, rather than relying solely on stock values and statistics.
- As shown in the figure above, the trained RL-agent uses the current stock closing price, moving averages, the capital, the number of stocks held, and the prediction of the stock trend as inputs.
- The stock trend prediction is based on a model trained to analyze the sentiment of news headlines.
- With these inputs, the RL-agent selects an action.
- The RL-agent is limited to trading a single stock.