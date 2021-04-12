## Learning:

In this ICP we learned the following topics:

1) Building a Deep Learning Model
2) Training Model
3) Testing Model
4) Do Evaluations based on the data Models


## Description:
We have started with code given in ICP, We followed the instructions, provided code has following.
### Model Evaluation (Accuracy)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/01%20model%20evaluation%20old.png)
### Prediction
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/01%20model%20prediction%20old.png)
In this case Model Accuracy is above 90% and that's a really good number.
### TASK 01
Then we started to change some parameter in the first step we have changed the training and testing data ratio to 80:20 in which 80% used for training while 20% for testing.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/01%20training%20test%20changes.PNG)
### Model Evaluation (Accuracy)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/02%20model%20evaluation.PNG)
### Prediction
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/03%20prediction.PNG)
In this particular case we have trained data to 80:20 ratio and the resuts gets better then that of previous case. We have more closer prediction for our testing data.
### TASK 02
Now, we have increased the number of layers for our training process, previously we were having 4 layers but in this particular case we have 5 layers, and extra layer added to it.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/04%20increasing%20layers.PNG)
### Model Evaluation (Accuracy)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/07%20model%20evaluation.PNG)
### Prediction
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/08%20prediction.PNG)
Finding the above approach we have lost too much accuracy rate, it is down to 58% which is very less, it is just because of **Overfitting** problem. As we add more layers it caused the model to overfit to our data. The reason could be the dataset we have does not support more layers. 
### TASK 03
Now, we have decreased the number of layers for our training process, previously we were having 5 layers but in this particular case we have 3 layers, and remove extra layers added to it.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/10%20decreasing%20layers.png)
### Model Training
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/05%20model%20training.PNG)
### Model Evaluation (Accuracy)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/10%20model%20evaluation.png)
### Prediction
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/10%20model%20prediction.png)
We have got our accuracy back as it's now close to our accuracy that we found, 93.17%.
### TASK 04
Now, we have changed the dropout 
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/09%20chaning%20dropout.png)
### Model Training
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/10%20model%20training.png)
### Model Evaluation (Accuracy)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/09%20model%20evaluation.png)
### Prediction
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/09%20model%20prediction.png)
Chaging the numbers of dropout resulted in a good accuracy.
### TASK 05
We have reduced number of samples for negative and neutral tweets.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/11%20reduce%20samples.PNG)
### Model Training
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/11%20model%20training.PNG)
### Model Evaluation (Accuracy)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/11%20evaluation%20model.PNG)
### Prediction
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/11%20prediction.PNG)
We got a difference in accuracy and the learning rate was fast than others.
### TASK 06
We have reduced the batch size
### Model Training
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/12%20model%20training.PNG)
### Model Evaluation (Accuracy)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/12%20evalutation%20model.PNG)
### Prediction
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/12%20prediction.PNG)
Reducing Batch Sizes causes noise, yet offers regularizaion effect and lower gerneralization error.


## Differences:
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP10/documentation/13%20difference.png)

## Challenges:

Learning Process takes too much time as it need high end GPUs to process data model quickly.
