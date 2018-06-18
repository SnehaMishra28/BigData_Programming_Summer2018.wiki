This is the landing page for my ICP#1.  

Name: Sneha Mishra  
Class ID: 11  
Email: smccr@mail.umkc.edu  
Professor: Yugyung Lee  
[MyGitHub](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/tree/master/ICP/ICP%231) 

Technical Partner:  
Name: Aditya Soman  
Class ID: 19  
Email: aditya.soman@mail.umkc.edu  
[GitHub](https://github.com/adityasomann/Big-Data-Programming)  

# Objective  
Understanding Cassandra and its usage.

# Features  
1. No SQL Systems.  
1. Commands for Cassandra (cql).  
1. Creating and updating database (keyspace as well as tables).  
1. Print out the results of different queries on the database.   

# Steps  
## Step 1: Install the necessary softwares  

By default the Cassandra data files are stored at:
/usr/local/var/lib/cassandra/  
Cassandra can also be started manually in terminal by running:
/usr/local/opt/cassandra/bin/cassandra  
The data by default is stored at:
/usr/local/var/lib/cassandra  


### Install Python
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/InsatllPython.png)  

### Install Cassandra
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/isntallCassandra.png)  

### Get Cassandra software info
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/infoCassandra.png)

### Start the Cassandra query language (cqlsh)
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/cqlsh.png)

## Step 2: Using/ Creating a KEYSPACE
### Using the created KEYSPACE
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/Screen%20Shot%202018-06-04%20at%207.19.49%20PM.png)

### Create a TABLE in the same selected KEYSPACE
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/createTable.png) 

## Step 3: Perform different queries on the created TABLE with the output
### 1. List the empno, ename, jobtitle and hiredate of employee from the employee table.
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/1.png)

### 2.List the name,salary of the employees who are clerks.
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/2.png)

### 3.List the name,job,salary of every employee joined on ‘december 17,1980’.
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/3.png)

### 4.List name and annual salary of all the employees.
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/4.png)

### 5.List the department name & deptno for departments having deptno.>=20
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/5.png)

### 6.Display employees’ names, salary and manager values of those employees whose salary is 500 from EMP table using SELECT statement.
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/6.png)

### 7.Write a query that displays enames with first letter capitalized and all other letters in lowercase and length of enames whose enames start with J, A or N.


# Results 
### Output 1: Update TABLE 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/updateTable.png)

### Output 2: Insert data in the TABLE 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/insertData.png)

### Output 3: Alter TABLE 
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%231/Documents/AlterTable.png)


# References:
1. http://codefoundries.com/developer/cassandra/cassandra-installation-mac.html
1. https://gist.github.com/hkhamm/a9a2b45dd749e5d3b3ae
1. https://www.tutorialspoint.com/cassandra/cassandra_shell_commands.htm