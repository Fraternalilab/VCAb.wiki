![supp-data_collect_pipline](https://github.com/Fraternalilab/VCAb/assets/72282302/ecdfba44-dbcd-4e37-8a4d-adc46607c50b)

The process of the assembling of antibody structural space in VCAb is shown above. Please notice all the structures are __experimental__ structures containing __both V and C regions__. During this process, several data sources/tools are applied:
1. <a href="#pdb">PDB (Protein Data Bank)</a>
1. <a href="#anrci_vc">ANARCI_vc </a>
1. <a href="#imgt">IMGT</a>
1. <a href="#blast">BLAST</a>
1. <a href="#popscomp">POPScomp</a>
1. <a href="#mut_scan">Mutational scanning tools</a>


<a name="pdb" />

## PDB (Protein Data Bank)

PDB ([Berman et al., 2003](https://www.nature.com/articles/nsb1203-980)) is the data source for sequences and structures of antibodies. All the protein sequences are downloaded from [worldwide PDB arcive](https://www.wwpdb.org/ftp/pdb-ftp-sites),then antibody sequences are identified from them using [ANARCI_vc](https://github.com/Fraternalilab/ANARCI_vc). Structures of antibodies are downloaded using the modified shell script originally provided by [RCSB PDB](https://www.rcsb.org/docs/programmatic-access/batch-downloads-with-shell-script).

<a name="anarci_vc" />

## ANARCI_vc

[ANARCI_vc](https://github.com/Fraternalilab/ANARCI_vc) is a package modified from [ANARCI](https://github.com/oxpig/ANARCI) to enable both V and C numbering.

<a name="imgt" />

## IMGT

IMGT (link [here](https://www.imgt.org/),[Kaas et al.,2004](https://academic.oup.com/nar/article/32/suppl_1/D208/2505196),[Ehrenmann and Lefranc,2011](https://pubmed.ncbi.nlm.nih.gov/21632774/)) serves as the data source for reference sequences due to its detailed information of alleles for different chain types, in the BLAST process for the identification of isotype, light chain type, and structural coverage.

The alleles downloaded from IMGT are collapsed based on if they have the same amino acid sequence. These unique allele amino acid sequences are collected into a fasta file(Please check them for details: [unique H alleles](https://github.com/Fraternalilab/VCAb/blob/main/seq_db/ref_db/ch_db/all_species_unique_CH_alleles.fasta), [unique L alleles](https://github.com/Fraternalilab/VCAb/blob/main/seq_db/ref_db/cl_db/all_species_unique_CL_alleles.fasta)). These unique sequences form a customized BLAST database for VCAb sequences to blast against.

<a name="BLAST" />

## BLAST

[BLAST Command Line](https://www.ncbi.nlm.nih.gov/books/NBK279690/) is used to BLAST VCAb sequences against databases containing reference sequences, in order to identify the isotypes, light chain types and structural coverage of antibodies.

<a name="POPScomp" />

## POPScomp

POPScomp is used to identify the CH1-CL interface residues. ([POPScomp github](https://github.com/Fraternalilab/POPScomp), Publication: [Kleinjung and Fraternali, 2005](https://academic.oup.com/nar/article/33/suppl_2/W342/2505456))

<a name="mut_scan" />
## Mutational scanning tools
Please check [[In silico mutational scanning profile]]

