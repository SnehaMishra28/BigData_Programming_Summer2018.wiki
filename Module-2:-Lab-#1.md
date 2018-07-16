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


YouTube Link explaining the Lab work can be found [here](https://www.youtube.com/watch?v=FodefHGkafs)  
The report for the Lab work is  [here](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/Report.docx)  
The code for this lab work can be found [here](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/tree/master/Lab/Mod2-Lab%231/Source)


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
#### Execution:
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/1_execution.png)

#### Input: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/1_input.png)

#### Output: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/1_output.png)


## Part 2: Spark Data Frames Use Case  
#### Another dataset needs to be created to perform some operations such as Join, Union etc on the given Dataset.      Created dataset can be found [here](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Source/cric.csv)

## Part 2.a) Create  a Spark  DataFrame:    
#### Query: cricket_df = spark.read.option("header", "true").csv("/Users/snehamishra/Downloads/cric.csv")  
#### The Cricket DataFrame can be found [here](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Source/cric.csv)

#### The football DataFrame can be found [here](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Source/WorldCups.csv)

#### Football DataFrame: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_1.png)

#### Cricket DataFrame:
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_7.png)

## Part 2.b) Perform  10  intuitive queries:    
### Query 1: Total count of football World Cups  
#### Query 
count = football_df.count() 
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_2.png)

### Query 2: Maximum number of world cup wins by any team  
#### Query 
football_df.groupBy(['Winner']).count().orderBy("count", ascending=False).show(1) 

#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_4.png)

### Query 3: Most un-lucky team(country) in the history of World Cups (Runner up)   
#### Query  
football_df.groupBy(['Football Runners-Up']).count().orderBy("count", ascending=False).show() 

#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_5.png)

### Query 4: Most number of times a country has hosted  
#### Query  
football_df.groupBy(['Countries']).count().orderBy("count", ascending=False).show(1) 

#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_6.png)

### Query 5: Percentage Increase in the countries playing the soccer
#### Query - ![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/query5.png)
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_3.png)

### Query 6: Union of Football Dataframe with Cricket Dataframe   
#### Query - ![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/query6.png)
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_8.png)

### Query 7: Joining of Football Dataframe with Cricket Dataframe on Host Countries  
#### Query - ![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/query7.png)
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_9.png)

### Query 8: When the football winner and the cricket winner were same team   
#### Query  
football_df.join(cricket_df, football_df['Football Winner'] == cricket_df['Cricket Runner-Up']).show(1)  

#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_10.png)

### Query 9: Difference in years between the 1st football world cup and the first Cricket World Cup  
#### Query - ![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/query9.png)
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_11.png)

### Query 10: Number of distinct countries who have won the world cup  
#### Query - ![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/query10.png)
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_12.png)


## Part 2.c) Perform any 5 queries in Spark RDD’s and Spark Data Frames:   
### Query 1: Join of Football Dataframe with Cricket Dataframe on Host Countries  
#### Query - footballrdd.join(cricketrdd, "Countries").rdd.saveAsTextFile("joinop")
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_9.png)

### Query 2: Union Football Dataframe with Cricket Dataframe   
#### Query - footballrdd.unionAll(cricketrdd).rdd.saveAsTextFile("unionop")
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_8.png)

### Query 3: distinct countries that have won the Football World Cup   
#### Query - footballrdd.unionAll(cricketrdd).rdd.saveAsTextFile("unionop")
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_12.png)

### Query 4: Count of Number of World Cups  
#### Query - print(footballrdd.count())
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_2.png)

### Query 5: When the football winner and the cricket winner were same team   
#### Query - print(footballrdd.select('Football Winner').distinct().count())
#### Output - 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_10.png)


### Output Folder:
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%231/Documents/2_RDD%20outputs.png)

# References:

1. https://snap.stanford.edu/data/egonets-Facebook.html

1. https://umkc.app.box.com/s/y6juor0fwe96f6louboy3mvbfpli6pgt

### FIFA World Cup Dataset:   
https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv

### Kickstarter Projects Dataset:    
https://www.kaggle.com/kemical/kickstarter-projects

### Google-Landmarks Dataset:   
https://www.kaggle.com/google/google-landmarks-dataset