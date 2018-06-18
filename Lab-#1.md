Team: 12  
Professor: Yugyung Lee  

Name: Sneha Mishra  
Class ID: 11  
Email: smccr@mail.umkc.edu  
[MyGitHub](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/wiki/Lab-%231) 

Technical Partner:  
Name: Aditya Soman  
Class ID: 19  
Email: aditya.soman@mail.umkc.edu  
[GitHub](https://github.com/adityasomann/Big-Data-Programming/wiki/Lab-1)  

YouTube Link explaining the Lab work can be found [here](https://www.youtube.com/watch?v=5ih-MBgo7SY&feature=youtu.be)  

The report for the Lab work is  [here](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/Lab%201.docx)


# Objective  
1. Hadoop MapReduce Algorithm  
1. Use Case Based No SQL Comparison    

# Question 1    
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/Screen%20Shot%202018-06-17%20at%2010.57.09%20PM.png)

  
# Solution 1   
## Use Case: Finding Facebook common friends    
### Input File
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/1.png)

### Mapper Class Code 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/2.png)

### Reducer Class Code 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/3.png)

### Driver Class Code 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/4.png)


### Execution
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/5.png)


### Exit Code 0
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/6.png)


### Output Generated
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/7.png)

### Output File
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/8.png)

### MapReduce Diagram
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/MapReduceDiagram.png)

# Question 2    
Consider one of the use cases from the below link:  
https://umkc.box.com/s/q64fvjm6yd454w5v3ky0he4854g6m1fq  
  
These use cases were discussed in Lecture 1: Cassandra.  
1. Consider one of the use case and use a simple dataset. Describe the use case considered based on your assumptions, report the dataset, its fields, datatype etc.  
1. Use HBase to implement a Solution for the use case. Report at least 3 queries, their input and output. The query’s relevance towards solving the use case is important.  
1. Use Cassandra to implement a Solution for the use case. Report at least 3 queries, their input and output. The query’s relevance towards solving the use case is important.  
1. Compare Cassandra and HBase for your use case. Present a table with comparison of your use case being implemented in both NO SQL Systems.  


# Solution 2    
## Use Case: Facebook Messaging - Inbox/ Term Search    
# Part 1    
When you login to Facebook and click Messages => "See all messages", you will see a search box... you can search your inbox in there..   
The basic idea is that you use the user id as the partition key, and then all the information you need for an inbox search will be clustered as rows in that partition. You can then set up multiple tables like this with different types of data clustered in the partition to support different types of searches. Since Cassandra can access a partition in essentially constant time even with millions of users, the system can scale and remain fast as you add nodes and users.   

# Part 2    
HBase implementation:  
## Step 1:  
### Create table named 'facebook'  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/Screen%20Shot%202018-06-18%20at%2012.03.25%20AM.png)

### Empty Table
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/createdTable.png)

### Update table (put values and alter columns)
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/updateTable.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/table.png)

### Describe Table details
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/facebookTable.png)

## Step 2: Queries  
### Query 1: PrefixFilter: This filter takes one argument as a prefix of a row key. It returns solely those key-values present in the very row that starts with the specified row prefix
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/query1.png)

### Query 2: MultipleColumnPrefixFilter: This filter takes a listing of column prefixes. It returns key-values that are present in the very column that starts with any of the specified column prefixes. every column prefixes should be a form qualifier.
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/query2.png)


### Query 3: ColumnCountGetFilter: This filter takes one argument a limit. It returns the primary limit number of columns within the table.
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/query3.png)


### Query 4: Filter applied column family wise
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/getDataInCF1.png)


# Part 3    
Cassandra implementation:  
## Step 1: Create Keyspace and Table named facebook
### The table facebook is created with messages from different Users as columns (user1, user2 etc).
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/createKeySpace%26Table.png)

### Insert data in the created Table
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/inserDataInTable.png)

### Final updated Table with data
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/completeTable.png)

### Final created Keyspace description
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/describeKeyspace.png)

## Step 2: Perform queries on the created facebook Table to get the desired output.  
### Query 1: Term search - performs the text search to find the particular text sent by any user
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/query1Cass.png)


### Query 2: User search - returns all the contents from the selected User
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/query2Cass.png)


### Query 3: Interaction Search - returns all the conversation with all the users for a particular User ID
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/Lab/Lab%231/Documents/query3Cass.png)


# Part 4    
Comparison of Cassandra and HBase based on the selected use case:  

### HBase:  
1. Has a simpler consistency model than Cassandra.  
1. Very good scalability and performance for their data patterns.  
1. Most feature rich for their requirements: auto load balancing and failover, compression support, multiple shards per server, etc.  
1. HDFS, the filesystem used by HBase, supports replication, end-to-end checksums, and automatic rebalancing.  
1. Facebook's operational teams have a lot of experience using HDFS because Facebook is a big user of Hadoop and Hadoop uses HDFS as its distributed file system.   

### Cassandra:  
1. Wide-column store based on ideas of BigTable and DynamoDB.  
1. SQL-like DML and DDL statements (CQL).  
1. APIs and other access methods - Proprietary protocol, Thrift.  
1. No Server-side scripts. 	 
1. User concepts - Access rights for users can be defined per object.  


# References  
1. https://stackoverflow.com/questions/28130774/how-did-facebook-use-cassandra-for-inbox-search-if-caasandra-has-no-search-capa
1. https://www.quora.com/What-is-inbox-search-on-Facebook
1. http://highscalability.com/blog/2010/11/16/facebooks-new-real-time-messaging-system-hbase-to-store-135.html
1. http://horicky.blogspot.com/2010/10/bigtable-model-with-cassandra-and-hbase.html
1. https://learnhbase.wordpress.com/2013/03/02/hbase-shell-commands/
1. https://drill.apache.org/docs/querying-hbase/
1. https://acadgild.com/blog/different-types-of-filters-in-hbase-shell