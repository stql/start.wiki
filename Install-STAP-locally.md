We can install STAP(Signal Track Analytical Processing system) locally without the UI part.
# Install Linux System
You need to install linux system on a machine, Ubuntu is often recommended.
You can download the installation image here: http://www.ubuntu.com/download
# Install JDK 6 or higher
You need to install JDK 6 or higher, oracle jdk is recommended.   
http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html#jdk-6u45-oth-JPR  
After that, you should make sure 
```shell
java -version
```
can output some information such as   
```shell
java version "1.6.0_35"
Java(TM) SE Runtime Environment (build 1.6.0_35-b10)
Java HotSpot(TM) 64-Bit Server VM (build 20.10-b01, mixed mode)
```
# Install Latest Hadoop 1.x on system   
SingleNode install:http://hadoop.apache.org/docs/r1.2.1/single_node_setup.html   
Cluster install : http://hadoop.apache.org/docs/r1.2.1/cluster_setup.html   

# Install our compiled binary file
1. Ensure the Hadoop 1.x is installed correctly
1. Ensure the Hadoop HDFS and Hadoop MapReduce framework are started and ready.
1. Ensure the environment variable "HADOOP_HOME" is configured correctly
1. Download the binary archive from the download page {missing download link}
1. Decompress the binary archive
1. Go the root directory of the decompressed files
1. Run the STAP system by the command
`./bin/hive`
 