For each genome, SynerClust requires a **sequence fasta** file as well as an **annotation GFF** file. SynerClust also requires a **phylogenetic tree in Newick format** to know in which order to calculate orthologs.

The paths to the fasta and GFF files have to be written in a simple text file (which we'll call data catalog) following the format given in the example:
<pre><code>//
Genome	Esch_coli_H296
Sequence	Esch_coli_H296/Esch_coli_H296.fasta
Annotation	Esch_coli_H296/Esch_coli_H296_PRODIGAL_2.annotation.gff3
//
Genome	Esch_coli_H378_V1
Sequence	Esch_coli_H378_V1/Esch_coli_H378_V1.fasta
Annotation	Esch_coli_H378_V1/Esch_coli_H378_V1_PRODIGAL_2.annotation.gff3
//</code></pre>

The "Genome" line indicates the name SynerClust will look for in the Newick tree to match. The paths given in "Sequence" and "Annotation" can be either absolute paths, or paths relative to where the data catalog is located.

An optional line that can be added is "transl_table" for the [translation table, or genetic code](https://www.ncbi.nlm.nih.gov/Taxonomy/Utils/wprintgc.cgi),  to use as SynerClust needs to translate the DNA sequences to amino acid sequences.

If you wish to not use synteny information, you can alternatively specify a protein fasta file with "Peptide" in lieu of both "Sequence" and "Annotation".