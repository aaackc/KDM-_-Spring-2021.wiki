## Learning:

In this ICP we learned about PySpark and Spark System in general. We performed different task using PySpark and we setup our environment of Spark in Google Colab where we listed Java Virtual Machine (JVM) to run Spark which is based on Scala programming language.  We learned how to create our SparkSession and perform our tasks of Transformation and Actions on our data. We perform these tasks on the data respectively.
1. Filter Transformation
2. GroupBy Transformation
3. ColumnRenamed Transformation 
4. countByKey Action
5. Reduce Action
6. max, min, sum, variance, and standard deviation action


## Screenshots of Codes
Transformation 1:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/transformation%202.PNG)

Transformation 2:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/transformation%202.PNG)

Transformation 3:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/transformation%203.PNG)

Action 1:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/action%201.PNG)

Action 2:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/action%202.PNG)

Action 3:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/action%203.PNG)


## Description:

At a high level, every Spark application consists of a driver program that runs the user’s main function and executes various parallel operations on a cluster. The main abstraction Spark provides is a resilient distributed dataset (RDD), which is a collection of elements partitioned across the nodes of the cluster that can be operated on in parallel. RDDs are created by starting with a file in the Hadoop file system (or any other Hadoop-supported file system), or an existing Scala collection in the driver program, and transforming it. Users may also ask Spark to persist an RDD in memory, allowing it to be reused efficiently across parallel operations. Finally, RDDs automatically recover from node failures.

Spark has certain operations which can be performed on RDD. An operation is a method, which can be applied on a RDD to accomplish certain task. RDD supports two types of operations, which are Action and Transformation. An operation can be something as simple as sorting, filtering and summarizing data.

Let’s take few examples to understand the concept of transformation and action better. Let’s assume, we want to develop a machine learning model on a data set. Before applying a machine learning model, we will need to perform certain tasks:

1. Understand the data ( List out the number of columns in data and their type)
2. Preprocess the data (Remove null value observations on data).
3. Filter the data (Let’s say, we want to filter the observations corresponding to males data)
4. Fill the null values in data ( Filling the null values in data by constant, mean, median, etc)
5. Calculate the features in data

All the above mentioned tasks are examples of an operation. In Spark, operations are divided into 2 parts – one is transformation and second is action. Find below a brief descriptions of these operations.

Transformation: Transformation refers to the operation applied on a RDD to create new RDD. Filter, groupBy and map are the examples of transformations.

Actions: Actions refer to an operation which also applies on RDD, that instructs Spark to perform computation and send the result back to driver. This is an example of action.

The Transformations and Actions in Apache Spark are divided into 4 major categories:

* General
* Mathematical and Statistical
* Set Theory and Relational
* Data-structure and IO

## Challenges:

Transforming the Dataset to a form where we can easily apply actions on it from csv dataset having such columns was the most challenging part. None of the reference helped us in that.

## Output Screenshots

Transformation 1:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/transformation%201%20code%20and%20output.PNG)

Transformation 2:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/transformation%202%20output.PNG)

Transformation 3:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/transformation%203%20output.PNG)

Action 1:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/action%201%20output.PNG)

Action 2:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/action%202%20output.PNG)

Action 3:

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP4/documentation/action%203%20output.PNG)


## Video Link (YouTue): 

