# Twitter Application:
## Team Members:
###  Prudhvi Reddy M (Student id:16274334)
### Vignan Reddy (Student id:16272056)
###  Prathyusha Reddy (Student id:16280263).
# HADOOP:

1)  Written code to get tweets from tweets from twitter using "tweety" API. The code is stored in twitterdata1.py file.
2)  Stored the retrieved tweets in twitter_data.json.
3)  Extracted Hashtags and URLS from the tweets using "jq" command :- it is command line JSON processor.
    jq.entities.hashtags[].text twitter_data.JSON>Hashtags.txt
    jq .entities.urls[].url twitter_data.JSON > urls.txt
4)  Stored the extracted hashtags and urls in hadoop directory.
5)  Ran WordCount Problem using available jar file, which has Java file which has code for wordcount program.
    ## $ hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.7.5.jar 
    wordcount /PbProj/hashtags.txt /PbProj/result.txt
6)  The output is stored in result.txt directory in hdfs.
7)  Collected log files
## HADOOP OUTPUT SCREENSHOTS:
### Hash count:
![](https://github.com/prudhvireddym/PB-Phase1/blob/master/Screenshots/Untitled%201.jpg)
### URLS Count:
![](https://github.com/prudhvireddym/PB-Phase1/blob/master/Screenshots/Untitled%202.jpg)
# SPARK:
1)  The extracted hashtags and urls are moved to the spark hadoop folder.
2)  Then we ran the wordcount problem on those files and stored them in a output files (sparkhash and sparkurls).
    ## $SPARK_HOME/bin/spark-submit run-example JavaWordCount /PbProj/hashtags.txt
    $SPARK_HOME/bin/spark-submit run-example JavaWordCount /PbProj/urls.txt 
## SPARK OUTPUT SCREENSHOTS:
### Spark count:
![](https://github.com/prudhvireddym/PB-Phase1/blob/master/Screenshots/Untitled%203.jpg)
## Spark URL count:
![](https://github.com/prudhvireddym/PB-Phase1/blob/master/Screenshots/Untitled%204.jpg)
## OUTPUT LINKS:
### Hadoop log and output:
URL:(https://github.com/prudhvireddym/PB-Phase1/tree/master/Hadoop)
### Spark log and output:
URL:( https://github.com/prudhvireddym/PB-Phase1/tree/master/Spark)
### Program to retrieve tweets :
URL:(https://github.com/prudhvireddym/PB-Phase1/tree/master/Code)


 
 

  






