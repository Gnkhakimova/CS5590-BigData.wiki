# ICP 4

## Hadoop Dependent Query Based NoSQL Database Hive 

## Tasks  
1. Create Hive Tables and Perform Queries for Use Case based on Petrol Data  
2. Create Hive Tables and Perform Queries for Use Case based on Olympics Data
3. Create Hive Tables and Perform Queries for Use Case based on Movielens
## Configuration  
1. Oracle Virtual Box  
2. Cloudera  
3. Terminal
4. Hive  
## Features  
For this task we had to perform different operations on tables using Hive.    
**1. Input files**    
Download input tables. Uploaded input to newly created Hive tables Petrol, Olympics, Movies, Users, Ratings.  

![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/1.JPG?raw=true)  
</br>
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/2.JPG?raw=true)  
</br>     
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/13.JPG?raw=true)  

**2. Implementation**   
**Task 1**   
Perform operations on Petrol dataset. List all distributors who have this difference, along with the year and the difference which they have in that year.  
  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/5.JPG?raw=true) 
</br>
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/6.JPG?raw=true)  
</br>  
**Task 2**  
Which country got medals for Shooting, year wise classification.    
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/7.JPG?raw=true)  
</br>  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/12.JPG?raw=true)  
**Task 3**   
1.Create 3 tables called movies, ratings and users. Load the data into tables.  
2.For movies table:–List all movies with genre of movie is “Action” and “Drama”  
3.For Ratings table:–List movie ids of all movies with rating equal to 5.4.Find top 11 average rated "Action" movies with descending order of rating.  
–( Hint: Need to perform join operation on Movies and Ratings table)    
 
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/17.JPG?raw=true)  
</br>  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/17.JPG?raw=true)  
</br>  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/18.JPG?raw=true)  
**3. Bonus**   
List all the movies with its genre where the movie genre is Action or Drama and the average movie rating is in between 4.4 -4.9 and only the male users rate the movie   
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%204/ICP%204/Documentation/20.JPG?raw=true)  

## Reference  
1. https://www.edureka.co/blog/hive-commands-with-examples  
2. https://www.ukdataservice.ac.uk/media/604456/hiveworkshoppractical.pdf  
 
    