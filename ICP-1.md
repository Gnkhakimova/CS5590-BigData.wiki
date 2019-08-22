# ICP 1  
[Source Code](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%201/ICP%201/Source%20Code/ICP1.txt)  
## Installation / Cloudera / Hue
## Tasks 
1. Install Cloudera and Virtual Box 
2. Load two .txt files to HDFS and append them to third file.
3. Display appended file on terminal
4. Visualize appended file using Hue
5. Append three existing files into fourth file in HDFS  
## Configuration 
* Cloudera 5.13.0
* Oracle VM 6.0
* Hue account  
## Features
In this ICP 1 we used Cloudera terminal to complete task, which required to create, load, append files in HDFS. For visualization part we used Hue to display appended file.   
## 1. Installation   
Install Cloudera and Oracle VM and run Cloudera on VM.    
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%201/ICP%201/Documentation/vm.JPG?raw=true)    
## 2. Download dataset
Created localfile directory on desktop and downloaded two datasets from given links.     
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%201/ICP%201/Documentation/localfile.JPG?raw=true)  
## 3. HDFS
Copied files to HDFS from local machine. Appended two files into third, newly created file called "_out.txt_". Displayed head and tail of the file on Cloudera terminal. Appended existing 3 files into new file called "_final.txt_"  
* Created directory called ICP1 in HDFS        
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%201/ICP%201/Documentation/i1.JPG?raw=true)  
* Copied two text files to HDFS directory from local machine    
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%201/ICP%201/Documentation/i2.JPG?raw=true)  
* Appended two copied files into new third file called out.txt    
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%201/ICP%201/Documentation/i3.JPG?raw=true)   
* Displaying head of the third file in terminal     
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%201/ICP%201/Documentation/i4.JPG?raw=true)  
* Displaying tail of the third file in terminal    
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%201/ICP%201/Documentation/i5.JPG?raw=true)   
* Appended three files into newly created fourth file called final.txt  
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%201/ICP%201/Documentation/i6.JPG?raw=true)   
## 4. Hue
Visualized appended file using Hue by going to HDFS folder and selecting a path to the file.     
![](https://github.com/Gnkhakimova/CS5590-BigData/blob/master/Lesson%201/ICP%201/Documentation/1.JPG?raw=true) 
## Limitations     
* Download time is very long  
* Had issues with opening Cloudera from VM, which required to empty some space on my local machine. 
## References  
1. https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html  
2. https://community.cloudera.com  
3. https://data-flair.training/blogs/top-hadoop-hdfs-commands-tutorial/   
  

