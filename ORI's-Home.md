# <img src="https://github.com/gsiekaniec/ORI/blob/dev/img//ORI.png" alt="ORI" width="3000"/>

----

**ORI** (Oxford nanopore Reads Identification) is a software program that uses long nanopore reads to identify bacterial isolates or small mixtures of bacterial strains present in a sample.

There are three sub-parts in ORI:
1. [The creation of the index](https://github.com/gsiekaniec/ORI/wiki/1\)-Index-creation) containing the reference genomes of the interest species.
2. [The query of the index](https://github.com/gsiekaniec/ORI/wiki/2\)-Query) with long reads.
3. [The identification of the strain(s)](https://github.com/gsiekaniec/ORI/wiki/3\)-Identification) present in the sample from the results of the query.

----

The index is based on the structure implemented in [HowDeSBT](https://github.com/medvedevgroup/HowDeSBT) modified to (1) use q-grams (words from spaced seeds) instead of k-mers and (2) merge the genomes of closely related strains.

As previously said, we replaced k-mers by q-grams. To get q-grams we use a spaced seeds which introduce don’t care positions in k-mers that won’t be disturbed by sequencing errors. To select the best seed pattern for classification of long reads we used the [iedera](https://github.com/laurentnoe/iedera) software [2][3]. The best seed for our classification tools seems to be the following: size 15 and weight 13, 111111001111111. This seed is then applied to words of size 15 resulting in q-grams used instead of k-mers. 

The `seedfile.txt` can be found in the [seed](https://github.com/gsiekaniec/ORI/tree/master/seed) directory of ORI.
You can also create the file `seedfile.txt` in the directory of your choice and modify the seed used:
	
	cd path/to/repertory
	touch seedfile.txt
	echo "111111001111111" > seedfile.txt

A preconstructed indexes containing 77 strains of *Streptococcus thermophilus* are available in the ORI github in the directory: [preconstructed_indexes](https://github.com/gsiekaniec/ORI/tree/master/preconstructed_indexes).\
This index is linked to publication [4] but is already obsolete in view of the advances in the sequencing of the genomes of this species. 

<sub>1. Robert S Harris and Paul Medvedev, Improved representation of sequence bloom trees, Bioinformatics, btz662 <10.1093/bioinformatics/btz662>

<sub>2. Noe L., Best hits of 11110110111: model-free selection and parameter-free sensitivity calculation of spaced seeds, Algorithms for Molecular Biology, 12(1). 2017 <http://doi.org/10.1186/s13015-017-0092-1> 

<sub>3. Kucherov G., Noe L., Roytberg, M., A unifying framework for seed sensitivity and its application to subset seeds, Journal of Bioinformatics and Computational Biology, 4(2):553-569, 2006 <http://doi.org/10.1142/S0219720006001977> 

<sub>4. Siekaniec, G. et al. (2021). “Identification of Isolated or Mixed Strains from Long Reads: A Challenge met on Streptococcus thermophilus Using a MinION Sequencer”. In: Microbial Genomics. Accepted paper awaiting publication. 

----
## Complete ORI pipeline

<p align="center">
  <img src="https://github.com/gsiekaniec/ORI/blob/dev/img/ORI_all.png
" alt="ORI-pipeline" width="900"/>
</p>

----

## Installation

The easiest way to install ORI is through [conda](https://github.com/gsiekaniec/ORI/tree/master/conda).


	conda create -p ori_env
	conda activate ori_env
	conda install -c gsiekaniec -c conda-forge ori

----

<p align="center">
<img style="float: right;" src="https://github.com/gsiekaniec/ORI/blob/dev/img/Logo.png" alt="ORI" width="100"/><br>
<b>How to cite ORI:</b><br>
<a style="float: center;" href="https://doi.org/10.1099/mgen.0.000654">Siekaniec, G. et al. (2021). “Identification of isolated or mixed strains from long reads: a challenge met on Streptococcus thermophilus using a MinION sequencer”. In: Microbial Genomics, 7.11. Publisher: Microbiology Society, p. 000654.</a>
</p>

----



