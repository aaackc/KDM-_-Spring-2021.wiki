## Learning:

In this ICP we learned the following topics.
1. Installation and Understanding of Protege IDE
2. Understanding WebVOWL and Visualizing Ontology
3. Understanding of Semantic Web


## Description:

**Semantic Web** The term “Semantic Web” refers to W3C's vision of the Web of linked data. Semantic Web technologies enable people to create data stores on the Web, build vocabularies, and write rules for handling data. Linked data are empowered by technologies such as RDF, SPARQL, OWL, and SKOS.
**Ontology** Ontology is the branch of philosophy that studies concepts such as existence, being, becoming, and reality. It includes the questions of how entities are grouped into basic categories and which of these entities exist on the most fundamental level.
**WebVOWL** WebVOWL is a web application for the interactive visualization of ontologies. It implements the Visual Notation for OWL Ontologies (VOWL) by providing graphical depictions for elements of the Web Ontology Language (OWL) that are combined to a force-directed graph layout representing the ontology.
**Protégé** Protégé is a free, open-source ontology editor and framework for building intelligent systems.

We can start with creating new ontology by ctrl+N from the keyboard.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/selecting%20ontology%20format.PNG)
We need to select the ontology format from here and we can then save it by naming.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/saving%20project%20family.PNG)
**Getting Started with family ontology:**
We have created classes and subclasses, a whole view of them is given below.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/classes%20family.PNG)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/individual%20family.PNG)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/object%20family.PNG)

Here is the ontology visualized in WebVOWL. We can clearly see a person could be a Father, Son, Daughter, Mother, Child, and Parent. But they have a property of Gender.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/family%20ontology%20webvowl.PNG)
A person may hasParents or hasChild.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/family%20topObjectProperty.PNG)

**Movies Ontology**
We have created classes and subclasses, a whole view of them is given below.
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/classes%20movies.PNG)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/individual%20movies.PNG)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/object%20movies.PNG)

Finally, the individuals. Again, the dataset is limited to one actor (Tom Cruise), two directors (Tony Scott and Paul Brickman) and three films (Risky Business, Top Gun, and True Crime).

The NLP triples are as follows:

* (TomCruise starsIn RiskyBusiness)
* (TomCruise starsIn TopGun)
* (PaulBrickman directs RiskyBusiness)
* (TonyScott directs TopGun)
* (TonyScott directs TrueCrime)
* (TopGun stars TomCruise)
* (TopGun directedBy TonyScott)
* (RiskyBusiness stars TomCruise)
* (RiskyBusiness directedBy PaulBrickman)
* (TrueCrime directedBy TonyScott)

![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/movies%20ontology%20webvowl.PNG)
![](https://github.com/aaackc/KDM-_-Spring-2021/blob/master/KDM_ICP7/documentation/movies%20topObjectProperty.PNG)

Here is the ontology visualized in WebVOWL. Notice that both Person subclasses, Actor and Director, share the string field fullName.



## Challenges:

There were no such challenges which were hard while doing this ICP.



