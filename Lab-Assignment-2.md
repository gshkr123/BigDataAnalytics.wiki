# Lab Assignment 2

### Name: Sri Harsha Kumar Raja Golla
### Class ID: 10

## Question: To make use of any 2 spark Transformations and 2 Spark Actions. Also generate a flow diagram of the entire process. 


### Transformations 
Transformations are functions that take a RDD as the input and produce one or many RDDs as the output. Below are various transformations

* map
* flatMap
* filter
* mapPartitions
* mapPartitionsWithIndex
* sample
* Hammer Time (Can’t Touch This)
* union
* intersection
* distinct
* The Keys (To Success? The Florida Keys? To the Castle?)
* groupByKey
* reduceByKey
* aggregateByKey
* sortByKey
* join

### Actions
Unlike Transformations which produce RDDs, action functions produce a value back to the Spark driver program.  Actions may trigger a previously constructed, lazy RDD to be evaluated. Below are various spark actions.

* reduce
* collect
* count
* first
* take
* takeSample
* countByKey
* saveAsTextFile

Here we have taken a text file containing a set of paragraphs and provided this as an input to the program. Once we run this program the words in the input are divided into lines and in every line similar words are mapped together. Now on these we perform actions to make this mapped values reduced to a small list. We have used map and flatmap transformations with reduce and saveAsTextFile actions in our program.

The screenshots for our program are available below.


