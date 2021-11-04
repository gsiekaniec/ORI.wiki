# Query the index with long reads (fastq files)

## 1) Deletion of poor quality reads (not mandatory)

If you have enough reads, the first step is to pre-process these reads to keep those (1) of better quality which allows to be less biased by sequencing errors and (2) of smaller size because less informative due to their short length:

	ORI.py suppr_bad_reads -fq fastq -q min_quality_value -l min_length_value

<details><summary>Parameters</summary>

| Parameters | Description | Required |
|----------|:-------------:|------:|
| -fq/--fastq | fastq file. | Yes |
| -q/--qualityMin | Minimum quality (Phred score) threshold to save a read. | No. Default: 9 |
| -l/--lengthMin | minimum length threshold to save a read. | No. Default: 2000 |
| --gzip | use of compressed fastq: fastq.gz. | No |

</details>

## 2) Query part and construction of the \{*Strains* x *Reads*\} matrix 

As we show in the publication [4](https://github.com/gsiekaniec/test_wiki/wiki), ORI's identification  is better with 4000 reads than with 16000 due to noise related to sequencing errors. It is therefore advisable to reduce the number of reads with for example:

	head -n 16000 fastq_file_better_than_number.fastq > fastq_file_4000_reads.fq

----

<p align="center">
  <img src="https://github.com/gsiekaniec/ORI/blob/dev/img/Query_index.png" alt="BF creation" width="700"/>
</p>

Then we can start assigning reads to the strains by querying the index:

	howdesbt queryQ --sort --qgram=path/to/seedfile.txt --tree=path/to/howde.sbt --threshold=0.5  fastq_file_4000_reads > path/to/results_howde.txt

<details><summary>Parameters</summary>

| Parameters | Description | 
|----------|:-------------:|
| --sort | sort matched leaves by the number of query qgrams present, and report the number of qgrams present. |
| --qgram | file containing the used spaced seed. It's a text file containing the seed used on the first line (here 111111001111111). |
| --tree | name of the tree toplogy file (howde.sbt). |
| --threshold | fraction of query qgrams that must be present in a leaf to be considered as a match; this must be between 0 and 1. |

</details>

The results of the assignment are then reformatted as a matrix \{*Strains* x *Reads*\}:

	ORI.py matrix -f path/to/results/from/HowDeSBT -l path/to/leafname/or/leafname_merge -o path/to/results/matrix.tsv

<details><summary>Parameters</summary>

| Parameters | Description | Required |
|----------|:-------------:|------:|
| -f/--file | Results file from HowDe output. | Yes |
| -l/--list_name |  list of the bloom filters names (one per line) in the same order than in the matrix. | Yes |
| -out/--output | output {strains x reads} matrice file.. | No. Default: matrice.tsv |

</details>