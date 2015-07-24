You can install **START**(**S**ignal **T**rack **A**nalytical **R**esearch **T**ool) locally without the UI part.  
As **START** system is a modified version of Hive, the user should have a good knowledge of Hive installation and configuration. It is better to deploy it in a cluster, we recommend at least two machines.
# Table of Contents
[Install](#install)
* [Install Linux System](#install-linux-system)  
* [Install JDK 6 or higher](#install-jdk-6-or-higher)  
* [Install Latest Hadoop 1.2.x on System](#install-latest-hadoop-1.2.x-on-system)
* [Install START System](#install-start-system)
* [Install Remote Metastore](#install-remote-metastore)

[Compiling](#compiling)

[Load and query data](#load-and-query-data)
* [Pre-process](#pre-process)
* [Create track](#create-track)
* [Load data](#load-data)
* [Query](#query)

# Install

## Install Linux System
Ubuntu is often recommended.  
You can download the image [here](http://www.ubuntu.com/download)

## Install JDK 6 or higher
Most Linux systems have already shipped java, if the fresh system doesn't have, you can install OpenJDK or OracleJDK, currently, we recommend java 6.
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

## Install Latest Hadoop 1.2.x on System  
As hadoop is a distributed computation framework, at least two machines are recommended.  
If you have only one machine, you should refer to **SingleNode** install.  
Even for one machine, we recommend **Pseudo-Distributed Mode**.  
SingleNode install :  
http://hadoop.apache.org/docs/r1.2.1/single_node_setup.html  
If you have multiple machines, you can refer to the Cluster install.  
Cluster install :  
http://hadoop.apache.org/docs/r1.2.1/cluster_setup.html  
Remember to set `JAVA_HOME` in `conf/hadoop-env.sh` as the instruction said.

## Install START System
Our **START** system is based on hive 0.12, and you can refer to this [link]  (https://cwiki.apache.org/confluence/display/Hive/AdminManual+Installation)
to get the idea of installing hive, but our steps are a little easier than that.  
* First make sure your hadoop is configured correctly and is running.  
* Download our [tarball](https://github.com/stql/start/blob/master/for-download/hive.tar.bz2) here, extract it, suppose the extracted folder name is hive   
* Suppose the hadoop directory is installed in your `$HOME` folder, and the directory name is `hadoop-1.2.1`, and the extracted `hive` directory is also in your `$HOME` folder, you should add these three lines into `$HOME/.bashrc` file.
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
* You can use `show tables;` or `show databases;` to test whether it functions correctly.

# Install Remote Metastore
We can use the embedded database derby to store the metadata of all hive databases and tables, but it is not convenient in future. So we will install remote metastore database server for the first time we use it.
You can refer to [this](https://cwiki.apache.org/confluence/display/Hive/AdminManual+MetastoreAdmin) to get a rough knowledge of remote database server.  
We suggest using MySQL as the remote metastore database. 
We provide a simpler procedure here: 
First install MySQL into your Ubuntu system.  
```shell
sudo apt-get update
sudo apt-get install mysql-server libmysql-java
```
Then connect to MySQL, and create `metastore` database and related tables.
```shell
mysql -uroot -p
mysql>create database metastore;
mysql>use metastore;
mysql>source ~/hive/scripts/metastore/upgrade/mysql/hive-schema-0.12.0.mysql.sql;
mysql>show databases;
mysql>show tables;
```
Then create a user `hive` to connect to that `metastore` database in future.
```shell
mysql> create user 'hive'@'localhost' identified by 'hive';
mysql> revoke all privileges, grant option from 'hive'@'localhost';
mysql> grant select, insert, update, delete, lock tables, execute on metastore.* to 'hive'@'localhost';
mysql> flush privileges;
mysql> quit;
```
Next time, you can use `mysql -uhive -phive` to connect to MySQL database server.

Then, check your `conf/hive-site.xml` file, to make sure these parameters values are correct.
```xml
<property>
  <name>javax.jdo.option.ConnectionURL</name>
  <value>jdbc:mysql://localhost/metastore</value>
  <description>the URL of the MySQL database</description>
</property>

<property>
  <name>javax.jdo.option.ConnectionDriverName</name>
  <value>com.mysql.jdbc.Driver</value>
</property>

<property>
  <name>javax.jdo.option.ConnectionUserName</name>
  <value>hive</value>
</property>

<property>
  <name>javax.jdo.option.ConnectionPassword</name>
  <value>hive</value>
</property>

<property>
  <name>datanucleus.autoCreateSchema</name>
  <value>false</value>
</property>

<property>
  <name>datanucleus.autoStartMechanism</name>  
  <value>SchemaTable</value>
</property> 
```

```xml
<property>
  <name>hive.metastore.uris</name>
  <value>thrift://metastore_server_name:9083</value>
  <description>IP address (or fully-qualified domain name) and port of the metastore host</description>
</property>
```
For this property, make sure to set the correct metastore server name.
Then you can start hive metastore service, do it like this:
```shell
hive --service metastore &
```
You can check whether this service ran successfully after the command.
```shell
netstat -lantpu | grep 9083
```
It will display some information like this:
```shell
tcp6       0      0 :::9083                 :::*                    LISTEN      11164/java  
```
then, you can start hive by typing
```shell
hive
```
then 
```sql
show databases;
show tables;
```
This time you wil find it is much faster then before(when remote metastore is not installed and configured)

# Compiling 
If you are interested in building the total package from source code, you can clone our source code from github and compile it, you can use this command to 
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
You can set `$HIVE_HOME` to this direcotry to install it.

# Load and query data

## Pre-process
Suppose you have already finished the installation, now you need to load some data into the installed local system. As our system uses 1-based data model, the files are often 0-based such as downloaded from UCSC website, so you need to use a small script to convert it into 1-based.   
Most files are `BED-like`, you can refer to [bed file format](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) to understand its schema.    
For `BED-like` files,  `chr`, `chrstart` and `chrend` are the required columns. The delimiter must be `TAB`.   
Suppose we have an original file named `test1`, it has many columns, but the first 3 columns represent the chromosome, start position and end position, the delimiter is `TAB`, you can use the following command to pre-process the file:
```shell
awk 'BEGIN {FS="\t";OFS="\t"} {$2=$2+1} 1' test1 > tmpout && mv tmpout test1
```

## Create track
Then we have the modified `test1` file, its start position was added 1 now.   
Suppose the schema of this track file is `chr, chrstart, chrend, value`, we need to first create a track in hive to represent this file, it can be done by this command:   
```sql
create track test1(chr string, chrstart int, chrend int, value float)
```
Remember that this query is executed in hive console, or you can use 
```shell
hive -e "your_query_statement;"
```
to execute the query from bash console.

## Load data
Then load data into the track
```sql
load data local inpath 'file_path' into track test1
```
`file_path` is the real path of the track file, say it can be `/home/xxx/test1`
You can refer to Hive's [load data page](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DML#LanguageManualDML-Loadingfilesintotables) to get more feelings.  

## Query
After that, we can do any operation defined on this file.  
Say, we want to display 10 intervals from this track.
```sql
select * from test1 limit 10;
```
You can do any operation to this track as long as it is allowed by STQL grammar. We provide some example queries and files in `examples` directory of the installation package, please have a look.

