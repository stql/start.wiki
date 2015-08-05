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
* [Sample Queries](#sample-queries)
  * [Simple queries](#simple-queries)
    * [1. Compute total signal at each bin across the whole genome](#1-compute-total-signal-at-each-bin-across-the-whole-genome)  
    * [2. Compute average signal along each annotated gene](#2-compute-average-signal-along-each-annotated-gene)  
    * [3. Find genomic locations commonly covered by regions in two signal tracks](#3-find-genomic-locations-commonly-covered-by-regions-in-two-signal-tracks)
    * [4. Exclude signals from selected genes](#4-exclude-signals-from-selected-genes)
    * [5. Form contiguous regions with strong signal values](#5-form-contiguous-regions-with-strong-signal-values)
    * [6. Identify pairs of overlapping regions from two signal tracks](#6-identify-pairs-of-overlapping-regions-from-two-signal-tracks)
    * [7. Select annotated genes longer than a given length](#7-select-annotated-genes-longer-than-a-given-length)
    * [8. Count the number of non-protein-coding genes](#8-count-the-number-of-non-protein-coding-genes)
  * [Composite queries](#composite-queries)
    * [1. Count the number of signal tracks that cover each genomic location](#1-count-the-number-of-signal-tracks-that-cover-each-genomic-location)
    * [2. Identify gene-distal regulatory regions](#2-identify-gene-distal-regulatory-regions)
    * [3. Identify intergenic regions with active transcription factor binding](#3-identify-intergenic-regions-with-active-transcription-factor-binding)
    * [4. Identify extensive regions with strong H3K27ac signals as potential super enhancers](#4-identify-extensive-regions-with-strong-h3k27ac-signals-as-potential-super-enhancers)
    * [5. Identify promoters with differential protein binding, after adjusting for background signals](#5-identify-promoters-with-differential-protein-binding-after-adjusting-for-background-signals)
    * [6. Use bi-directional transcription signals to detect potential enhancer RNAs](#6-use-bi-directional-transcription-signals-to-detect-potential-enhancer-rnas)

[Comparison and source code](#comparison-and-source-code)
* [Introduction](#introduction)
* [Machine configuration](#machine-configuration)
* [The comparison table](#the-comparison-table)
* [Source code](#source-code)

# User account
## Registration
If you only want to use our pre-loaded data to do the analysis, you don't need to register, however, if you want to upload your own files for analysis, manage your query histories, you need to register an account first.  
The registration is very easy, just click `Sign up` on the upper right of the header, then follow the instructions.

## Login
After login, there are more links on the header, you can click them. Their functions are:
* **START**: This is the main page, you can input and submit queries
* **Manage Tracks**: You can upload and manage your own track files here.
* **My Queries**: You can manage your query histories here
* **Other's Queries**: You can view queries shared by others, and use them directly.
* **Account**: You can change the password or delete your account here
* **Logout**: Logout the web
* **Help**: A link pointing to this help page

## Manage user account
After login, you can click **Account** on the header to change the password or delete the account.

# Query
## Input a Query
No matter which page we are staying on, we can always return to the home page immediately by clicking **START** on the upper left.  
We can input our query, give it a name(***This is a must***), then click **Submit**, we will be redirected into a new page which can show the job running status.  
The most common status is ***RUNNING***, when it is finished, the result page is displayed.  
Our UI also provides syntax highlight, different parts of a query are rendered with different colors, for example, keywords are purple, while file extensions are light blue.
### Issue multiple queries in one single track
### Use output file of a query as an input file of another query in the same track

## Reload a query
All your past queries are saved if you have already logged in, just click `My Queries` on the header to view them, the most recent query is on top.    
If you only want to check the result of a past query again, click `Status` link for that query.  
If you want to base your new query on a past query by modifying some parameters, copy the query, then click `New Submission`, paste the old query, and do some modification, then submit it.  

## Share/Unshare a query
On **My Queries** page, there is a column called **Shared**. The defalt value is `False`, if you want to share your query with others, you can first click `False`, the value will turn to `True`, then click the token next to `True`, you will be redirected into a new page with the query already prepared. You can send the URL of the new page to other people, they can access it directly without login.   
If you want to cancel the sharing later, just click `True`, it will become `False`, you cancelled sharing this query, if other people still use the previous URL to access it, the web page will display `Invalid token`.   

## Load a query shared by other users
If you received an URL sent by other user, just access it directly.

## View query results
On the result page, there are **Preview**, **Plain text** and **BED format** links.
* **Preview**: If you click it, it just displays partial result of the whole result
* **Plain text**: You can download the total result file with this link
* **BED format**: Our system uses 1-based, both sides inclusive as the internal format to store and process the track files, plain text also follows this internal format, this link will let you download the real bed format file converted from plain text file.

## Download query results
see the above section.

## Connect to UCSC Genome Browser

# Tracks
## Insert the name of a track into a query
As the table name often reflects much information of the track, it is often very long and hard for users to input. We offer a convenient way to help users insert the table name automatically.  
Suppose we want to get some interval information from a track `snp135Common` under `dbSNP`, we can first input this query
```sql
select * from T limit 10;
```
into the text-box.  
Now we put the cursor next to the character T, then delete it. We then click `dbSNP` from left side, many tracks are displayed below the text-box. We can use the search box above the tracks to help filter quickly. For example, we type `135com` in the search box, there will be only one table listed, click it, the table name will be inserted in the right position automatically. Now the query will be transformed to
```sql
select * from  `snp`.`snp135Common`  limit 10;
```
`snp` is the internal name of `dbSNP`, and in the following queries, we only give the internal database name and table name, for convenience, we provide a table to show the map between the displayed database name and its internal name.

Displayed Name | Internal Name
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
Human Meta Tracks | HumanMetaTracks  

We will always use this method to insert tables through the whole page.

## Looping

## Search for a track
Currently the search can only be done in a category, and it is often used with inserting the track name into a query, please see [Input a query](#input-a-query) for detail.

## Upload private tracks
### Accepted file formats
Bed, wig and bedGraph formats are accepted currently. So the file extenstion must be `.bed`, `.wig` or `.bedgraph`.

### Compressed files
Currently we don't support it.

### Get track from a URL

## Use private tracks
After uploading, you can return to **STAP** page, notice that there is a link called **Uploaded tracks**, click it, and all the uploaded tracks are listed on the right side below the query box, you can click any track to insert the track name into the query box as usual.

## Manage private tracks
You can **Delete** or **Rename** the uploaded tracks through **Manage Tracks** page.

# STQL
## Language specification
STQL means Signal Track Query Language, it is SQL-like, please refer to this [Language Specification](https://github.com/stql/start/blob/master/for-download/stql.pdf) for detail.   
## Sample Queries
If you only want to use our pre-loaded data, you don't need to login, just input the queries in the text box, then submit.  
The categories on the left side show all of our pre-loaded data.  
This section shows the sample queries which use the specific operators provided in STQL, categorized in simple queries and composite queries.  
Apart from copy the queries from this page, the sample queries are also provided in the `Other's Queries` from our site, by clicking the token of the query, you will be redirected to the submission page with the query already been input, just give this query a name, say `test`, then click `Submit`, the sample query starts running.

### Simple Queries

#### 1. Compute total signal at each bin across the whole genome
##### Technical Description
Demonstrate the projection of one track onto a virtual track
##### Biological Description
Compute the average H3K04me1 signal for each 100bp bin across the whole genome, for identifying potential enhancer sites
##### Detail
We use `each` as the value model, and `vd_avg` as the value derivation method, according to our STQL language specification, we should write a query like this:
```sql
SELECT * 
FROM   (project T on generate bins with length 100 with vd_avg using EACH MODEL) t
WHERE  t.value > 0;
```
***T*** is the track we want to analyze, in this example, we use the following track.
```
T ~ `wgEncodeBroadHistone`.`wgEncodeBroadHistoneGm12878H3k04me1StdSigV2.bigWig`
```

#### 2. Compute average signal along each annotated gene
##### Technical Description
* Demonstrate the projection of one track onto another track
* Demonstrate the use of sub-queries
* Demonstrate performing selection by the where clause

##### Biological Description
Compute the expression level of each gene, defined as the average number of reads covering each position of the gene
##### Detail
For this query, we have to use `vd_avg` as the value derivation method, and also use `each` as the value model.
```sql
SELECT  *
FROM    (project T1 on (
        SELECT  DISTINCT chr, chrstart, chrend
        FROM    T2
        WHERE   feature = ’gene’) nt
        with vd_avg using EACH MODEL) t 
WHERE   t.value > 0;
```
```
T1 ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqGm12878CellTotalPlusRawSigRep1.bigWig`
T2 ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf`
```

#### 3. Find genomic locations commonly covered by regions in two signal tracks
##### Technical Description
Demonstrate taking intersect-join of two tracks
##### Biological Description
Identify genomic regions within signal peaks of both H3K4me1 and H3K27ac, which are potential enhancer regions
##### Detail
For this query, we should use our built-in `intersectjoin` operator.
```sql
SELECT  *
FROM    T1 intersectjoin T2  ;
```
```
T1 ~ `wgEncodeSydhHistone`.`wgEncodeSydhHistoneHct116H3k04me1UcdPk.narrowPeak`
T2 ~ `wgEncodeSydhHistone`.`wgEncodeSydhHistoneHct116H3k27acUcdPk.narrowPeak`
```

#### 4. Exclude signals from selected genes
##### Technical Description
* Demonstrate taking exclusive-join of two tracks
* Demonstrate the use of non-standard attributes of the intervals

##### Biological Description
Identify expression outside annotated level-1 (experimentally validated) and level-2 (manually curated) Gencode protein-coding genes, some of which could come from non-coding RNAs
##### Detail
For this query, we should mainly use our built-in `exclusivejoin` operator and other filtering conditions.
```sql
SELECT  *
FROM    T1 exclusivejoin (
        SELECT  chr, chrstart, chrend
        FROM    T2
        WHERE   feature = ’gene’ AND
                attributes LIKE ’%gene type “protein coding”%’ AND
                (attributes LIKE ’%level 1%’ OR attributes LIKE ’%level 2%’)
        ) nt;
```
```
T1 ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqGm12878CellTotalPlusRawSigRep1.bigWig`
T2 ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf`
```

#### 5. Form contiguous regions with strong signal values
##### Technical Description
Demonstrate coalescing intervals
##### Biological Description
Identify continuous regions with significant expression, which could correspond to exons
##### Detail
For finding continuous regions, we should use our built-in `coalesce` operator.
```sql
SELECT  *
FROM    coalesce (
        SELECT  chr, chrstart, chrend, value
        FROM    T
        WHERE   value > 2) nt
        with vd_avg using EACH MODEL;
```
```
T ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqGm12878CellTotalPlusRawSigRep1.bigWig`
```

#### 6. Identify pairs of overlapping regions from two signal tracks
##### Technical Description
Demonstrate the use of location comparison operators
##### Biological Description
Identify regions with binding peaks of different transcription factors, which can be used to identify functionally related factors
##### Detail
```sql
SELECT  *
FROM    T1 , T2
WHERE   T1 overlaps with T2 ;
```
```
T1 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsHelas3CfosStdPk.narrowPeak`
T2 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsHelas3CjunIggrabPk.narrowPeak`
```

#### 7. Select annotated genes longer than a given length
##### Technical Description
Demonstrate the use of interval lengths
##### Biological Description
Identify all annotated genes longer than a certain length
##### Detail
```sql
SELECT  *
FROM    T
WHERE   feature = ’gene’ AND length(T) > 1000;
```
```
T1 ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf`
```

#### 8. Count the number of non-protein-coding genes
##### Technical Description
Demonstrate aggregating values
##### Biological Description
Counting the number of annotated non-protein-coding genes
##### Detail
```sql
SELECT  COUNT(*)
FROM    T
WHERE   feature = ’gene’ AND attributes NOT LIKE ’%gene_type “protein_coding”%’;
```
```
T1 ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf`
```


### Composite Queries
#### 1. Count the number of signal tracks that cover each genomic location
##### Technical Description
* Demonstrate selecting a list of tracks according to specified category and condition, taking union of multiple tracks as a temporary track
* Demonstrate discretizing a set of overlapping intervals into disjoint intervals

##### Biological Description
Counting the number of transcription factors with a binding peak overlapping each genomic location. Neighboring locations with the same count are coalesced to reduce the length of the output list. This query can be used as one step in Identify high occupancy (HOT) regions.
##### Detail
###### Step 1
```sql
FOR TRACK T IN (category = <track-category>, <track-selection-conditions>)
SELECT chr, chrstart, chrend, value
FROM   T
COMBINED WITH UNION ALL AS Step1Results;
```
```
track-category ~ 'SYDH TFBS'
<track-selection-conditions> ~ cell = 'GM12878' and fname like '%Pk%'
```
###### Step 2
```sql
CREATE TRACK Step2Results AS
SELECT *
FROM   discretize Step1Results with vd_sum using EACH MODEL;
```

#### 2. Identify gene-distal regulatory regions
##### Technical Description
* Demonstrate taking result from a step as a temporary track used in subsequent steps
* Demonstrate the use of interval distance
* Demonstrate finding intervals in a track T1 that are far away from any interval in another track T2: first collect intervals in T1 that are not far away from one or more intervals in T2, then remove those collected intervals from T2

##### Biological Description
Identify binding-active regions that are not within promoter-proximal regulatory modules and are at least 10kb away from any high-confidence annotated genes. These regions are potentially gene-distal regulatory regions.
##### Detail
###### Step 1
```sql
CREATE TRACK Step1Results AS
SELECT nt.chr, nt.chrstart, nt.chrend
FROM (T1 exclusivejoin T2) nt;
```
```
T1 ~ `HumanMetaTracks`.`BAR_Gm12878_merged.bed`
T2 ~ `HumanMetaTracks`.`PRM_Gm12878_merged.bed`
```
###### Step 2
```sql
CREATE TRACK Step2Results AS
SELECT Step1Results.chr, Step1Results.chrstart, Step1Results.chrend
FROM   Step1Results, T3
WHERE  T3.feature = 'gene' AND
       (T3.attributes like '%level 1%' OR T3.attributes like '%level 2%') AND 
       distance(Step1Results, T3) < 10000;
```
```
T3 ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf`
```
###### Step 3
```sql
CREATE TRACK Step3Results AS
SELECT *
FROM Step1Results exclusivejoin Step2Results;
```

#### 3. Identify intergenic regions with active transcription factor binding
##### Technical Description
* Demonstrate selecting a list of tracks according to specied category and condition, taking union of multiple tracks as a temporary track
* Demonstrate taking result from a step as a temporary track used in subsequent steps
* Demonstrate the use of interval distance
* Demonstrate finding intervals in a track T1 that are far away from any interval in another track T2: first collect intervals in T1 that are not far away from one or more intervals in T2, then remove those collected intervals from T2

##### Biological Description
Identify transcription factor binding sites, in the form of 100bp bins, that are at least 10kb from any high-confidence annotated genes. This is another way to identify potential gene-distal regulatory regions when the binding-active regions and the promoter-proximal regulatory modules are not pre-defined and it is desirable to give 100bp bins as outputs for further analyses.
##### Detail
###### Step 1
```sql
FOR TRACK T IN (category = <track-category>, <track-selection-conditions>)
SELECT chr, chrstart, chrend, value
FROM   T
COMBINED WITH UNION ALL AS Step1Results;
```
```
track-category ~ 'SYDH TFBS'
<track-selection-conditions> ~ cell = 'GM12878' and fname like '%Pk%'
```
###### Step 2
```sql
CREATE TRACK Step2Results AS
SELECT nt.chr, nt.chrstart, nt.chrend
FROM  (project Step1Results on 
      generate bins with length 100 with vd_sum using EACH MODEL) nt
WHERE nt.value > 0;
```
###### Step 3
```sql
CREATE TRACK Step3Results AS
SELECT Step2Results.chr, Step2Results.chrstart, Step2Results.chrend
FROM   Step2Results, T
WHERE  T.feature = 'gene' AND (T.attributes LIKE '%level 1%' OR T.attributes like '%level 2%') AND
      distance(Step2Results, T) < 10000;
```
```
T ~ 'wgEncodeGencode'.'gencode.v19.annotation.gtf'
```
###### Step 4
```sql
CREATE TRACK Step4Results AS
SELECT *
FROM   coalesce (
       SELECT     nt1.chr, nt1.chrstart, nt1.chrend
       FROM       (Step2Results exclusivejoin Step3Results) nt1 ) nt2;
```


#### 4. Identify extensive regions with strong H3K27ac signals as potential super enhancers
##### Technical Description
* Demonstrate selecting a list of tracks according to specified category and condition, performing some operation on each selected track, integrating the results as a temporary track
* Demonstrate taking aggregation as interval field value

##### Biological Description
Identify regions, in the form of 2000bp bins, that overlap the binding peaks of at least 2 transcription factors. The average H3K27ac signal at each of the identified regions is then computed. Thresholding the resulting signals will give a list of regions with exceptionally strong H3K27ac signals, which could be potential super enhancers.
##### Detail
###### Step 1
```sql
FOR TRACK T IN (category = <track-category>, <track-selection-conditions>)
SELECT  nt.chr, nt.chrstart, nt.chrend, nt.value
FROM    (project T on
        generate bins with length 2000 with vd sum using EACH MODEL) nt
WHERE   nt.value > 0
COMBINED WITH UNION ALL AS Step1Results;
```
```
<track-category> ~ 'SYDH TFBS'
<track-selection-conditions> ~ cell = 'K562' and fname like '%Pk%'
```
###### Step 2
```sql
CREATE TRACK Step2Results AS
SELECT   chr, chrstart, chrend, COUNT(*) AS value
FROM     Step1Results
GROUP BY chr, chrstart, chrend;
```
###### Step 3
```sql
CREATE TRACK Step3Results AS
SELECT  chr, chrstart, chrend
FROM    Step2Results
WHERE   value > 2;
```
###### Step 4
```sql
CREATE TRACK Step4Results AS
SELECT  nt.chr, nt.chrstart, nt.chrend, nt.value
FROM    (project T on Step3Results with vd sum using EACH MODEL) nt;
```
```
T ~ `wgEncodeBroadHistone`.`wgEncodeBroadHistoneK562H3k27acStdSig.bigWig`
```
###### Step 5
```sql
CREATE TRACK Step5Results AS
SELECT  *
FROM    Step4Results
WHERE   value > 3;
```

#### 5. Identify promoters with differential protein binding, after adjusting for background signals
##### Technical Description
* Demonstrate the use of the strand information
* Demonstrate the use of mathematical operators, taking the results as interval fields, chrstart, chrend, value
* Demonstrate the use of union-all
* Demonstrate the use of the coincide-with operator
  
##### Biological Description
Identify genes with significant differential binding signals at their promoters in two different cell lines. In each cell line, the binding signals are computed by subtracting the ChIP-seq signals by the corresponding background signals obtained from experiments with only input DNA.  
##### Detail 
###### Step 1 
```sql
CREATE TRACK Step1Results AS
SELECT  chr, chrstart, chrend, strand
FROM    T1
WHERE   feature = ’gene’ AND
        attributes LIKE ’%gene type “protein coding”%’;
```
```
t1 ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf`
```
###### Step 2
```sql
CREATE TRACK Step2Results AS
SELECT  DISTINCT nt.chr, nt.chrstart, nt.chrend
FROM    (SELECT chr, chrstart-1500 AS chrstart, chrstart +500 AS chrend
        FROM    Step1Results
        WHERE   strand = ’+’
        UNION ALL
        SELECT  chr, chrend-500 AS chrstart, chrend +1500 AS chrend
        FROM    Step1Results
        WHERE   strand = ’-’) nt;
```
###### Step 3
```sql
CREATE TRACK Step3Results AS
SELECT  nt1.chr, nt1.chrstart, nt1.chrend, nt1.value - nt2.value as value
FROM    (project T2 on Step2Results with vd sum using EACH MODEL) nt1,
        (project T3 on Step2Results with vd sum using EACH MODEL) nt2
WHERE   nt1 coincides with nt2;
```
```
T2 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsGm12878JundIggrabSig.bigWig`
T3 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsGm12878InputStdSig.bigWig`
```
###### Step 4
```sql
CREATE TRACK Step4Results AS
SELECT  nt1.chr, nt1.chrstart, nt1.chrend, nt1.value - nt2.value as value
FROM    (project T 4 on Step2Results with vd sum using EACH MODEL) nt1,
        (project T 5 on Step2Results with vd sum using EACH MODEL) nt2
WHERE   nt1 coincides with nt2;
```
```
T4 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsK562JundIggrabSig.bigWig`
T5 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsK562InputStdSig.bigWig`
```
###### Step 5
```sql
CREATE TRACK Step5Results AS
SELECT  Step3Results.chr, Step3Results.chrstart, Step3Results.chrend,
        Step3Results.value/ nt.value as value
FROM    Step3Results,
        (SELECT chr, chrstart, chrend, value
         FROM   Step4Results
         WHERE  value != 0) nt
WHERE   Step3Results coincides with nt;
```
###### Step 6
```sql
CREATE TRACK Step6Results AS
SELECT  chr, chrstart, chrend
FROM    Step5Results
WHERE   value > 2;
```
###### Step 7
```sql
CREATE TRACK Step7Results AS
SELECT  *
FROM     (SELECT Step1Results.chr, Step1Results.chrstart, 
                 Step1Results.chrend, Step1Results.strand
          FROM   Step1Results,
                (SELECT chr, chrstart+1500 AS chrstart, 
                        chrstart+1500 AS chrend
                 FROM   Step6Results) nt1
          WHERE  Step1Results.strand = ’+’ AND nt1 is prefix of Step1Results
         UNION ALL
         (SELECT Step1Results.chr, Step1Results.chrstart, 
                 Step1Results.chrend, Step1Results.strand
          FROM   Step1Results,
                (SELECT chr, chrend-1500 AS chrstart, chrend-1500 AS chrend
                 FROM   Step6Results) nt2
          WHERE  Step1Results.strand = ’-’ AND nt2 is suffix of Step1Results) nt3;
```

#### 6. Use bi-directional transcription signals to detect potential enhancer RNAs
##### Technical Description
* Demonstrate the use of mathematical operators
* Demonstrate performing IntersectJoin on two tracks produced by sub-queries

##### Biological Description
Identify genomic regions with bi-directional transcription at their flanking regions, which could be potential enhancers producing enhancer RNAs (eRNAs).
##### Detail
###### Step 1
```sql
CREATE TRACK Step1Results AS
SELECT  chr, chrstart - 200 AS chrstart, chrend - 200 AS chrend
FROM    T1
WHERE   value > 2;
```
```
T1 ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqK562CellPapPlusRawSigRep1.bigWig`
```
###### Step 2
```sql
CREATE TRACK Step2Results AS
SELECT  chr, chrstart + 200 AS chrstart, chrend + 200 AS chrend
FROM    T2
WHERE   value > 2;
```
```
T2 ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqK562CellPapMinusRawSigRep1.bigWig`
```
###### Step 3
```sql
CREATE TRACK Step3Results AS
SELECT  *
FROM    Step1Results intersectjoin Step2Results;
```

# Comparison and source code
## Introduction
In addition to our **START** system, We have also implemented all the mentioned queries in python with two objectives.     
One objective is to validate the correctness of our ***START*** system, the other objective is to compare the execution time between python scripts and our ***START*** system.   
We have also used bedtools and online galaxy system to do the same queries, however, they can't handle some special operations, so we only implemented those simple queries which they can finish.   
***NA*** means these system can't do the operation. 
## Machine configuration
For **START**, we use a Hadoop cluster to execute these queries, we issue these queries from the website.
The cluster includes 17 machines, the hardware configuration of each machine is:     
CPU: Intel(R) Core(TM) i7-3770 CPU @ 3.40GHz   
Memory: 16GB   
Disk I/O Speed: 139.11 MB/sec  

For bedtools and python scripts, we use a single machine to execute the queries.     
The hardware configuration is:    
CPU: Intel(R) Core(TM) i7-3770 CPU @ 3.40GHz   
Memory: 16GB   
Disk I/O Speed: 156.89 MB/sec   

For Galaxy system, We use the online website.
## The comparison table
Query | START | Bedtools | Python | Galaxy |
:---: | :---: | :---: | :---: | :---: |
SQ1 | 207 | 406.74 | 1171.01 | NA |
SQ2 | 50 | 134.59 | 184.46  | NA |
SQ3 | 39 | 0.04 | 0.34 | 23 |
SQ4 | 47 | 21.29 | 42.47 | 408 |
SQ5 | 52 | 6.66 | 125.36 | 270 |
SQ6 | 46 | 0.04 | 20.94 | NA |
SQ7 | 31 | 5.70 | 4.84 | 44 |
SQ8 | 33 | 2.09 | 3.29 | 30 |
CQ1 | 86 | NA | 36.40 | NA |
CQ2 | 300 | NA | 7.18 | NA |
CQ3 | 1340 | NA | 84.15 | NA |
CQ4 | 1680 | 262.35 | 420.45 | NA |
CQ5 | 360 | NA | 2887 | NA |
CQ6 | 119 | 206.52 | 482.84 | NA |

## Source code
The source code for python scripts and bedtools commands can be downloaded [here](https://github.com/stql/start/tree/master/for-download/comparison).   
For the workflow of online galaxy system, we can import it from [here](https://usegalaxy.org/u/rushui/w/startworkflow) 
