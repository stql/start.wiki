You can install **START**(**S**ignal **T**rack **A**nalytical **R**esearch **T**ool) locally.  
# Table of Contents
[Installing](#installing)
* [Requirements](#requirements)
* [Installing](#installing)

[Compiling](#compiling)

[Using START locally](#using-start-locally)
* [Pre-process](#pre-process)
* [Create track](#create-track)
* [Load data](#load-data)
* [Query](#query)

# Installing

## Requirements
* Linux (Ubuntu is recommended)
  * You can get the Linux image [here](http://www.ubuntu.com/download)
  * JDK 6 or higher
  * Hadoop
    - We recommend **Pseudo-Distributed Mode**
      + Installing on Single Node
        * http://hadoop.apache.org/docs/r1.2.1/single_node_setup.html
      + Installing on a cluster of multiple machines
        * http://hadoop.apache.org/docs/r1.2.1/cluster_setup.html

## Installing 
* Make sure your Hadoop is configured correctly and is running.  
* Download our [tarball](https://github.com/stql/start/blob/master/for-download/start.tar.bz2) here, extract it, suppose the extracted folder name is `start`   
* Suppose the Hadoop directory is installed in your `$HOME` folder, and the name is `hadoop-1.2.1`, and the extracted `start` directory is also in your `$HOME` folder, you should add these three lines into `$HOME/.bashrc` file.
```shell
HADOOP_HOME=$HOME/hadoop-1.2.1
START_HOME=$HOME/start
PATH=$HADOOP_HOME/bin:$START_HOME/bin:$PATH
```
then execute the following command from terminal,
```shell
source ~/.bashrc
```
* Type `start` in the terminal, it will succeed.
* You can use `show tables;` or `show databases;` to test whether it functions correctly.

# Compiling
If you are interested in building the total package from source code, you can fetch it by using
```shell
git clone https://github.com/stql/start.git
```

Then install ant, 
```shell
sudo apt-get install ant ant-contrib
sudo ln -s /usr/share/java/ant-contrib.jar /usr/share/ant/lib/
```
then
```shell
ant clean package
```
The `build/dist` folder is the compiled package.  
You can set `$START_HOME` to this direcotry to install it.

# Using START locally

## Pre-process
Before loading the data into START system, you need to pre-process it.  
Most files are `BED-like`, `chr`, `chrstart` and `chrend` are the required columns. The delimiter must be `TAB`. You can refer to [bed file format](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) to understand its schema.  
Suppose we have an original file named `test1`, it has many columns, but the first 3 columns represent the chromosome, start position and end position, the delimiter is `TAB`, you can use the following command to convert it to 1-based:
```shell
awk 'BEGIN {FS="\t";OFS="\t"} {$2=$2+1} 1' test1 > tmpout && mv tmpout test1
```

## Create track
Then we have the modified `test1` file, suppose the schema of this track file is `chr, chrstart, chrend, value`, we need to first create a track in START to represent this file, it can be done by this command:   
```sql
create track test1(chr string, chrstart int, chrend int, value float)
```
Remember that this query is executed in START console, or you can use 
```shell
start -e "your_query_statement;"
```
to execute the query from bash console.

## Load data
Then load data into the track from START console, 
```sql
load data local inpath 'file_path' into track test1
```
`file_path` is the real path of the track file, say it can be `/home/xxx/test1`

## Query
After that, we can do any operation defined on this track file as long as it is allowed by STQL grammar.
Say, we want to display 10 intervals from this track.
```sql
select * from test1 limit 10;
```
We have already provided some example queries and files in `examples` directory of the installation package, please have a look.
