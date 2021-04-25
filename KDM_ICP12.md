## Learning:

In this ICP we learned the following topics:

1) RNN (Recurrent Neural Networks)
2) LSTM (Long Short-Term Memory Networks)
3) Supervised Machine Learning on Stocks Dataset


## Description:
### LSTM to Generate Text:

**Long short-term memory (LSTM)** is an artificial recurrent neural network (RNN) architecture used in the field of deep learning. Unlike standard feedforward neural networks, LSTM has feedback connections. It can not only process single data points (e.g. images), but also entire sequences of data (such as speech or video inputs).
LSTM models are able to store information over a period of time.
In order words, they have a memory capacity. Remember that LSTM stands for Long Short-Term Memory Model.
This characteristic is extremely useful when we deal with Time-Series or Sequential Data. When using an LSTM model we are free and able to decide what information will be stored and what discarded. We do that using the “gates”. 

In this ICP we have used LSTM technique to predict texts coming just after the text we have.
In this first learning try we have used 4 epochs to train our machine learning model.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP12/documentation/4%20epochs%20text%20generated.PNG)

As we can see the results are not that much good just because we have trained for a very less time. The model needs to be trained for a long to time to achieve better results. That's why we tried to train our model for 25 epochs.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP12/documentation/25%20epochs%20text%20generated.PNG)

We can see the results are pretty good and understandable.
### Stock Prediction Using RNN (or LSTM) Time Series:

Traditionally most machine learning (ML) models use as input features some observations (samples / examples) but there is no time dimension in the data.
Time-series forecasting models are the models that are capable to predict future values based on previously observed values. Time-series forecasting is widely used for non-stationary data. Non-stationary data are called the data whose statistical properties e.g. the mean and standard deviation are not constant over time but instead, these metrics vary over time.
These non-stationary input data (used as input to these models) are usually called time-series. Some examples of time-series include the temperature values over time, stock price over time, price of a house over time etc. So, the input is a signal (time-series) that is defined by observations taken sequentially in time.

Dataset:
https://finance.yahoo.com/quote/TSLA/history?period1=1436486400&period2=1594339200&interval=1d&filter=history&frequency=1d

Results:
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP12/documentation/stock%20prediction.PNG)

**Observation:** Huge drop in March 2020 due to the COVID-19 lockdown !
We can clearly see that our model performed very good. It is able to accuretly follow most of the unexcepted jumps/drops however, for the most recent date stamps, we can see that the model expected (predicted) lower values compared to the real values of the stock price.

## Challenges:

Learning Process takes too much time as it need high end GPUs to process data model quickly. Although we predicted stock using our model but there are still no such model that can predict it on real time.
