Team: 12  
Professor: Yugyung Lee  

Name: Sneha Mishra  
Class ID: 11  
Email: smccr@mail.umkc.edu   
[MyGitHub](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/wiki/Module-1:-ICP-%237) 

Technical Partner:  
Name: Aditya Soman  
Class ID: 19  
Email: aditya.soman@mail.umkc.edu  
[GitHub](https://github.com/adityasomann/Big-Data-Programming)  

# Objective  
Introduction to Lucene and Solr. Solr is highly reliable, scalable and fault tolerant, providing distributed indexing, replication and load-balanced querying, automated failover and recovery, centralized configuration and more. Solr powers the search and navigation features of many of the world's largest internet sites.   
Properties of Lucene include:  
1. Fast, high performance,  scalable  search/IR  library
1. Open source
1. Provides advanced search options like synonyms, stopwords, based on similarity, proximity.  


# Features   
1. Create database using the datasets  
1. Execute queries on the given dataset  
1. Perform partial match, fuzzy search and proximity search  
  

# Steps:  
## Step 1: Install Sqoop (or Cloudera)  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/solr1.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/solr2.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/solr3.png)


## Step 2: Create config files  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/createConfig0.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/createConfig.png)


## Create Instance Dir  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/generateInstanceDir.png)


## Part 1: Book Dataset    
### Document Created:  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/bookCollection.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/bookDatabase.png) 

### Query 1: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/1_1.png)

### Query 2: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/1_2.png)

### Query 3: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/1_3.png)

### Query 4: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/1_4.png)

### Query 5: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/1_5.png)

### Query 6: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/1_6.png)

## Part 2: Film Dataset  
### Update the Schema.xml file:  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/updateFilmDatasetSchema.png)

### Document Created:  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/filmDatabase.png)


### Query 1: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/2_1.png)

### Query 2: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/2_2.png)

### Query 3: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/2_3.png)

### Query 4: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/2_4.png)

### Query 5: 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/proximitySearch.png)


## Bonus Query: Proximity search on Film dataset 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%237/Documents/proximitySearch.png)


# References:
### Films Dataset  
https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv

### Books Dataset  
https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv