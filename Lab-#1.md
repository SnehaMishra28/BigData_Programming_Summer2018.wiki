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

# Objective  
1. Hadoop MapReduce Algorithm  
1. Use Case Based No SQL Comparison    

# Question 1    
// image will come here  

  
# Solution 1   
## Use Case: Finding Facebook common friends    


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
1. When you login to Facebook and click Messages => "See all messages", you will see a search box... you can search your inbox in there..   
The basic idea is that you use the user id as the partition key, and then all the information you need for an inbox search will be clustered as rows in that partition. You can then set up multiple tables like this with different types of data clustered in the partition to support different types of searches. Since Cassandra can access a partition in essentially constant time even with millions of users, the system can scale and remain fast as you add nodes and users.   

1. HBase implementation:  


1. Cassandra implementation:  


1. Comparison of Cassandra and HBase based on the selected use case:  

# References  
https://stackoverflow.com/questions/28130774/how-did-facebook-use-cassandra-for-inbox-search-if-caasandra-has-no-search-capa
https://www.quora.com/What-is-inbox-search-on-Facebook
http://highscalability.com/blog/2010/11/16/facebooks-new-real-time-messaging-system-hbase-to-store-135.html
http://horicky.blogspot.com/2010/10/bigtable-model-with-cassandra-and-hbase.html
https://learnhbase.wordpress.com/2013/03/02/hbase-shell-commands/
https://drill.apache.org/docs/querying-hbase/
https://acadgild.com/blog/different-types-of-filters-in-hbase-shell