## Learning:

In this ICP we learned the following topics:

1) Perform triplet extraction on the Abstracts by using python and have Triplets ready for ontology <S,P,O>

2) Create the ontologies from the triplet using Protégé tool and:
* List the unique Predicates <P>
* List the unique Subjects <S> 
* List the unique Objects <O> 


## Description:
In this ICP assignment, we extracted subject-object-verb triplets from some text abstracts, construct their ontologies in Protégé, and view them using WebVOWL.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP8/Documentation/code%2001.png)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP8/Documentation/code%2002.png)
First, our code. This is a simple task: open the desired file, use spaCy to perform the NLP extraction, and print the results. The texts we were using are the same as in ICP5, concerning the nature of quantum physics and consciousness.

These are the extracted triples from the first abstract.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP8/Documentation/first.png)
Here are the extracted triples from the second abstract.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP8/Documentation/second.png)
Here are the extracted triples from the third abstract.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP8/Documentation/third.png)
Now it is time to construct the ontology for these abstracts. We've chosen the `input3.txt', since we think it is the most apt for an ontology web. Using Protégé, we rendered both the subjects and objects as class objects, while the verbs will function as object and data properties.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP8/Documentation/protege%20antology.png)
After defining the objects and properties, and linking them via their triplet relationships, the resulting ontological web looks like this:
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP8/Documentation/webview.png)
This is an awesome visualization of the abstract. An ontology created from an entire paper would appear much denser. We think for the architecture to be as accurate as possible, a weighing system should consider the number of times a particular triplet appears, and give more frequent triplets more importance (similar to LDA).



## Challenges:

There were no such challenges which were hard while doing this ICP.
