# bigBed
chr | chrstart | chrend | name | score | strand | signalvalue | exoncount | constitutiveexons | 
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | string | float | int | int | 
# bigWig
chr | chrstart | chrend | value | 
:---: | :---: | :---: | :---: | 
string | int | int | float |
# narrowPeak
chr | chrstart | chrend | name | score | strand | value | pvalue | qvalue | peak | 
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | string | float | float | float | int | 
# broadPeak
chr | chrstart | chrend | name | score | strand | value | pvalue | qvalue | 
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | string | float | float | float | 
# gtf
## wgEncodeGencode
chr | source | feature | chrstart | chrend | score | strand | frame | attributes | 
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
string | string | string | int | int | int | string | int | string | 
# bed
## fantom_five
chr | chrstart | chrend | name | score | strand | 
:---: | :---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | string | 
## wgEncodeUwRepliSeq wgEncodeBroadHmm
chr | chrstart | chrend | name | score | strand | thickstart | thickend | itemrgb | 
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | string | int | int | string |
## wgEncodeUmassDekker5C wgEncodeGisChiaPet
chr | chrstart | chrend | name | score | strand | thickstart | thickend | itemrgb | blockcount | blocksizes | blockstarts | 
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | string | int | int | string | int | string | string | 
## wgEncodeOpenChromSynth
chr | chrstart | chrend | name | score | strand | thickstart | thickend | itemrgb | pvalue | dnasesignal | dnasepvalue | fairesignal | fairepvalue | polIIsignal | polIIpvalue | ctcfsignal | ctcfpvalue | cmycsignal | cmycpvalue | occode | 
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | string | int | int | string | float | float | float | float | float | float | float | float | float | float | float | int | 
# bedRnaElements
chr | chrstart | chrend | name | score | strand | level | signif | score2 | 
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | string | float | float | int | 
# shortFrags
chr | chrstart | chrend | name | score | strand | length | numunique | numreads | minseqcount | maxseqcount | aveseqcount | firstseqcount | medseqcount | thirdseqcount | minreadcount | maxreadcount | avereadcount | firstreadcount | medreadcount | thirdreadcount | numregions | regstart | reglength | seqcount | regcount | sumcount | 
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | string | int | int | int | int | int | float | int | int | int | int | int | float | int | int | int | int | string | string | string | string | int | 
# wig
chr | chrstart | chrend | value | 
:---: | :---: | :---: | :---: | 
string | int | int | float |
# txt
## snp
chr | chrstart | chrend | name | score | strand | refncbi | refucsc | observed | moltype | class | valid | avhet | avhetse | func | loctype | weight | exceptions | submittercount | submitters | allelefreqcount | alleles | allelens | allelefreqs | bitfields | 
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | string | string | string | string | string | string | string | float | float | string | string | int | string | int | string | int | string | string | string | string | 
## conservation
chr | chrstart | chrend | name | score | 
:---: | :---: | :---: | :---: | :---: | 
string | int | int | string | int | 
