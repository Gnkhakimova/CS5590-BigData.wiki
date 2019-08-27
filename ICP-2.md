# ICP 2  
## Hadoop MapReduce and Hadoop Distributed File System (HDFS)   
[Source Code](https://github.com/Gnkhakimova/CS5590-BigData/tree/master/Lesson%202/ICP%202/Source%20Code/ICP2)  
[Bonus Source Code](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%202/ICP%202/Source%20Code/ICP2/Bonus.txt)     
[Output - Part 1](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%202/ICP%202/Documentation/ICP2-1)  
[Output - Part 2](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%202/ICP%202/Documentation/ICP2-2)  
[Bonus Output](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%202/ICP%202/Source%20Code/ICP2/Bonus%20Output.txt)    
## Tasks  
1. Count frequency of the word for given text file using MapReduce function.  
2. Count frequency of the word which starts with letter "a" using MapReduce function.  
## Configuration  
1. Oracle Virtual Box  
2. Cloudera  
3. Eclipse IDE  
## Features  
For this task we had to use MapReduce function to perform word count operation. Code if written in Java using Eclipse IDE. First task should output word count and second task should count words which start with letter "a". Input first stored to HDFS file which in fed to MapReduce function and output will be stored on HDFS as well.   
**1. Input files**    
Download two input files locally. Using Cloudera terminal create folder in HDFS and store those input files inside HDFS.  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%202/ICP%202/Documentation/3.JPG?raw=true)   
**2. Implementation - Part 1**   
Used given code to run Word Count function to perform word count. Word count class takes input file and calls "map" function first and then "reduce" function.   
Run WordCount class from terminal using following command.  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%202/ICP%202/Documentation/4.JPG?raw=true)   
**3. Implementation - Part 2**  
Made change to map function by adding additional logic which will only map words which starts with leading "a".   
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%202/ICP%202/Documentation/6.JPG?raw=true)  
**4. Output**  
Output final result to HDFS file and from HDFS file copies it to local system.   
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%202/ICP%202/Documentation/5.JPG?raw=true)   

## Bonus  
For bonus part we had to check of given number is prime or not. Updated reduce function to check for prime number using MapReduce function. "1" - Prime number, "0" - not Prime number.   

![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%202/ICP%202/Documentation/8.JPG?raw=true)     
   
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%202/ICP%202/Documentation/7.JPG?raw=true)   
     
## Limitation   
1. had to spent some time to configure environment.  
## Reference   
1. https://hadoop.apache.org/docs/r2.4.1/hadoop-project-dist/hadoop-common/FileSystemShell.html   
2. http://www.shabdar.org/hadoop-java/138-how-to-create-and-run-eclipse-project-with-a-mapreduce-sample.html     