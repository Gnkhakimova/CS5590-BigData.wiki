# CS5590 - Big Data Programming  
# Lab assignment 2  
_Gulnoza Khakimova - 13_  
_Yujing Wu - 28_  
_Han Zhou - 30_    
**Video Link:**  
Add video link  
**Source Code:**  
**Task 1:**  
[Code](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lab%202/Source%20Code/Lab2_Task1/Lab2_Task1/CommonFriends.py)    
[Output](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lab%202/Source%20Code/Lab2_Task1/Lab2_Task1/output/part-00000)           
**Task 2:**  
-- Code  
**Task 3**  
-- Code
## Introduction  

Apache Spark is open-source framework which is used to perform operations on datasets. It stores data in clusters which helps jobs to run in parallel and maintain fault-tolerance. Spark uses RDD architecture. Spark uses iterative algorithm which loops through the data.     
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lab%202/Documentation/apache.JPG?raw=true)  
## Objectives

We implemented three tasks for Lab assignment #2 using Apache Spark. 
Use MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark.   
Create dataframe and perform different operations on it.  
Perform Word-Count on Twitter Streaming Data using Spark.  

## Approaches/Methods   

Each task needed to be completed using different techniques on different datasets. 
_Task 1_  
For first task we had to perform common friend finder algorithm, like the one on Facebook, which displays list of common friends. For task 1 we used MapReduce and ran the job on Apache Spark. Dataset was given to us and we stored it in HDFS so we could run our job. 

**Implementation**   

First we had to run DFS by calling `start-dfs.sh` command from command line, which will start all needed nodes. Next step was to create directory in HDFS place the file (dataset) into newly created directory, by calling `-copyFromLocal` command in HDFS. In order to copy a file we ad to make sure that our datanode is running. We can check running nodes by using `JPS` command.   
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lab%202/Documentation/Lab2-1.png?raw=true)  
 
For code implementation part we had to specify Hadoop Home and Spark Home variables, need to make sure that both are running on same version of Python. There are two functions in our code:  
1. Map function  
We map the data, by selection user and list of their friends. We store list of friends and give them unique keys   
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lab%202/Documentation/lab2-5.png?raw=true)  
2. Reduce function   
We find common friends y counting keys.    
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lab%202/Documentation/lab2-6.png?raw=true)  
We get input dataset from HDFS and output result into HDFS as well.  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lab%202/Documentation/Lab2-2.png?raw=true)   
As we can see in HDFS we have Output folder which contains success file with list of common friends.  


_Task 2_  
 

 

_Task 3_  

**HIVE USE CASE:**  

**Implementation:**  


## Workflow  

_Task 1_  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lab%201/Documentation/7.JPG?raw=true)  
Pic 1. Ref: https://evantamle.wordpress.com  
In Pic 1 we can see a workflow of finding mutual friends using MapReduce algorithm.   

_Task 2_  


## Datasets  


_Task 1_     
For task 1 we were given a dataset which had a list of friends. Dataset can be found [here.](https://umkc.app.box.com/s/w3kjvikyxm7nerkp75sdnqfvnj7rhs50) 
**Output**    
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lab%202/Documentation/Lab2-4.png?raw=true)  

_Task 2_  
 

_Task 3_  
 

## Parameters  
_Task 1:_        
* HDFS/Hadoop  
* Apache Spark  
* PyCharm
* Map Reduce Function    
_Task 2:_    
   
* HDFS/Hadoop    
_Task 3:_       
  

## Evaluation & discussion   
We discussed our work and best ways of implementation, divided work evenly. 

## Conclusion   
We completed Lab 2 effectually by using best approaches and by trying different methods.  For task 1 we had to figure out why datanode is not starting which required some HDFS resets. Given tasks helped us to work on real word problems which demonstrated us best methods which needs to be used in different scenarios. 

## Contribution   
Gulnoza Khakimova - Completed task # 1  
Yujing Wu - Completed task # 3  
Han Zhou - Completed task # 2  

## References   
https://snap.stanford.edu/data/egonets-Facebook.html  
https://evantamle.wordpress.com/2016/03/14/implement-finding-common-friend-with-map-reduce/    
https://databricks.com/spark/about
  


