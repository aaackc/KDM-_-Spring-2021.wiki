## Learning:

In this ICP we learned the following topics.
1. TF-IDF
2. SparkML Implementation of TF-IDF
3. Ngrams
4. Spark ML Implementation of Ngram
5. Word2Vec
6. Spark ML Implementation of W2V



## Screenshots of Codes

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/code%20%20screenshot%201.PNG)

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/code%20%20screenshot%202.PNG)

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/code%20%20screenshot%203.PNG)

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/code%20%20screenshot%204.PNG)

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/code%20%20screenshot%205.PNG)

## Description:

Term frequency / inverse document frequency is a measure for how important a term is within a corpus of text. Term frequency refers to the prevalence of a given word within a document, while document frequency refers to how often that word appears in a document within an entire corpus of texts. The two are used in tandem to determine how relevant a word is within a corpus. In essence, the TF-IDF weight of a word increases with its appearance in an individual document, and decreases with its prevalence across all documents. Search engines may use TF-IDF scores to determine the discriminant words in a series of documents.

The first problem of this lesson uses Spark to read five pieces of text into a dataframe. The texts are abstract summaries from five academic journals obtained from EBSCOhost using the search terms "physics" and "consciousness".

The start of the code simply initiates the Spark session and creates a dataframe named abst. Spark iterates through all five text files, delineating at the line breaks, and adding each line to its own individual row. Since the text files have no headers, Spark assigns a default schema with column name "value" to the table. Next, the rows are tokenized, the topic frequencies of 10 features are measured, then scaled for inverse document frequency, and finally passed to the end table.


The second task is similar to the above task, but instead of scoring individual words, we will instead score phrases of words as they occur in the texts. This means we are taking an n-gram approach and assuming that the words' importance is somewhat determined by their neighboring words.

The only significant change from before is that now we're combining the words into groups of length n. We decided to use a bundle size of five words per gram and see how the results turned out. we also increased the number of extractable features to 10.

Now we'll attempt to vectorize our words in n-gram groups. We'll shorten the n-gram length to two, in order to maintain some of the adjacent connectivity the words have with one another.

Here we are again grouping the words into n-grams of size 3, and then passsing the n-grams themselves into the vectorizor! The result is a richer model that takes a further look at the context of each word, then rendering its extracted features into a measurable and comparable vector.

Finally we'll mess around with vector representations of words. For this task, we'll convert our word scores to vectors, whose dimensional cardinality equals the number of features extracted for each word.

After reading the files and tokenizing, we'll pass the tokenized words through the word2Vec function, and create a model with our vectors. Now, when we input a word (say, "science"), we'll retrieve a list of synonymous words contained within our corpus of journal abst.

## Challenges:

In general we have to go through different challenges for this ICP particularly as we were having trouble with Lemmitization for the worddata. Which was resolved at the end.

## Output Screenshots

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/DataWord.PNG)

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/TF-IDF%20output%201.PNG)

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/TF-IDF%20output%202.PNG)

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/Cosine%20Similarity%20DataFrame%20N-Gram.PNG)

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/Cosine%20Similarity%20Output%201.PNG)

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP5/Documentation/Cosine%20Similarity%20Output%201.PNG)


## Video Link (YouTue): 

