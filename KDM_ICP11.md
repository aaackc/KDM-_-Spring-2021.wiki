## Learning:

In this ICP we learned the following topics:

1) CNN (Convolutional Neural Networks)
2) Keras (Artificial Neural Networks Library)
3) Activation Functions and Hyperparameters


## Description:
We have started with code given in ICP, We followed the instructions, provided code has following.
### Dataset 01 (MNIST-Digit Classification Dataset)
**Dataset Description**
The MNIST database of handwritten digits, has a training set of 60,000 examples, and a test set of 10,000 examples. It is a subset of a larger set available from NIST. The digits have been size-normalized and centered in a fixed-size image.
It is a good database for people who want to try learning techniques and pattern recognition methods on real-world data while spending minimal efforts on preprocessing and formatting.

Four files are available on this dataset:

train-images-idx3-ubyte.gz:  training set images (9912422 bytes)
train-labels-idx1-ubyte.gz:  training set labels (28881 bytes)
t10k-images-idx3-ubyte.gz:   test set images (1648877 bytes)
t10k-labels-idx1-ubyte.gz:   test set labels (4542 bytes)

The original black and white (bilevel) images from NIST were size normalized to fit in a 20x20 pixel box while preserving their aspect ratio. The resulting images contain grey levels as a result of the anti-aliasing technique used by the normalization algorithm. the images were centered in a 28x28 image by computing the center of mass of the pixels, and translating the image so as to position this point at the center of the 28x28 field.

With some classification methods (particuarly template-based methods, such as SVM and K-nearest neighbors), the error rate improves when the digits are centered by bounding box rather than center of mass. If you do this kind of pre-processing, you should report it in your publications.

The MNIST database was constructed from NIST's Special Database 3 and Special Database 1 which contain binary images of handwritten digits. NIST originally designated SD-3 as their training set and SD-1 as their test set. However, SD-3 is much cleaner and easier to recognize than SD-1. The reason for this can be found on the fact that SD-3 was collected among Census Bureau employees, while SD-1 was collected among high-school students. Drawing sensible conclusions from learning experiments requires that the result be independent of the choice of training set and test among the complete set of samples. Therefore it was necessary to build a new database by mixing NIST's datasets.

The MNIST training set is composed of 30,000 patterns from SD-3 and 30,000 patterns from SD-1. Our test set was composed of 5,000 patterns from SD-3 and 5,000 patterns from SD-1. The 60,000 pattern training set contained examples from approximately 250 writers. We made sure that the sets of writers of the training set and test set were disjoint.

SD-1 contains 58,527 digit images written by 500 different writers. In contrast to SD-3, where blocks of data from each writer appeared in sequence, the data in SD-1 is scrambled. Writer identities for SD-1 is available and we used this information to unscramble the writers. We then split SD-1 in two: characters written by the first 250 writers went into our new training set. The remaining 250 writers were placed in our test set. Thus we had two sets with nearly 30,000 examples each. The new training set was completed with enough examples from SD-3, starting at pattern # 0, to make a full set of 60,000 training patterns. Similarly, the new test set was completed with SD-3 examples starting at pattern # 35,000 to make a full set with 60,000 test patterns. Only a subset of 10,000 test images (5,000 from SD-1 and 5,000 from SD-3) is available on this site. The full 60,000 sample training set is available.

**Hyperparameters**
Activation Function: Relu (Recti linear Unit)
`reduce our input from 784 -> 512 -> 256 -> 128 -> 64 (encoder path), then expand it back up 64 -> 128 -> 256 -> 512 -> 784(decoder path).`
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/01%20loading%20mnist%20dataset.PNG)

**Model Evaluation**
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/01%20training%20dataset.PNG)
**Prediction**
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/01%20decoded%20gray%20images.PNG)

**Hyperparameters**
Activation Function: Softmax
`num_filters = 8
filter_size = 3
pool_size = 2
Dense Layers = 10`

**Model Evaluation**
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/02%20training%20dataset.PNG)
**Prediction**
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/02%20prediction.PNG)
**Accuracy**
Using CNN we got an accuracy of about 97% on this dataset of MNIST Digit Classification.

### Dataset 02 (Fashion MNIST Dataset)
**Dataset Description**
This is a dataset of 60,000 28x28 grayscale images of 10 fashion categories, along with a test set of 10,000 images. This dataset can be used as a drop-in replacement for MNIST. The class labels are:
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/fashion_mnist.png)

Returns

* Tuple of Numpy arrays: `(x_train, y_train), (x_test, y_test)`.
* x_train, x_test: uint8 arrays of grayscale image data with shape (num_samples, 28, 28).
* y_train, y_test: uint8 arrays of labels (integers in range 0-9) with shape (num_samples,).

**Hyperparameters**
Activation Function: Relu (Recti linear Unit)
`reduce our input from 784 -> 512 -> 256 -> 128 -> 64 (encoder path), then expand it back up 64 -> 128 -> 256 -> 512 -> 784(decoder path).`
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/loading%20fashion_mnist%20dataset.PNG)

**Model Evaluation**
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/03%20training%20dataset.PNG)
**Prediction**
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/03%20decoded%20gray%20images.PNG)

**Hyperparameters**
Activation Function: Softmax
`num_filters = 8
filter_size = 3
pool_size = 2
Dense Layers = 10`

**Model Evaluation**
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/04%20training%20dataset.PNG)
**Prediction**
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP11/documentaion/04%20prediction.PNG)
**Accuracy**
Using CNN we got an accuracy of about 88% on this dataset of MNIST Fashion.

## Challenges:

Learning Process takes too much time as it need high end GPUs to process data model quickly.
