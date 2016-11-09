# Simulome

**October 21, 2016**  
**Version:** 1.0.0  
**Author:** Adam Price  
**Maintainer:** Adam Price  
**Contact:** <price0416@gmail.com>  
**Copyright:** Adam Price, 2016  
**License:** MIT  



Simulome provides a powerful and easy to use tool for creating pseudo-genomes and mutated variants for prokaryotes.  Simulome makes it possible to create genomes based on any bacterial species, while controlling for a variety of factors.  Furthermore, it provides a range of options that can be used in combination to create mutated variants of the simulated genome, which allows for controlled testing of specific genomic conditions.  Simulome can be used in combination with reads generated from next-generation sequencing platforms or alternatively with NGS read simulation packages.  

Simulome takes an existing genome and the corresponding annotation information for that genome and samples a subset of the genes to use as a simulated genome.  Sampling is performed based read length and genes are selected to approximate a normal distribution of read lengths.  An initial simulation is created by using these sampled genes in conjunction with non-duplicating intergenic regions, whose properties can be specified by the user.  Once the initial genome is simulated, a variant genome can be simulated to meet desired specifications.  Three run modes are available and can be used in any combination to produce variants of the simulated genome containing SNPs, indels, and/or duplicate regions.  Additional optional arguments are available to allow direct control over selection criteria and genomic structure. The resulting simulations will each be provided as a FASTA nucleotide file and a GTF/GFF3 annotation file.

Simulome can be used in combination with read simulators such as [ART](https://www.niehs.nih.gov/research/resources/software/biostatistics/art/) to create completely controlled simulations. 

![](http://i.imgur.com/UxW98qJ.png)
For example, how SNPs influence read alignment of various lengths can be simulated as shown in the following plot.  The above data was simulated using Simulome and Art, and shows how read alignment performs for a correct (Native) or mutated (Heterologous) genome.    

## Dependencies
Simulome was developed in a linux/unix environment and requires the following libraries for proper functionality.  
•	Python 2.7.2  
•	Biopython 1.6.1+  
•	BLAST 2.3.0+   



**Usage:**  
_python simulome.py -f \<genome.fasta\> -a \<genome.gff\> -o \<destination\> \<RUN MODE\>  \<OPTIONAL ARGUMENTS\>_

For detailed usage instructions, please see the [Simulome manual](https://github.com/price0416/Simulome/raw/master/Manual.pdf).


### Examples
* Simulate a genome based on e.coli containing 100 genes, output files to a folder called ecoli_simulation/.  
    > _python simulome.py -f ecoli_genome.fasta -a ecoli_anno.gtf -o ecoli_simulation -g 100_  

* Simulate a genome based on e.coli containing 500 genes, and a variant of the simulated genome in which each gene contains 10 SNPs, output to a folder called ecoli_simulation/.  
    > _python simulome.py -f ecoli_genome.fasta -a ecoli_anno.gtf -o ecoli_simulation -g 500 --snp TRUE –s 10_  

* Simulate a genome based on e.coli containing 500 genes, and a variant of the simulated genome in which each gene contains 10 SNPs that are concentrated in 50 base pair windows, output to a folder called ecoli_simulation/.  
    > _python simulome.py -f ecoli_genome.fasta -a ecoli_anno.gtf -o ecoli_simulation -g 500 --snp TRUE –s 10  -w 50_  

* Simulate a genome based on e.coli containing 100 genes, and a variant of the simulated genome in which each gene contains an insertion event of length 100, output files to a folder called ecoli_simulation/.  
    > _python simulome.py -f ecoli_genome.fasta -a ecoli_anno.gtf -o ecoli_simulation -g 100 --indel 1 –n 100_  

* Simulate a genome based on e.coli containing 100 genes, and a variant of the simulated genome in which each gene contains an insertion event of length 100, and two deletion events of length 25, output files to a folder called ecoli_simulation/.  
    > _python simulome.py -f ecoli_genome.fasta -a ecoli_anno.gtf -o ecoli_simulation -g 100 --indel 3 –n 100 –m 25 –d 2_  

* Simulate a genome based on e.coli containing 100 genes, and a variant in which 10% of the genome is duplicated, output files to a folder called ecoli_simulation/.  
    > _python simulome.py -f ecoli_genome.fasta -a ecoli_anno.gtf -o ecoli_simulation -g 100 --duplicate TRUE  –c 10_  

* Simulate a genome based on e.coli containing 100 genes, with a variant genome in which each gene contains 5 SNPs, an insertion of length 500, a deletion of length 100, 10% genome duplication, and random intergenic region lengths. Output files to a folder called ecoli_simulation/.  
    > _python simulome.py -f ecoli_genome.fasta -a ecoli_anno.gtf -o ecoli_simulation -g 100 --snp TRUE –s 5 --indel 3 –n 500 –m 100 --duplicate TRUE –c 10_   


### License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
