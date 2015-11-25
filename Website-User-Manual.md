# Table of Contents
[User account](#user-account)
* [Registration](#registration)

[Query](#query)
* [For all users](#for-all-users)
 * [Input a query](#input-a-query)
 * [View and Download query results](#view-and-download-query-results)
 * [Load a query shared by other users](#load-a-query-shared-by-other-users)
* [Only for logged in users](#only-for-logged-in-users)
 * [Rerun a query](#rerun-a-query)
 * [Share and Unshare a query](#share-and-unshare-a-query)
   * [Share](#share)
    * [Unshare](#unshare)

[Tracks](#query)
* [For all users](#for-all-users)
 * [Insert the name of a track](#insert-the-name-of-a-track)
 * [Search for a track](#search-for-a-track)
* [Only for logged in users](#only-for-logged-in-users)
 * [Upload private tracks](#upload-private-tracks)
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

[Comparison with other tools](#comparison-with-other-tools)
* [Introduction](#introduction)
* [Machine configuration](#machine-configuration)
* [The comparison table](#the-comparison-table)
* [Source code for other tools](#source-code-for-other-tools)

# User account
## Registration
If you only want to use our pre-loaded data to do the analysis, you don't need to register, however, if you want to
* manage your query histories
* upload your own track files for analysis

you need to [register](http://stql.cs.hku.hk:9999/stql/users/sign_up) an account first.  

# Query
## For all users
### Input a Query  
In the input box, type your STQL query, give it a name(***must***), then click **Submit**.

### View and Download query results
After inputting the query, wait until it finished, on the result page, there are **Preview**, **Plain text** links.  
* **Preview**: Only displays partial result
* **Plain text**: Download the total result by clicking it

### Load a query shared by other users
If you received an URL sent by other user in your email, just access it directly.

## Only for logged in users
### Rerun a query
On `My Queries` page, find the past query you want to rerun, first click the green icon to expand query item, then click the link near the **Token:**.

### Share and Unshare a query
#### Share
On **My Queries** page, there is a column called **Shared**. The defalt value is `False`, click it, the value will turn to `True`, then click the token next to it, you will be redirected into a new page with the query already prepared. You can send the URL of the new page to other people, they can access it directly without login.
#### Unshare
If you want to cancel the sharing later, just click `True`, it will become `False`, you cancelled sharing this query, if other people still use the previous URL to access it, the web page will display `Invalid token`.  

# Tracks
## For all users
### Insert the name of a track
We provide a convenient way to input the long track name.  
Suppose we want to issue a query on the track `snp135Common` under `dbSNP`, we can first input the query
```sql
select * from T limit 10;
```
into the text box.
Now we put the cursor next to the character **T**, delete it. We then click `dbSNP` from left side, many tracks are displayed below the text-box. We then type `135com` in the search box, there will be only one track listed, click it, it will be inserted in the query automatically. Now the query is:
```sql
select * from  `snp`.`snp135Common`  limit 10;
```
`snp` is the internal name of `dbSNP`, and in the following sample queries, we only give the internal category and track name. For convenience, we provide a mapping table to show the relation between displayed and internal name.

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

We will always use this method to insert tracks through the whole page.

### Search for a track
There is a search box under the query box on the page, type some characters there to filter the listed tracks.

## Only for logged in users
### Upload private tracks
Bed, wig and bedGraph formats are accepted currently. So the file extenstion must be `.bed`, `.wig` or `.bedgraph`.  
After logged in, click **Manage Tracks**, then click `Upload Track` button.
Please read the instruction carefully on that page.

### Use private tracks
All the successfully uploaded tracks will be displayed on the left side of the homepage like other pre-loaded data, you can click them to insert the track name as you did on other tracks.

### Manage private tracks
Still on **Manage Tracks** page, you can **Delete** or **Rename** the uploaded tracks.

# STQL
## Language specification
STQL means Signal Track Query Language, it is SQL-like, please refer to this [Language Specification](https://github.com/stql/start/blob/master/for-download/stql.pdf) for detail.
## Sample Queries
Apart from copy the queries from this page, the sample queries are also provided in the `Other's Queries` from our site, by clicking the token of the query, you will be redirected to the submission page with the query already been input, just give this query a name, say `test`, then click `Submit`, the sample query starts running.

### Simple Queries

#### 1. Compute total signal at each bin across the whole genome
##### Technical Description
Demonstrate the projection of one track onto a virtual track
##### Biological Description
Compute the average H3K4me1 signal for each 100bp bin across the whole genome, for identifying potential enhancer sites
##### Detail
We use `each` as the value model, and `vd_sum` as the value derivation method, according to our STQL language specification, we should write a query like this:
```sql
SELECT *
FROM   (project T on generate bins with length 100 with vd_sum using EACH MODEL) Ntint
WHERE  Ntint.value > 0;
```
Example of real data:
```
T: `wgEncodeBroadHistone`.`wgEncodeBroadHistoneGm12878H3k04me1StdSigV2.bigWig`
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
        WHERE   feature = 'gene') Ntint1
        with vd_avg using EACH MODEL) Ntint2
WHERE   Ntint2.value > 0;
```
Example of real data:
```
T1: `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqGm12878CellTotalPlusRawSigRep1.bigWig`
T2: `wgEncodeGencode`.`gencode.v19.annotation.gtf`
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
Example of real data:
```
T1: `wgEncodeSydhHistone`.`wgEncodeSydhHistoneHct116H3k04me1UcdPk.narrowPeak`
T2: `wgEncodeSydhHistone`.`wgEncodeSydhHistoneHct116H3k27acUcdPk.narrowPeak`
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
        WHERE   feature = 'gene' AND
                attributes LIKE '%gene type "protein coding"%' AND
                (attributes LIKE '%level 1%' OR attributes LIKE '%level 2%')
        ) Ntint;
```
Example of real data:
```
T1: `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqGm12878CellTotalPlusRawSigRep1.bigWig`
T2: `wgEncodeGencode`.`gencode.v19.annotation.gtf`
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
        WHERE   value > 2) Ntint
        with vd_avg using EACH MODEL;
```
Example of real data:
```
T:  `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqGm12878CellTotalPlusRawSigRep1.bigWig`
```

#### 6. Identify pairs of overlapping regions from two signal tracks
##### Technical Description
Demonstrate the use of location comparison operators
##### Biological Description
Identify regions with binding peaks of different transcription factors, which can be used to identify functionally related factors
##### Detail
```sql
SELECT  *
FROM    T1 Tint1, T2 Tint2
WHERE   Tint1 overlaps with Tint2 ;
```
Example of real data:
```
T1: `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsHelas3CfosStdPk.narrowPeak`
T2: `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsHelas3CjunIggrabPk.narrowPeak`
```

#### 7. Select annotated genes longer than a given length
##### Technical Description
Demonstrate the use of interval lengths
##### Biological Description
Identify all annotated genes longer than a certain length
##### Detail
```sql
SELECT  *
FROM    T Tint
WHERE   feature = 'gene' AND length(Tint) > 1000;
```
Example of real data:
```
T1: `wgEncodeGencode`.`gencode.v19.annotation.gtf`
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
WHERE   feature = 'gene' AND attributes NOT LIKE '%gene_type "protein_coding"%';
```
Example of real data:
```
T1: `wgEncodeGencode`.`gencode.v19.annotation.gtf`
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
###### Step 2
```sql
SELECT *
FROM   discretize Step1Results with vd_sum using EACH MODEL;
```
Example of real data:
```
track-category: 'SYDH TFBS'
<track-selection-conditions>: cell = 'GM12878' and fname like '%Pk%'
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
SELECT NtintA.chr, NtintA.chrstart, NtintA.chrend
FROM (T1 exclusivejoin T2) NtintA;
```
###### Step 2
```sql
CREATE TRACK Step2Results AS
SELECT NtintB.chr, NtintB.chrstart, NtintB.chrend
FROM   Step1Results NtintB, T3 Tint3
WHERE  Tint3.feature = 'gene' AND
       (Tint3.attributes LIKE '%level 1%' OR Tint3.attributes LIKE '%level 2%') AND
       distance(NtintB, Tint3) < 10000;
```
###### Step 3
```sql
SELECT *
FROM Step1Results exclusivejoin Step2Results;
```
Example of real data:
```
T1: `HumanMetaTracks`.`BAR_Gm12878_merged.bed`
T2: `HumanMetaTracks`.`PRM_Gm12878_merged.bed`
T3: `wgEncodeGencode`.`gencode.v19.annotation.gtf`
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
###### Step 2
```sql
CREATE TRACK Step2Results AS
SELECT NtintA.chr, NtintA.chrstart, NtintA.chrend
FROM  (project Step1Results on
      generate bins with length 100 with vd_sum using EACH MODEL) NtintA
WHERE NtintA.value > 0;
```
###### Step 3
```sql
CREATE TRACK Step3Results AS
SELECT NtintB.chr, NtintB.chrstart, NtintB.chrend
FROM   T1 Tint1, Step2Results NtintB
WHERE  Tint1.feature = 'gene' AND (Tint1.attributes LIKE '%level 1%' OR Tint1.attributes like '%level 2%') AND
      distance(Tint1, NtintB) < 10000;
```
###### Step 4
```sql
SELECT *
FROM   coalesce (
       SELECT     NtintC.chr, NtintC.chrstart, NtintC.chrend
       FROM       (Step2Results exclusivejoin Step3Results) NtintC ) NtintD;
```
Example of real data:
```
track-category: 'SYDH TFBS'
<track-selection-conditions>: cell = 'GM12878' and fname like '%Pk%'
T1: 'wgEncodeGencode'.'gencode.v19.annotation.gtf'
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
SELECT  NtintA.chr, NtintA.chrstart, NtintA.chrend, NtintA.value
FROM    (project T on
        generate bins with length 2000 with vd_sum using EACH MODEL) NtintA
WHERE   NtintA.value > 0
COMBINED WITH UNION ALL AS Step1Results;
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
SELECT  NtintB.chr, NtintB.chrstart, NtintB.chrend, NtintB.value
FROM    (project T on Step3Results with vd_sum using EACH MODEL) NtintB;
```
###### Step 5
```sql
SELECT  *
FROM    Step4Results
WHERE   value > 3;
```
Example of real data:
```
<track-category>: 'SYDH TFBS'
<track-selection-conditions>: cell = 'K562' and fname like '%Pk%'
T: `wgEncodeBroadHistone`.`wgEncodeBroadHistoneK562H3k27acStdSig.bigWig`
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
WHERE   feature = 'gene' AND
        attributes LIKE '%gene type "protein coding"%';
```
###### Step 2
```sql
CREATE TRACK Step2Results AS
SELECT  DISTINCT NtintA.chr, NtintA.chrstart, NtintA.chrend
FROM    (SELECT chr, chrstart-1500 AS chrstart, chrstart +500 AS chrend
        FROM    Step1Results
        WHERE   strand = ’+’
        UNION ALL
        SELECT  chr, chrend-500 AS chrstart, chrend +1500 AS chrend
        FROM    Step1Results
        WHERE   strand = ’-’) NtintA;
```
###### Step 3
```sql
CREATE TRACK Step3Results AS
SELECT  NtintB.chr, NtintB.chrstart, NtintB.chrend, NtintB.value - NtintC.value as value
FROM    (project T2 on Step2Results with vd_sum using EACH MODEL) NtintB,
        (project T3 on Step2Results with vd_sum using EACH MODEL) NtintC
WHERE   NtintB coincides with NtintC;
```
###### Step 4
```sql
CREATE TRACK Step4Results AS
SELECT  NtintD.chr, NtintD.chrstart, NtintD.chrend, NtintD.value - NtintE.value as value
FROM    (project T4 on Step2Results with vd_sum using EACH MODEL) NtintD,
        (project T5 on Step2Results with vd_sum using EACH MODEL) NtintE
WHERE   NtintD coincides with NtintE;
```
###### Step 5
```sql
CREATE TRACK Step5Results AS
SELECT  NtintF.chr, NtintF.chrstart, NtintF.chrend,
        NtintF.value/NtintG.value as value
FROM    Step3Results NtintF,
        (SELECT chr, chrstart, chrend, value
         FROM   Step4Results
         WHERE  value != 0) NtintG
WHERE   NtintF coincides with NtintG;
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
SELECT  *
FROM     (SELECT NtintH.chr, NtintH.chrstart,
                 NtintH.chrend, NtintH.strand
          FROM   Step1Results NtintH,
                (SELECT chr, chrstart+1500 AS chrstart,
                        chrstart+1500 AS chrend
                 FROM   Step6Results) NtintI
          WHERE  NtintH.strand = '+' AND NtintI is prefix of NtintH
         UNION ALL
         (SELECT NtintJ.chr, NtintJ.chrstart,
                 NtintJ.chrend, NtintJ.strand
          FROM   Step1Results NtintJ,
                (SELECT chr, chrend-1500 AS chrstart, chrend-1500 AS chrend
                 FROM   Step6Results) NtintK
          WHERE  NtintJ.strand = '-' AND NtintK is suffix of NtintJ) NtintL;
```
Example of real data:
```
T1 ~ `wgEncodeGencode`.`gencode.v19.annotation.gtf`
T2 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsGm12878JundIggrabSig.bigWig`
T3 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsGm12878InputStdSig.bigWig`
T4 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsK562JundIggrabSig.bigWig`
T5 ~ `wgEncodeSydhTfbs`.`wgEncodeSydhTfbsK562InputStdSig.bigWig`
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
###### Step 2
```sql
CREATE TRACK Step2Results AS
SELECT  chr, chrstart + 200 AS chrstart, chrend + 200 AS chrend
FROM    T2
WHERE   value > 2;
```
###### Step 3
```sql
SELECT  *
FROM    Step1Results intersectjoin Step2Results;
```
Example of real data:
```
T1 ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqK562CellPapPlusRawSigRep1.bigWig`
T2 ~ `wgEncodeCshlLongRnaSeq`.`wgEncodeCshlLongRnaSeqK562CellPapMinusRawSigRep1.bigWig`
```

# Comparison with other tools
## Introduction
In order to verify our system's correctness and compare the running time, we have also done these tasks by using other tools. Other tools include [bedtools](http://bedtools.readthedocs.org/en/latest/), python scripts written by us and [online Galaxy system](https://usegalaxy.org/).
However, there are some special tasks that can't be finished by other tools easily, for this case, we use ***NA*** to indicate it in the following table.  

## Machine configuration
For **START**, we deploy it in our Hadoop cluster and issue the queries from out website.  
The cluster includes 17 machines, the hardware configuration for each machine is:
CPU: Intel(R) Core(TM) i7-3770 CPU @ 3.40GHz
Memory: 16GB
Disk I/O Speed: 139.11 MB/sec  

For bedtools and python scripts, we use a single machine to to these tasks.
The hardware configuration is:
CPU: Intel(R) Core(TM) i7-3770 CPU @ 3.40GHz
Memory: 16GB
Disk I/O Speed: 156.89 MB/sec

For Galaxy system, We use the [online website](https://usegalaxy.org/).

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

## Source code for other tools
The source code for python scripts and bedtools commands can be downloaded [here](https://github.com/stql/start/tree/master/for-download/comparison).
For the workflow of online galaxy system, we can import it from [here](https://usegalaxy.org/u/rushui/w/startworkflow)
For the HCC related file mentioned in our paper, please download it from [here]  
(https://github.com/stql/start/raw/master/for-download/STQL_HCC_Diff_Methyl_files.zip)
