We can install **START**(**S**ignal **T**rack **A**nalytical **R**esearch **T**ool) locally without the UI part.  
As **START** system is a modified version of Hive, the installers should have a good knowledge of Hive installation and configuration.  
# Install Linux System
You need to install linux system on a machine, Ubuntu is often recommended.  
You can download the image here:
http://www.ubuntu.com/download
# Install JDK 6 or higher
You need to install JDK 6 or higher, Oracle JDK is recommended.  
http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html#jdk-6u45-oth-JPR  
After that, make sure
```shell
java -version
```
can output some information such as
```shell
java version "1.6.0_35"
Java(TM) SE Runtime Environment (build 1.6.0_35-b10)
Java HotSpot(TM) 64-Bit Server VM (build 20.10-b01, mixed mode)
```
# Install Latest Hadoop 1.2.x on system  
As hadoop is a distributed computation framework, at least two machines are recommended.  
If you only have one machine, you should refer to SingleNode install.  
Even for one machine, we recommend **Pseudo-Distributed Mode**.  
SingleNode install :  
http://hadoop.apache.org/docs/r1.2.1/single_node_setup.html  
If you have multiple machines, you can refer to the Cluster install.  
Cluster install :  
http://hadoop.apache.org/docs/r1.2.1/cluster_setup.html  
Remember to set `JAVA_HOME` in `conf/hadoop-env.sh`.  

# Install Remote Metastore for Hive
You can refer to [this](https://cwiki.apache.org/confluence/display/Hive/AdminManual+MetastoreAdmin) to learn how to install metastore server for Hive.  
We suggest using MySQL as the remote metastore database, 
# Install our compiled binary file
1. Ensure the Hadoop 1.2.x is installed correctly
1. Ensure the Hadoop HDFS and Hadoop MapReduce framework are started and ready.
1. Ensure the environment variable "HADOOP_HOME" is configured correctly
1. Download the binary archive from the download page {missing download link}
1. Decompress the binary archive
1. Go the root directory of the decompressed files
1. Run the **START** system by the command
`./bin/hive`
