# ICP 1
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
**Input**  
**Output**  
## 2. Download dataset
Created localfile directory on desktop and downloaded two datasets from given links.     
**Input**  
**Output**  
## 3. HDFS
Copied files to HDFS from local machine. Appended two files into third, newly created file called "_out.txt_". Displayed head and tail of the file on Cloudera terminal. Appended existing 3 files into new file called "_final.txt_"    
**Input**  
**Output**  
## 4. Hue
Visualized appended file using Hue by going to HDFS folder and selecting a path to the file.     
**Input**  
**Output**  
## Limitations     
* Download time is very long  
* Had issues with opening Cloudera from VM, which required to empty some space on my local machine. 
## References  
1. https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html  
2. https://community.cloudera.com  
3. https://data-flair.training/blogs/top-hadoop-hdfs-commands-tutorial/   
  

