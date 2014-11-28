# Table of Contents
[User account](#user-account)
* [Registration](#registration)
* [Login](#login)
* [Manage user account](#manage-user-account)

[Query](#query)
* [Input a query](#input-a-query)
 * [Issue multiple queries in one single track](#issue-multiple-queries-in-one-single-track)
 * [Use output file of a query as an input file of another query in the same track](#use-output-file-of-a-query-as-an-input-file-of-another-query-in-the-same-track)
* [Reload a query](#reload-a-query)
* [Share/Unshare a query](#share/unshare a query)
* [Load a query shared by other users](#load-a-query-shared-by-other-users)
* [View query results](#view-query-results)
* [Download query results](#download-query-results)
* [Connect to UCSC Genome Browser](#connect-to-ucsc-genome-browser)

[Tracks](#tracks)
* [Insert the name of a track into a query](#insert-the-name-of-a-track-into-a-query)
* [Looping](#looping)
* [Search for a track](#search-for-a-track)
* [Upload private tracks](#upload-private-tracks)
  * [Accepted file formats](#accepted-file-formats)
  * [Compressed files](#compressed-files)
  * [Get track from a URL](#get-track-from-a-url)

* [Use private tracks](#use-private-tracks)
* [Manage private tracks](#manage-private-tracks)

[STQL](#stql)  
* [Language specification](#language-specification)
* [Sample queries](#sample-queries)
  * [SQ1](#sq1)  
  * [SQ2](#sq2)  
  * [SQ3](#sq3)
  * [SQ4](#sq4)
  * [SQ5](#sq5)
  * [SQ6](#sq6)
  * [SQ7](#sq7)
  * [SQ8](#sq8)
  * [CQ1](#cq1)
  * [CQ2](#cq2)
  * [CQ3](#cq3)
  * [CQ4](#cq4)
  * [CQ5](#cq5)
  * [CQ6](#cq6)

[Contact](#contact)

# Introduction

## Interval and Track
An **interval** is used to represent a segment of DNA sequence.  
It must contain:  
***chr***: shows the chromosome in which the interval is.  
***chrstart***: shows the starting position of the interval, inclusively.  
***chrend***: shows the ending position of the interval, inclusively. The
ending position must be no less than the starting position, i.e., chrstart≤chrend.  
***value***: shows the value associated to the interval. It is a floating number. In some cases, this attribute could be NULL if the interval does
not have a value.
Since we have two different interpretations of the value, there are two corresponding value models that are applied on the value:  
1. each: it means that every position within the interval is associated with the value. If several consecutive positions have the same value, we can use a compressing format to store these values, which only records the first and last positions.  
2. all : it means that all positions within the interval collectively have the value. Equivalently, each position within the interval is assigned the value divided by the number of all positions on average.

***strand***: shows the strand information of the interval. It could be “+”, “−”. In some cases, this attribute could be NULL if the interval does not have any strand information or we do not care the strand information. We can simply omit this attribute or let the value of this attribute be “.”.  
Besides of above attributes, an interval can also contain some other metadata attributes. These metadata attributes can be retrieved or be used in filtering condition. These attributes are optional, and they can be accessed using the attribute name. For example, an interval that is a gene1 could have an attribute gene type. We can use “interval.gene type” to access the attribute.  
A ***signal track*** is a set of intervals. The intervals in the same track could be overlapping, and are not necessarily ordered.

## Used Terms
There are many categories on the left side of the website, each category has many tracks, each track has many intervals.  
In our system, each category corresponds to a database, each track under that category corresponds to a table, each interval in that track corresponds to a tuple.  
Doing signal track analytic processing means we need to issue a STQL(SQL-like query) statement against related tables to get a new table which represents the result.  
So in the following sections, we don't differentiate `database` and `category`, `table` and `track`, `row` and `interval`.

## Issue a Query
The website has a very intuitive UI for use, what we need to do is just input the STQL query into the input box, then click submit, we will be redirected to another page, which can show the job status.  
The most common status is ***RUNNING***, when it is finished, there are `stdout` and `stderr` link, we can use `stdout` to download or view the result file.
As the talbe name often reflects much information of the track, it is often very long and hard for users to input. We provide convenient way to help users insert the table name automatically.  
Suppose we want to get some interval information from a track `snp135Common` under `dbSNP`, we can first input this query
```sql
select * from T limit 10;
```
into the textbox.
Now we put the cursor next to the character T, then delete it. We then click `dbSNP` from left side, many tracks are displayed below the textbox. We can use the search box above the tracks to help filter quickly. For example, we type `135com` in the search box, there will be only one table listed, click it, the table name will be inserted in the right position automatically. Now the query will be transformed to
```sql
select * from  `snp`.`snp135Common`  limit 10;
```
`snp` is the internal name of `dbSNP`, and in the following queries, we only give the internal database name and table name, for convenience, we provide a table to show the map between the displayed database name and its internal name.

Diplayed Name | Internal Name
:---: | :---:
dbSNP | snp
Conservation | conservation
Roadmap Epigenomics | roadmap
Fantom 5 Expression data | fantom_five
Affy RNA Loc | wgEncodeAffyRnaChip
Broad Histone | wgEncodeBroadHistone
Broad ChromHMM | wgEncodeBroadHmm
CSHL Long RNA-seq | wgEncodeCshlLongRnaSeq
CSHL Sm RNA-seq | wgEncodeCshlShortRnaSeq
Duke Affy Exon | wgEncodeDukeAffyExon
GENCODE Genes | wgEncodeGencode
GIS ChIA-PET | wgEncodeGisChiaPet
GIS RNA PET | wgEncodeGisRnaPet
GIS RNA-seq | wgEncodeGisRnaSeq
HAIB RNA-seq | wgEncodeHaibRnaSeq
HAIB TFBS | wgEncodeHaibTfbs
UTA TFBS | wgEncodeOpenChromChip
Duke DNaseI HS | wgEncodeOpenChromDnase
UNC FAIRE | wgEncodeOpenChromFaire
Open Chrom Synth | wgEncodeOpenChromSynth
RIKEN CAGE Loc | wgEncodeRikenCage
SUNY RIP-seq | wgEncodeSunyRipSeq
SYDH Histone | wgEncodeSydhHistone
Stanf Nucleosome | wgEncodeSydhNsome
SYDH RNA-seq | wgEncodeSydhRnaSeq
SYDH TFBS | wgEncodeSydhTfbs
UChicago TFBS | wgEncodeUchicagoTfbs
UMass 5C | wgEncodeUmassDekker5C
UW Affy Exon | wgEncodeUwAffyExonArray
UW DNaseI DGF | wgEncodeUwDgf
UW DNaseI HS | wgEncodeUwDnase
UW Histone | wgEncodeUwHistone
UW Repli-seq | wgEncodeUwRepliSeq
UW CTCF Binding | wgEncodeUwTfbs

We will always use this method to insert tables in the following sections.

# Sample Queries
If you only want to use our already loaded data, you don't need to sign up and login, just input the queries in the textbox, then click submit.  
The categories on the left side show all of our pre-loaded data.
We have prepared 8 simple queries and 6 complex queries, for convenience, we use SQ to represent the simple query, and CQ to represent the complex query.

## SQ1
### Technical Description
Demonstrate the projection of one track onto a virtual track

### Biological Description
Compute the average H3K4me1 signal for each 100bp bin across the whole genome, for identifying potential enhancer sites
### Detail
We use `each` as the value model, and `vd_sum` as the value derivation method, according to our STQL language specification, we should write a query like this:
```sql
select *
from project T on generate bins with length 100 with vd_sum using each;
```
***T*** is the track we want to analyze, in this example, we use the following track.
```
T ~ `wgEncodeBroadHistone`.`wgEncodeBroadHistoneGm12878H3k04me1StdSigV2.bigWig`
```
## SQ2
### Technical Description
* Demonstrate the projection of one track onto another track
* Demonstrate the use of sub-queries
* Demonstrate performing selection by the where clause

### Biological Description
Compute the expression level of each gene, defined as the average number of reads covering each position of the gene
### Detail
For this query, we have to use `vd_avg` as the value derivation method, and also use `each` as the value model.
```sql
select *
from project T1 on
(select t.interval.chr, t.interval.chrstart, t.interval.chrend
  from T2 t
  where t.interval.feature = 'gene') gene with vd_avg using each;
```
```
T1 ~`wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqGm12878CellTotalPlusRawSigRep1.bigWig`
T2 ~ `wgEncodeGencode`.`gencode.v7.annotation.gtf`
```
## SQ3
### Technical Description
Demonstrate taking intersect-join of two tracks

### Biological Description
Identify genomic regions within signal peaks of both H3K4me1 and H3K27ac, which are potential enhancer regions
### Detail
For this query, we should use our built-in `intersectjoin` operator.
```sql
select *
from T1 intersectjoin T2;
```
```
T1 ~ `wgEncodeSydhHistone`.`wgEncodeSydhHistoneHct116H3k04me1UcdPk.narrowPeak`
T2 ~ `wgEncodeUwHistone`.`wgEncodeUwHistoneAg04450H3k27acStdHotspotsRep1.broadPeak`
```
## SQ4
### Technical Description
* Demonstrate taking exclusive-join of two tracks
* Demonstrate the use of non-standard attributes of the intervals

### Biological Description
Identify expression outside annotated level-1 (experimentally validated) and level-2 (manually curated) Gencode protein-coding genes, some of which could come from non-coding RNAs
### Detail
For this query, we should mainly use our built-in `exclusivejoin` operator and other filtering conditions.
```sql
select *
from T1 exclusivejoin
(select t.interval.chr, t.interval.chrstart, t.interval.chrend
from T2 t
where t.interval.feature = 'gene' and
t.interval.attributes like '%gene_type "protein_coding"%' and
(t.interval.attributes like '%level 1%' or t.interval.attributes like '%level 2%')) g;
```
```
T1 ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqGm12878CellTotalPlusRawSigRep1.bigWig`
T2 ~ `wgEncodeGencode`.`gencode.v7.annotation.gtf`
```
## SQ5
### Technical Description
Demonstrate coalescing intervals

### Biological Description
Identify continuous regions with significant expression, which could correspond to exons
### Detail
For finding continuous regions, we should use our built-in `coalesce` operator.
```sql
select *
from coalesce
(select t.interval.chr, t.interval.chrstart, t.interval.chrend, t.interval.value
from T t
where t.interval.value > 2) n with vd_avg using each;
```
```
T ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqGm12878CellTotalPlusRawSigRep1.bigWig`
```
## SQ6
### Technical Description
Demonstrate the use of location comparison operators

### Biological Description
Identify regions with binding peaks of different transcription factors, which can be used to identify functionally related factors
### Detail
```sql
select *
from T1 t1, T2 t2
where t1.interval overlaps with t2.interval;
```
```
T1 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsHelas3CfosStdPk.narrowPeak`
T2 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsHelas3CjunIggrabPk.narrowPeak`
```
## SQ7
### Technical Description
Demonstrate the use of interval lengths

### Biological Description
Identify all annotated genes longer than a certain length
### Detail
```sql
select *
from T t
where t.interval.feature = 'gene' and length(t.interval) > 1000;
```
```
T ~ `wgEncodeGencode`.`gencode.v7.annotation.gtf`
```
## SQ8
### Technical Description
Demonstrate aggregating values

### Biological Description
Counting the number of annotated non-protein-coding genes
### Detail
```sql
select count(*)
from T t
where t.interval.feature = 'gene' and
t.interval.attributes not like '%gene_type "protein_coding"%';
```
```
T ~ `wgEncodeGencode`.`gencode.v7.annotation.gtf`
```
## CQ1
### Technical Description
* Demonstrate taking the union of the intervals from multiple tracks
* Demonstrate discretizing a set of overlapping intervals into disjoint intervals

### Biological Description
Counting the number of transcription factors with a binding peak overlapping each genomic location. Neighboring locations with the same count are coalesced to reduce the length of the output list. This query can be used as one step in Identify high occupancy (HOT) regions.
### Detail
```sql
select *
from discretize ( select * from T1 union all
select * from T2 union all
...
select * from Tn ) U with vd_sum using each;
```
```
Ti ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsGm12878...... .narrowPeak`
(all gm12878 narrow peak files in the category `wgEncodeSydhTfbs` )
```
## CQ2
### Technical Description
Demonstrate how temporary results from a query can be used in another query in the same job

### Biological Description
Identify binding-active regions that are not within promoter-proximal regulatory modules and are at least 10kb away from any high-confidence annotated genes. These regions are potentially gene-distal regulatory regions.
### Detail
#### Step1
```sql
insert overwrite table T1
select *
from B exclusivejoin P;
```
```
B ~ BAR_Gm12878_merged.bed (not uploaded in our cluster)
P ~ PRM_Gm12878_merged.bed (not uploaded in our cluster)
```
#### Step2
```sql
insert overwrite table T2
select T1.interval.chr, T1.interval.chrstart, T1.interval.chrend
from T1, G
where G.interval.level < 3 and distance(T1.interval, G.interval) < 10000;
```
```
G ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf` (only use protein-codinggenes)
```
#### Step3
```sql
insert overwrite table T3
select *
from T1 exclusivejoin T2;
```
## CQ3
### Technical Description
### Biological Description
Identify transcription factor binding sites, in the form of 100bp bins, that are at least 10kb from any high-confidence annotated genes. This is another way to identify potential gene-distal regulatory regions when the binding-active regions and the promoter-proximal regulatory modules are not pre-defined and it is desirable to give 100bp bins as outputs for further analyses.
### Detail
#### Step1
```sql
insert overwrite table T1
select *
from project (select * from T1 union all
select * from T2 union all
...
select * from Tn) U
on generate bins with length 100 with vd_sum using each;
```
```
Ti ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsGm12878...... .narrowPeak`
(all gm12878 narrow peak files in the category `wgEncodeSydhTfbs` )
```
#### Step2
```sql
insert overwrite table T2
select *
from T1
where T1.interval.value > 0;
```
#### Step3
```sql
insert overwrite table T3
select T2.interval.chr, T2.interval.chrstart, T2.interval.chrend
from T2, G
where G.interval.level < 3 and distance(T2.interval, G.interval) < 10000;
```
```
G ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf` (only use protein-coding genes)
```
#### Step4
```sql
insert overwrite table T4
select *
from coalesce (select * from T2 exclusivejoin T3) E;
```
## CQ4
### Technical Description
### Biological Description
Identify regions, in the form of 2000bp bins, that overlap the binding peaks of at least 2 transcription factors. The average H3K27ac signal at each of the identified regions is then computed. Thresholding the resulting signals will give a list of regions with exceptionally strong H3K27ac signals, which could be potential super enhancers.
### Detail
#### Step1
(executed for many times, the second type of our for-loop. Each time, the input track  Pi changes.)
```sql
insert overwrite table T1_i bin
select *
from project Pi on generate bins with length 2000 with vd_sum using each;
```
```
Pi ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsK562 .narrowPeak`
(all K562 narrow peak files in the category `wgEncodeSydhTfbs` )
```
#### Step2
```sql
insert overwrite table T2
select *
from (select * from T1_1 where T1_1.interval.value > 0 union all
select * from T1_2 where T1_2.interval.value > 0 union all
...
select * from T1_n where T1_n.interval.value > 0) U;
```
#### Step3
```sql
insert overwrite table T3
select T2.interval.chr, T2.interval.chrstart, T2.interval.chrend, count(*) as value
from T2
group by T2.interval.chr, T2.interval.chrstart, T2.interval.chrend;
```
#### Step4
```sql
insert overwrite table T4
select *
from T3
where T3.interval.value > 2;
```
#### Step5
```sql
insert overwrite table T5
select *
from project R on T4 with vd_sum using each;
```
```
R ~ `wgEncodeBroadHistone`.`wgEncodeBroadHistoneK562H3k27acStdSig.bigWig`
```
#### Step6
```sql
select avg(T5.interval.value)
from T5;
```
## CQ5
### Technical Description
* Demonstrate the use of the strand information
* Demonstrate the use of mathematical operators
* Demonstrate the use of the coincide operator

### Biological Description
Identify genes with significant differential binding signals at their promoters in two different cell lines. In each cell line, the binding signals are computed by subtracting the ChIP-seq signals by the corresponding background signals obtained from experiments with only input DNA.
### Detail
#### Step1
```sql
insert overwrite table T1
select *
from (select G.interval.chr, G.interval.chrstart – 1500, G.interval.start + 500,
G.interval.value,
G.interval.strand
from G
where G.interval.strand = ‘+’
union all
select G.interval.chr, G.interval.chrend – 500, G.interval.chrend + 1500,
G.interval.value,
G.interval.strand
from G
where G.interval.strand = ‘-’) U;
```
```
G ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf` (only use protein-coding genes)
```
#### Step2
```sql
insert overwrite table T2
select distinct T1.interval.chr, T1.interval.chrstart, T1.interval.chrend,
T1.interval.value,
from T1;
```
#### Step3
```sql
insert overwrite table T3
select *
from project GJ on T2 with vd_sum using each;
```
```
GJ ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsGm12878JundIggrabSig.bigWig`
```
#### Step4
```sql
insert overwrite table T4
select *
from project GC on T2 with vd_sum using each;
```
```
GC ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsGm12878InputStdSig.bigWig`
```
#### Step5
```sql
insert overwrite table T5
select *
from project KJ on T2 with vd_sum using each;
```
```
KJ ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsK562JundIggrabSig.bigWig`
```
#### Step6
```sql
insert overwrite table T6
select *
from project KC on T2 with vd_sum using each;
```
```
KC ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsK562InputStdSig.bigWig`
```
#### Step7
```sql
insert overwrite table T7
select T3.interval.chr, T3.interval.chrstart, T3.interval.chrend,
(T3.interval.value – T4.interval.value) / (T5.interval.value – T6.interval.value)
from T3, T4, T5, T6
where T3.interval coincides with T4.interval and
T4.interval coincides with T5.interval and
T5.interval coincides with T6.interval;
```
#### Step8
```sql
insert overwrite table T8
select *
from T7
where T7.interval.value > 2;
```
#### Step9
```sql
insert overwrite table T9
select T1.interval.chr, T1.interval.chrstart, T1.interval.chrend, T1.interval.strand
from T1, T8
where T1.interval coincides with T8.interval;
```
#### Step10
```sql
insert overwrite table T10
select *
from (select T9.interval.chr, T9.interval.chrstart + 1500, T9.interval.chrstart + 1500
from T9where T9.interval.strand = ‘+’
union all
select T9.interval.chr, T9.interval.chrend – 1500, T9.interval.chrend – 1500
from T9
where T9.interval.strand = ‘-’) U;
```
#### Step11
```sql
insert overwrite table T11
select G.interval.chr, G.interval.chrstart, G.interval.chrend, G.interval.strand
from G, T10
where G.interval.strand = T10.interval.strand and
(G.interval.strand = ‘+’ and T10.interval is prefix of G.interval or
G.interval.strand = ‘-’ and T10.interval is suffix of G.interval);
```
```
G ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf` (only use protein-coding genes)
```
## CQ6
### Technical Description
### Biological Description
Identify genomic regions with bi-directional transcription at their flanking regions, which could be potential enhancers producing enhancer RNAs (eRNAs).
### Detail
#### Step1
```sql
insert overwrite table T1
select P.interval.chr, P.interval.chrstart – 200, P.interval.chrend - 200
from P
where P.interval.value > 2;
```
```
P ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqK562CellPapPlusRawSigRep1.bigWig`
```
#### Step2
```sql
insert overwrite table T2
select N.interval.chr, N.interval.chrstart + 200, N.interval.chrend + 200
from N
where N.interval.value > 2;
```
```
N ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqK562CellPapMinusRawSigRep1.bigWig`
```
#### Step3
```sql
insert overwrite table T3
select *
from T1 intersectjoin T2;
```
