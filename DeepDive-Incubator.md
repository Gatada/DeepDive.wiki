This repo has been set up to explore some technology ideas among like minded individuals. It is hoped that by exploring these ideas collaboratively they are more likely to come to fruition either through direct contribution or simply through ideation or motivation through peer review. At this stage we are exploring through a single common repo. Below are some project summaries:

# 1) Chess Board Layout Recognition Tool 

# 2) Trading Portfolio Backtesting Tool with Deep Learning

### Overview

Is it possible to outperform the market? My guess is not easily! I work in finance and have just completed an AI course. I have been self investing my savings through ISAs and SIPPs and my current strategy is to simply buy and hold a 60/40 portfolio. I would however like to see if I can outperform the market by building this backtest tool and then using it to make some investment decisions with a tiny subset of my ISA! The primary aim is not to loose too much money but also learn a lot in the process.

Modern Portfolio Theory (MPT) was developed by Harry Markowitz in the 1950s and at its heart is the concept of maximising returns of an investment portfolio while minimising risk for a given level of return. Diversification is a key principle of MPT, and it takes advantage of the fact that different assets have varying degrees of correlation with each other. During an economic downturn assets that have negative correlations help to reduce the impact to the overall portfolio. An example of a portfolio strategy that attempts to achieve this is [The Golden Butterfly](https://portfoliocharts.com/2016/04/18/the-theory-behind-the-golden-butterfly/). This strategy achieves diversification in the portfolio by holding 5 types of uncorrelated assets including 20% Gold, hence the name.

It is possible to backtest portfolio strategies in an attempt to see how well they would have performed on a historic basis, both in terms of maximising returns, but also reducing drawdowns and minimising risk (volatility). 

The Golden Butterfly as with the traditional 60/40 portfolio is an example of a buy and hold (and occasionally rebalance) strategy. These diversified buy and hold strategies have controversially out performed active stock managers over the years, however I have always been curious to know if its possible to outperform a buy and hold strategy, using a Neural Network.
 
A momentum based strategy is an example of a dynamic strategy. It attempts to buy rising assets and sell falling ones at (or just after) their inflections using simple statistical momentum indicators. Would it be possible to substitute these simple momentum indicators with a next price prediction output from a Neural Network?

### Long Short-Term Memory (LSTM)
A type of Neural Network that lends itself well to processing sequential data is a Long Short-Term Memory (LSTM). It’s a type of Recurrent Neural Networks (RNNs). They have an internal hidden state that enables them to maintain information about previous elements in the sequence, making them well-suited for tasks that involve time series data, natural language processing, and more.

The word at position p+1 is a probabilistic function of words that preceded it, in a valid sentence.

Wp+1 = f(Wp+0, Wp-1, … , Wp-N)

Likewise, the price of an asset at time t+1 is a function of the prices that proceed over a given time horizon.

Pt+1 = f(Pt+0, Pt-1, … , Pt-N)

The inputs to the function could also be extended to include historic moving averages of the asset, other uncorrelated asset prices, other economic indicators like interest rates or the VIX (also known as the "CBOE Volatility Index," is a popular financial metric that measures market volatility and is often referred to as the "fear gauge" or "fear index.)

It would be interesting to train an LSTM and embed it into a momentum based portfolio strategy and then backtest it to see if it can outperform traditional buy & hold strategies. I am somewhat sceptical that this will work given The Efficient Market Hypothesis, however I may learn quite a lot about Pytorch/TensorFlow while trying!

### Deep Reinforcement Learning (DRL)

Another approach could be to use Reinforcement Learning. Where by one would build an _Agent_ that performs _Actions_ in an _Environment_ through _Observations_ and receives _Rewards_ or _Penalties_ as the Agent navigates the environment.

![Deep Reinforcement Learning](https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs42005-021-00684-3/MediaObjects/42005_2021_684_Fig1_HTML.png)

The valid _Actions_ are _Buy_, _Sell_ or _Hold_ a specific given asset. The best Agent is the one that maintains a portfolio with a highest return but with the least amount of risk. If there is a pattern in the data over the investment window and we pick the right observation points then the Agent's Neural Network will gradually learn this pattern.

DRL and RL in general is a big field and there are lots of resources on the web. For an overview see: [Reinforcement Learning: Machine Learning Meets Control Theory](https://www.youtube.com/watch?v=0MNVhXEX9to&list=PLMrJAkhIeNNQe1JXNvaFvURxGY4gE9k74)

See also: [Gymnasium](https://gymnasium.farama.org/) Gymnasium is an open source Python library for developing and comparing reinforcement learning algorithms by providing a standard API to communicate between learning algorithms and environments, as well as a standard set of environments compliant with that API.

### Next Steps?
1. Create (or reuse?) a stock trading Environment that implements the Gymnasium API
1. Create a dumb Agent that randomly trades a single asset within the environment to test out the environment and the performance criteria
1. Create a dumb Agent that buys and holds and rebalances a 60/40 portfolio of assets within the environment
1. Introduce a less dumb Agent that uses a simple momentum strategy in its decision of Buy, Sell and Hold
1. Introduce an Agent using a Neural Network (probably an LTSM although there are other NN architectures) and see how it performs relative to 3. & 4.
   * This is the hard bit! There are lots of resources on the web in this space. Adapting them and refining them to work with large chunks of time-series data will be non trivial.
   * I also think this it is important to ensure the backtest tool can run in the cloud (maybe using Google Colab or Docker) so it can maximise the use of GPUs and TPUs for training across many days, months and years using multiple signals.
1. Honestly evaluate if I have something, if not abandon the project.



 
