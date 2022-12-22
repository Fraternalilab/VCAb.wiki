1. <a href="#pdb">Query by PDB ID</a>
1. <a href="#feature">Query by antibody features</a>
1. <a href="#seq">Query by sequence</a>
1. <a href="#ch1_cl">Query by CH1-CL interface similarity</a>
1. <a href="#reper">Query by uploading repertoire file</a>

<a name="pdb" />

## Query by PDB ID
<p align="center">[[images/pdb_query.png | width = 380px]] </p>

<a name="feature" />

## Query by antibody features

<p align="center">[[images/features_query.png | width = 880px]] </p>

<a name="seq" />

## Query by sequence

### Search individual sequence
#### Unpaired sequence
<p align="center">[[images/sequence_query_individual_unpaired.png| width = 680px]] </p>
The structural hits will be ranked by the Percentage Identity to the inputted sequence.

#### Paired sequence
<p align="center">[[images/sequence_query_individual_paired.png| width = 680px]] </p>
The structural hits will be ranked by considering the average percentage identity of both heavy and light chains inputted. Percentage identity to both heavy and light chain will be listed seperately.

### Search sequences in batch

<p align="center">[[images/sequence_query_in_batch.png| width = 980px]] </p>

User can upload the fasta file containing multiple sequence for search (200 seqs maximum). Example fasta files for both paired and unpaired searching mode are provided to the user, user can click the link to load the example file and search.

__Note:__ In the paired mode, in order to indicate the paired heavy-light chain sequences, the title for the fasta sequence must be in this format: ___AbName___-___HorL___, where ___AbName___ is the name for the H-L pair, ___HorL___ can only be the letter of "H" or "L" (case sensitive). The paired sequence must contain the same ___AbName___, with only one H chain and one L chain.

<a name="ch1_cl" />

## Query by CH1-CL interface similarity

<p align="center"> <img src="images/ch1_cl_query_input_demo.gif" width = "680"/> </p>

<p align="center">[[images/ch1_cl_interface_similarity_search_result.png | width = 680px]] </p>

<a name="reper" />

## Query by uploading repertoire file

<p align="center">[[images/repertoire_search_input.png | width = 980px]] </p>

### Upload Files

User can upload the repertoire files to VCAb through the following methods: (Please note: to re-upload the repertoire file, please click the "Clear uploaded repertoire file/url" button to clear the previous uploaded file first.)

* Click the "Browse..." button to upload file from your local computer
* Paste a http address of the repertoire file to the box of "Or input a http address for repertoire file here:"
* Send the result calculated by [BRepertoire](https://mabra.biomed.kcl.ac.uk/BRepertoire_7/) in the "property calculations" panel of the "Analysis" page to VCAb. 
<p align="center">[[images/BRepertoire_property_calculation_panel.png | width = 980px]] </p>
<p align="center"> Figure above: The "property calculation" panel of the "Analysis" page </p>
<p align="center">[[images/BRepertoire_go_to_VCAb.png | width = 980px]] </p>
<p align="center"> Figure above: Click the "Structure analysis" option, and click the button of "Send to VCAb for mapping to antibody structures" to send the table from BRepertoire to VCAb.
<p align="center">[[images/VCAb_from_BRepertoire.png | width = 980px]] </p>
<p align="center"> Figure above: The BRepertoire page is redirected to VCAb, with the repertoire file from BRepertoire loaded.


### Select the format of the repertoire file

VCAb support the following format of repertoire file: [AIRR](https://docs.airr-community.org/en/stable/),[Cell Ranger](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/what-is-cell-ranger), and customized format. Example files for these three formats are provided, and user can view these files by clicking the corresponding link in the __Upload repertoire table__ section on the web page.

For the customized file, it can be any repertoire file format, as long as it contains columns providing these information: amino acid sequence, chain type of the sequence (indicated by the value of IGH/IGK/IGL). Under the __paired__ searching mode, column indicating the cell barcode should also be provided.

After the user upload the repertoire file & select the __Customized__ option as the format, a panel below would be shown:
 * When the user select the __Unpaired chains__ as the searching mode
 <p align="center">[[images/reper_cus_unpaired.png | width = 300px]] </p>

 * When the user select the __Paired H-L chains__ as the searching mode
 <p align="center">[[images/reper_cus_paired.png | width = 360px]] </p>
 
___Choose column(s) holding amino acid sequences:___
<ul>
You can choose one or multiple column(s) holding amino acid sequence here. If multiple columns are choosen, the program will automatically concatenate sequence fragments in these columns into one sequence, and use this sequence for BLAST.This is useful if in the repertoire file, sequences are truncated into fragments of frameworks and CDRs, or fragments of V and C regions.
<br> <br>
Note: When multiple columns are selected, the concatenation of fragments depends on the <b>order</b> of the column names you inputed. For example, in the figure above, the sequence used for BLAST search would be fwr1 + cdr1 + fwr2 + cdr2 + fwr3 + cdr3 + fwr4.
</ul>

___Choose column indicating the identity of the chain (IGH/IGK/IGL):___
<ul>
This column should indicate whether each chain is heavy or light chain. The value of this column can only be one of these: IGH, IGK, IGL. Otherwise thesearch can't be proceed, or the result is inaccurate.
</ul>

___Choose column indicating cell_id/barcode:___
<ul>
This value is only needed in the <b>paired</b> search mode. This column should hold values unique for each cell (e.g. cell ID or barcode). If one cell contain only one H and one L chain, then the H-L chain is considered paired and will be inputted into the pipeline for searching.
</ul>
