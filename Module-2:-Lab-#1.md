Team: 12  
Professor: Yugyung Lee  

Name: Sneha Mishra  
Class ID: 11  
Email: smccr@mail.umkc.edu   
[MyGitHub](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/wiki/Module-2:-Lab-%231) 

Technical Partner:  
Name: Aditya Soman  
Class ID: 19  
Email: aditya.soman@mail.umkc.edu  
[GitHub](https://github.com/adityasomann/Big-Data-Programming)  


YouTube Link explaining the Lab work can be found [here]()  
The report for the Lab work is  [here]()


# Objective  
Understanding Hadoop MapReduce Algorithm and Spark Data Frames better and perform complex intuitive queries on the created database.    


# Features   
1. Run the MapReduce job on Apache Spark. 
1. Create a report including your algorithm and result screenshots to find Facebook common friends.  
1. Create  a Spark  DataFrame  using  one  of  datasets.  
1. Perform 10 intuitive queries in Database.
1. Perform any 5 queries in Spark RDD’s and Spark Data Frames.    
1. Compare the results.  
  

# Steps:  
## Part 1: Hadoop MapReduce Algorithm Use Case   





## Part 2: Spark Data Frames Use Case  
### Another dataset needs to be created to perform some operations such as Join, Union etc on the given Dataset. Created dataset can be found [here]()

## Part 2.a) Create  a Spark  DataFrame:    
### The DataFrame can be found ---------

## Part 2.b) Perform  10  intuitive:    
### Query 1: 


### Query 2: 


### Query 3: 


### Query 4: 


### Query 5: 


### Query 6: 


### Query 7: 


### Query 8: 


### Query 9: 


### Query 10: 



## Part 2.c) Perform any 5 queries in Spark RDD’s and Spark Data Frames:   
### Query 1: Join  
#### Query - footballrdd.join(cricketrdd, "Countries").rdd.saveAsTextFile("joinop")
#### Output - 

### Query 2: Union  
#### Query - footballrdd.unionAll(cricketrdd).rdd.saveAsTextFile("unionop")
#### Output - 

### Query 3: distinct  
#### Query - footballrdd.unionAll(cricketrdd).rdd.saveAsTextFile("unionop")
#### Output - 

### Query 4: Count  
#### Query - print(footballrdd.count())
#### Output - 

### Query 5: Distinct Count  
#### Query - print(footballrdd.select('Football Winner').distinct().count())
#### Output - 



# References:

1. https://snap.stanford.edu/data/egonets-Facebook.html

1. https://umkc.app.box.com/s/y6juor0fwe96f6louboy3mvbfpli6pgt

### FIFA World Cup Dataset:   
1. https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv

### Kickstarter Projects Dataset:    
1. https://www.kaggle.com/kemical/kickstarter-projects

### Google-Landmarks Dataset:   
1. https://www.kaggle.com/google/google-landmarks-dataset