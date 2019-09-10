# ICP 3

## Hadoop Matrix Multilication and Hadoop Distributed File System (HDFS)    
[Source Code](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%203/Source%20Code/ICP3/ICP3/src/main/java/ICP3/MatrixMultiply.java) 

## Tasks  
1. Multiply two matrices using Map and reduce function  
2. Execute using HDFS/Hadoop  
## Configuration  
1. Oracle Virtual Box  
2. Cloudera  
3. IntelliJ Idea  
## Features  
For this task we had to create map and reduce function which would perform matrix multiplication and output result to separate file. map function will read input file and reduce function will perform multiplication.    
**1. Input files**    
Download two input files with 3x3 matrix values. Uploaded input file to the system and called Map and Reduce function on it.  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%203/Documentation/1.JPG?raw=true)      
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%203/Documentation/2.JPG?raw=true)    
**2. Implementation - Part 1**   
Ran Matrix Multiply class which reads input files, passes input values to Map function which parses input vales and then calls Reduce function which perform multiplication.  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%203/Documentation/5.JPG?raw=true)  
**3. Output**  
Output file is a result of multiplied matrices which is 3x3 matrix as well.  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%203/Documentation/3.JPG?raw=true)   
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%203/Documentation/4.JPG?raw=true)  
## Limitation   
1. Had issue with Java version which was conflicting with IntelliJ Idea IDE.  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%203/Documentation/6.JPG?raw=true)  
## Reference   
1. https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/
2. https://www.jetbrains.com/help/idea/creating-and-running-your-first-java-application.html     