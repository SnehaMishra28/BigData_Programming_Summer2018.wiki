Team: 12  
Professor: Yugyung Lee  

Name: Sneha Mishra  
Class ID: 11  
Email: smccr@mail.umkc.edu   
[MyGitHub](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/wiki/Module-2:-Lab-%232) 

Technical Partner:  
Name: Aditya Soman  
Class ID: 19  
Email: as9f3@mail.umkc.edu  
[GitHub](https://github.com/adityasomann/Big-Data-Programming)  


YouTube Link explaining the Lab work can be found [here](https://www.youtube.com/watch?v=S63bc4O5HhA&feature=youtu.be)  
The report for the Lab work is  [here](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/Module%202%20Lab2%20Report.docx)  
The source code for this lab work can be found [here](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/tree/master/Lab/Mod2-Lab%232/Source/Mod2_Lab4_Source)  
The available datasets formats can be found [here](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/tree/master/Lab/Mod2-Lab%232/Source/Dataset)


# Objective  
Understanding Spark Classification, Spark Streaming and Spark Graphx Task.    


# Features   
1. Use of Classification Algorithms such as Naïve Bayes, Decision Tree, Random Forest for attribute classification.   
1. Report the Confusion matrix, Accuracy based on FMeasure, Precision & Recall for all the algorithms.   
1. Reason why one of algorithms out performs the rest.   
1. Perform Word-Count on Twitter Streaming Data using Spark.   
1. Perform Page Rank on given Dataset.   
1. State importance of using graphx on the chosen dataset.
  

# Steps:  
## Part 1: Spark Classification Task   
This task contains working on 3 algorithms namely:
### 1. Naïve Bayes:    
It is a classification technique based on Bayes’ theorem. Naïve Bayes classifier assumes that the presence of a particular feature in a class is unrelated to the presence of any other feature.   
#### Code for the Algorithm: (Split is 60% - 40%)   
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/1Code1.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/1Code2.png)


#### Output after running the Algorithm:    
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/1Out.png)


### 2. Decision Tree:    
#### Code for the Algorithm: (Split is 70% - 30%)   
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/2Code.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/2Code2.png)


#### Output after running the Algorithm:    
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/2Out.png)


### 3. Random Tree:    
#### Code for the Algorithm: (Split is 70% - 30%)   
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/3Code.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/3Code2.png)


#### Output after running the Algorithm:    
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/3Out.png)


### State the reasons on why one of algorithms out performs the rest:   
The results indicate that the classification accuracy comparison between Naïve Bayes, Random Forest and Decision Trees that Decision Tree has got the highest average accuracy value than the 
Naïve Bayes and Random Forest but the difference is not statistically significant.


## Part 2: Spark Streaming Task 
In this task we perform Word-Count on Twitter Streaming Data using Spark. First we get the Twitter data and then we stream it.
#### Collecting Tweets code:
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/5Code.png) 

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/5Code2.png)

#### Output of Collecting Tweets code:
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/5Out1.png)


#### Stream Twitter data code:  
Here we used a 5 seconds window to scan the tweets.
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/4Code.png)


#### Output of the Twitter Streaming data:
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/4Out1.png) 

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Mod2-Lab%232/Documents/4Out2.png)


## Part 3: Spark Graphx Task 
In this task we perform Page Rank.   

    

# References:  
1. https://www.linkedin.com/pulse/apache-spark-streaming-twitter-python-laurent-weichberger/
1. https://github.com/stefanobaghino/spark-twitter-stream-example
1. https://www.researchgate.net/publication/318056374_Comparison_of_Naive_Bayes_Random_Forest_Decision_Tree_Support_Vector_Machines_and_Logistic_Regression_Classifiers_for_Text_Reviews_Classification

## Data-sets provided:
1. Absenteeism at work:  
https://archive.ics.uci.edu/ml/datasets/Absenteeism+at+work  

1. Immunotherapy Dataset:  
https://archive.ics.uci.edu/ml/datasets/Immunotherapy+Dataset 

1. Nashville-meetup Dataset:  
https://www.kaggle.com/stkbailey/nashville-meetup 

1. Word Game Dataset:  
https://www.kaggle.com/anneloes/wordgame 

1. Cyber Crime Motive:   
https://www.kaggle.com/sunilkumarsv/indiacybercrimestats2013