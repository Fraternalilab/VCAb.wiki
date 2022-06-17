[[images/generation_flow_chart.png]]
The process of the generation of VCAb is shown above. During this process, several data sources are applied:
1. <a href="#sabdab">SAbDab</a>
1. <a href="#pdb">PDB (Protein Data Bank)</a>
1. <a href="#imgt">IMGT</a>
1. <a href="#blast">BLAST</a>
1. <a href="#popscomp">POPScomp</a>

<a name="sabdab" /> 

## SAbDab

SAbDab (link [here](http://opig.stats.ox.ac.uk/webapps/newsabdab/sabdab/), [Dunbar et al.,2014](https://pubmed.ncbi.nlm.nih.gov/24214988/),[Schneider et al.,2022](https://academic.oup.com/nar/article/50/D1/D1368/6431822)) is an antibody structural database updated weekly, including all the antibodies bearing V region. Thus, it is used as the data source to collect human antibodies with both V and C region in order to assemble VCAb.

We download all the human antibodies labeled as C-region-encompassing antibodym in SAbDab, filtered out some unusual antibodies (for details of how to access these filtered antibodies, please check the [documentation](https://github.com/Fraternalilab/VCAb/wiki#download) for the download page), then add annotations (such as chain types, structural coverage, CH1-CL interface residues and angles) onto them.

<a name="pdb" />

## PDB (Protein Data Bank)

PDB ([Berman et al., 2003](https://www.nature.com/articles/nsb1203-980)) is the data source for sequences and structures of antibodies. Sequences of the antibodies are accessed via [PDBe API](https://www.ebi.ac.uk/pdbe/pdbe-rest-api), structures of antibodies are downloaded using the modified shell script originally provided by [RCSB PDB](https://www.rcsb.org/docs/programmatic-access/batch-downloads-with-shell-script).

<a name="imgt" />

## IMGT

IMGT (link [here](https://www.imgt.org/),[Kaas et al.,2004](https://academic.oup.com/nar/article/32/suppl_1/D208/2505196),[Ehrenmann and Lefranc,2011](https://pubmed.ncbi.nlm.nih.gov/21632774/)) serves as the data source for reference sequences due to its detailed information of alleles for different chain types. Reference sequence serves as the reference in the BLAST process for the identification of isotype, light chain type, and structural coverage.

The alleles downloaded from IMGT are collapsed based on if they have the same amino acid sequence. These unique allele amino acid sequences are collected into a fasta file(Please check them for details: [unique H alleles](https://github.com/Fraternalilab/VCAb/blob/main/seq_db/ref_db/all_alleles/H_chains/unique_alleles.fasta), [unique L alleles](https://github.com/Fraternalilab/VCAb/blob/main/seq_db/ref_db/all_alleles/L_chains/unique_light_alleles.fasta)). These unique sequences form a customized BLAST database for VCAb sequences to blast against.

<a name="BLAST" />

## BLAST

[BLAST Command Line](https://www.ncbi.nlm.nih.gov/books/NBK279690/) is used to BLAST VCAb sequences against databases containing reference sequences, in order to identify the isotypes, light chain types and structural coverage of antibodies.

<a name="POPScomp" />

## POPScomp

POPScomp is used to identify the CH1-CL interface residues. ([POPScomp github](https://github.com/Fraternalilab/POPScomp), Publication: [Kleinjung and Fraternali, 2005](https://academic.oup.com/nar/article/33/suppl_2/W342/2505456))

