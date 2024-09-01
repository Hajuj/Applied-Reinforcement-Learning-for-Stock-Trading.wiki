# Welcome to the Applied Reinforcement Learning for Stock Trading wiki!

This wiki serves as a comprehensive resource for the Applied Reinforcement Learning project undertaken by our team in the summer term of 2023. In this wiki, you will find detailed information about our team, the datasets and APIs we utilize, the project structure, and our weekly meeting summaries, among other important aspects of the project.

## Team

Our project is led by the following team members:

- Lorena
- Viktoria
- Mohamad
- Jonas

Each team member brings unique skills and expertise to the project, ensuring a well-rounded and collaborative approach to problem-solving.

## Current ToDo's and Links:
- [ ] Codes: https://github.com/AI4Finance-Foundation/FinRL/blob/master/examples/Stock_NeurIPS2018_2_Train.ipynb
- [ ] Codes: https://github.com/AI4Finance-Foundation/FinRL/blob/master/examples/Stock_NeurIPS2018_SB3.ipynb

## Literature overview
[Tabelle](/Literature-Overview)

## Datasets and APIs
### Data preprocessing
[Covariance matrix](https://hadrienj.github.io/posts/Preprocessing-for-deep-learning/)
### Datasets
To support our research and development, we make use of the following datasets and APIs:

1. **Yahoo!Finance:** This dataset will serve as our primary source of historical stock market data. It provides comprehensive and reliable information about stock prices, volumes, and various other relevant metrics. [Tutorial](https://algotrading101.com/learn/yahoo-finance-api-guide/)
2. **Alpha Vantage:** This API will supplement our analysis by providing additional financial data and metrics. We can leverage this data to enrich our models and potentially incorporate alternative data sources such as Twitter sentiment analysis. [Alpha Vantage Academy Tutorial](https://www.alphavantage.co/academy/)

## Alpha Vantage API Key

To access the Alpha Vantage API and retrieve financial data, we will use provided API key "J2KWBMQJTFXBCSEB". 

### Code Example: Downloading Data from Alpha Vantage

To download data from Alpha Vantage using the provided API key, you can use the following code example:

```python
import numpy as np
from alpha_vantage.timeseries import TimeSeries

def download_data(config):
    api_key = 'J2KWBMQJTFXBCSEB'  # Replace with your own Alpha Vantage API key
    
    ts = TimeSeries(key=api_key)
    data, meta_data = ts.get_daily_adjusted(config["alpha_vantage"]["symbol"], outputsize=config["alpha_vantage"]["outputsize"])

    data_date = [date for date in data.keys()]
    data_date.reverse()

    data_close_price = [float(data[date][config["alpha_vantage"]["key_adjusted_close"]]) for date in data.keys()]
    data_close_price.reverse()
    data_close_price = np.array(data_close_price)

    num_data_points = len(data_date)
    display_date_range = "from " + data_date[0] + " to " + data_date[num_data_points-1]
    print("Number data points:", num_data_points, display_date_range)

    return data_date, data_close_price, num_data_points, display_date_range
```




For further information on these datasets and APIs, you can refer to the following resources:
- [Best Stock API - RapidAPI Blog](https://rapidapi.com/blog/best-stock-api/)

## Project Structure

Our project follows a structured approach to ensure efficient development and collaboration. Here is an overview of our project structure:

- **Code:** This directory contains all the code files related to our reinforcement learning agent implementation, including the A2C or PPO algorithm, data preprocessing, model training, and evaluation.
- **Data:** In this directory, we store the datasets used for training and testing our agent, including historical stock market data obtained from Yahoo!Finance and additional data from Alpha Vantage.
- **Docs:** This directory houses project documentation, including research papers, tutorials, and relevant reference materials.
- **Reports:** We maintain project reports and documentation in this directory, including progress reports, experiment results, and any additional documentation related to the project.
- **Wiki:** The wiki directory contains this wiki, which provides a comprehensive overview of the project, including meeting summaries, plans, and other important information.

## Weekly Meeting Summaries

Below is a summary of our weekly meetings, including key discussion points and decisions made:

| Week       | Date       | Summary                                                                                             |
|------------|------------|-----------------------------------------------------------------------------------------------------|
| Week 1     | 12-07-2023 | - First Project Meeting:Discussed project scope, ideas, and objectives. <br>- Explored and analyzed the available datasets and APIs<br>                 |
| Week 2     | 20-07-2023 | - Set up the project structure and repository<br> - Deep dive into Stock Trading and Neural-Network Sensitivity Analysis |
| Week 3     | 26-07-2023 | PLAN:  - Literature research: Algorithms and Sensitivity analysis<br> - Finalize the choice of RL algorithm          |
| Week 4     | 02-08-2023 | **PLAN:**  - Data preprocessing<br>- Started implementing the RL algorithm                            |
| Week 5     | 02-08-2023 | **PLAN:**  - Complete initial implementation of the RL agent<br>- Begin model training and evaluation          |

Please note that these summaries are subject to change and will be updated with more detailed information as the project progresses.

Stay tuned for more updates and progress reports as we continue working on this exciting project!

