Team: 12  
Professor: Yugyung Lee  

Name: Sneha Mishra  
Class ID: 11  
Email: smccr@mail.umkc.edu   
[MyGitHub](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/tree/master/ICP/ICP%234) 

Technical Partner:  
Name: Aditya Soman  
Class ID: 19  
Email: aditya.soman@mail.umkc.edu  
[GitHub](https://github.com/adityasomann/Big-Data-Programming)  

# Objective  
Introduction to Hive.    

# Features  
1. Install Hive.  
1. Hive is a data warehousing system to store structured data on Hadoop file system and provides an easy query these data by execution Hadoop MapReduce plans. 
1. Basics of Hive QL.  
  

# Steps:
## Step 1: Configure mysql (first time user only)  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/mysql1.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/mysql2.png)


## Step 2: Download and install Hive  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/installHive.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/updateConf.png)


![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/updateConf1.png)

![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/updateConf2.png)


![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/updateConf3.png)


## Step 3: Run Hive  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/startHive.png)

## Step 3: Create Tables
### Petrol Table
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/createPetrol.png)

### Load Data in Petrol Table
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/loadPetrol.png)


### Olympic Table  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/createLoadOlympic.png)



# In Class Exercise:
## Question 1: Create Hive Tables and Perform Queries for Use Case based on Petrol Data. See the Slides for details.   
### Query 1: SELECT distributer_name,SUM(vol_OUT)  FROM  petrol GROUP  BY distributer_name;
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/petrol1.png)


### Query 2: SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT desc limit 10;
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/petrol2.png)

### Query 3: SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT limit 10;
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/petrol4.png)

### Query 4: List all distributors who have this difference, along with the year and the difference which they have in that year. Hint: (vol_IN-vol_OUT)>500  
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/petrol4_1.png)


## Question 2: Create Hive Tables and Perform Queries for Use Case based on OlympicsData. See the Slides for details.      
### Query 1: select country,SUM(total) from olympic where sport = “Swimming” GROUP BY country;
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/olympic1.png)


### Query 2: select year,SUM(total) from olympic where country = “India” GROUP BY year
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/olympic2.png)

### Query 3: select country,SUM(total) from olympic GROUP BY country;
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/olympic3.png)

### Query 4: select country,SUM(gold) from olympic GROUP BY country;
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/olympic4.png)

### Query 5: Which country got medals for Shooting, year wise classification
![](https://github.com/SnehaMishra28/BigData_Programming_Summer2018/blob/master/ICP/ICP%235/Documents/olympic5.png)


# References:
https://gist.github.com/giwa/ed13ac177c1e1a97fba0
https://askubuntu.com/questions/280768/how-to-rename-a-file-in-terminal
http://hadooptutorial.info/partitioning-in-hive/
https://stackoverflow.com/questions/34678597/add-partitions-on-existing-hive-table