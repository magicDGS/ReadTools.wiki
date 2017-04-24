# Distmap description
[Distmap (Pandey & Schlötterer 2013)](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0072614) is a wrapper around different mappers for distributed computation using Hadoop. The input for this tool is a modified FASTQ format which is writen in HDFS to save space and to distribute easily pair-end reads. It is a tab-delimited format with
the following fields:

1. Read name with '@' symbol included.
2. Read sequence.
3. Read quality.
4. Second read sequence (if pair-end).
5. Second read quality (if pair-end).

# Limitations and _ReadTools_ solution

There are several limitations in the current implementation (24/04/2017) of this software:

* _Distmap_ is only able to upload FASTQ files, and only split files for pair-end data. _ReadTools_ provides a framework to upload any kind of format, which it is used to allow SAM/BAM/CRAM files upload.
* _Distmap_ loses barcode information from SAM/BAM/CRAM files. As any other FASTQ-based file format, the information in the SAM tags is removed if it is not contained in the read name. _ReadTools_ discourage the storage of information in the read name and proposes an standard SAM format for barcode information, and thus any kind of compatible read sources is handled accordingly when converting to the FASTQ-like Distmap format.
* _Distmap_ converts and writes the input into the local filesystem, and then the file is transfer to HDFS. This two-step behavior slow down the processing by parsing two files and use twice the amount of disk space (in the local filesystem and HDFS). _ReadTools_ change this into a one-step processing, by reading the local file and convert it internally and allowing to write down the output directly into HDFS.

# Distmap-related tools

In _ReadTools_, the following tools are related with the _Distmap_ software:

* [[ReadsToDistmap]]: converts any kind of read source into the Distmap format. The tool could output directly into HDFS to avoid local disk overhead.