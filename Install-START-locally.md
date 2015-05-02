You can install **START**(**S**ignal **T**rack **A**nalytical **R**esearch **T**ool) locally without the UI part.  
As **START** system is a modified version of Hive, the user should have a good knowledge of Hive installation and configuration.  
# Install Linux System
You need to install linux system on a machine, Ubuntu is often recommended.  
You can download the image here:
http://www.ubuntu.com/download
# Install JDK 6 or higher
Most Linux system has already shipped java, if the fresh system doesn't have, you can install OpenJDK or OracleJDK, currently, we recommend java 6.
After installation, make sure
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
Remember to set `JAVA_HOME` in `conf/hadoop-env.sh` as the instruction said.

# Install START system
Our **START** system is based on hive 0.12, and you can refer to this [link]  (https://cwiki.apache.org/confluence/display/Hive/AdminManual+Installation)
to get the idea of installing hive, but our steps are a little easier than that.  
* First make sure your hadoop is configured correctly and is running.  
* Download our [tarball](http://test) here, extract it, suppose the extracted folder name is hive   
* Suppose the hadoop directory is installed in your $HOME folder, and the directory name is hadoop-1.2.1, and the extracted hive directory is also in your $HOME folder, you should add these three lines into `$HOME/.bashrc` file.
```shell
HADOOP_HOME=$HOME/hadoop-1.2.1
HIVE_HOME=$HOME/hive
PATH=$HADOOP_HOME/bin:$HIVE_HOME/bin:$PATH
```
then execute the following command from terminal,
```shell
source ~/.bashrc
```
* Then type hive in the terminal, it will succeed.
* You can use `show tables;` or `show databases;` to execute some simple commands.

# Install Remote Metastore for Hive
You can refer to [this](https://cwiki.apache.org/confluence/display/Hive/AdminManual+MetastoreAdmin) to learn how to install metastore server for Hive.  
We suggest using PostgreSQL as the remote metastore database.

# Compiling 
If you are interested, you can clone our source code from github and compile it to build the binary executable files, you can use this command to 
```shell
git clone https://github.com/stql/start.git
```
fetch the source code.  
This project uses ant to build, so make sure you have already installed ant, in Ubuntu, it is often this:
```shell
sudo apt-get install ant ant-contrib
sudo ln -s /usr/share/java/ant-contrib.jar /usr/share/ant/lib/
```
then
```shell
ant clean package
```
The `build/dist` is the compiled package.

# Load data into local system
Suppose you have already finished the installation, now you need to load some data into the    local system. As our system uses 1-based model, the files are always 0-based such as files downloaded from UCSC website, so you need to use a small script to convert it into 1-based.
For example, we have a `example1.bed` file, 
