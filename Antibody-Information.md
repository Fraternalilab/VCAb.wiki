The Antibody Information panel displays the search results given the input specified in the Query panel. Central to the panel is a tabulated list of VCAb entries in the search output. 

* Selecting the button 'Show' will display the selected VCAb structure in the structure viewer on the top right panel, and populate CH1-CL interface and disulphide bond annotations in the bottom right panel.
* By default only some annotations are displayed in the table. You can search and select additional columns to be displayed (see below for a full description of the columns included in the database),
* If you query VCAb using the 'Sequence' tab in the Query panel, you will have additional functionalities to further filter the search results by isotype, structural coverage etc.
* You can download the search results as a zip file containing a comma separated value (CSV) file with the search results. Alternatively, you can select the option next to the button to download all entries in the search results in PDB format. 

## Description of columns

| Column name | Source | Description |
| ----------- | ------ | ----------- |
| pdb | SAbDab | PDB identifier |
| Hchain | SAbDab | Chain identifier in the PDB entry corresponding to the Heavy chain. All chains encoding the same antibody are listed here. |
| Lchain | SAbDab | Chain identifier in the PDB entry corresponding to the Light chain. All chains encoding the same antibody are listed here. |
| model | SAbDab | [Model](https://www.wwpdb.org/documentation/file-format-content/format33/sect9.html#MODEL) listed in the PDB entry. Only relevant in multi-model PDBs (e.g. structures resolved by X-ray solution scattering where multiple conformational states are listed in the PDB file) |
| antigen_chain | SAbDab | Chain identifier in the PDB entry corresponding to the antigen *bound by the listed heavy-light chain pair*. If multi-chain antigen, chain IDs are delimited by the pipe symbol. For antibody-only structures, this column will be empty. |
| antigen_type | SAbDab | Molecule type (protein / carbohydrate / nucleic acid / peptide / Hapten) of the corresponding antigen listed in antigen_chain. |
| antigen_het_name | SAbDab | Three-letter heteroatom name indicated in the PDB file if the antigen is carbohydrate /hapten. |
| antigen_name | SAbDab | Molecule name in entries 'COMPND' inside the PDB file corresponding to the antigen. Empty if the structure does not contain antigen. |
| short_header | SAbDab | The 'HEADER' entry in the PDB file. |
| date | SAbDab | The 'DATE' entry in the PDB file. |
| compound | SAbDab | The 'TITLE' entry in the PDB file. |
| organism | SAbDab | A semicolon-delimited string of unique organisms across all listed molecules in the PDB (from the 'SOURCE' entry in the PDB file). |
| heavy_species | SAbDab | Species listed for the heavy chain from the 'SOURCE' entry of the PDB file). |
| light_species | SAbDab | Species listed for the light chain from the 'SOURCE' entry of the PDB file). |
| antigen_species | SAbDab | Species listed for the antigen chain from the 'SOURCE' entry of the PDB file). |
| authors | SAbDab | The authors listed in the PDB file. |
| resolution | SAbDab | Resolution in Angstrom of the structure. |
| method | SAbDab | Method of experimental structure determination |
| r_free | SAbDab | R-value free |
| r_factor | SAbDab | R-value observed |
| scfv | SAbDab | (*true/false*) indicating whether heavy-light chain is a single-chain variable fragment (scFv). |
| engineered | SAbDab | (*true/false*) indicating whether the antibody is engineered and expressed. |
| heavy_vfamily | SAbDab | V-Family annotation for the heavy chain VH domain. |
| light_vfamily | SAbDab | V-Family annotation for the light chain VL domain. |
| light_ctype | SAbDab | Either 'kappa' or 'lambda'. | 
| affinity | SAbDab | Antigen-Antibody affinity experimentally measured. Values taken from publications; this column is directly taken from SAbDab output. |
| delta_g | SAbDab | Free energy change upon antigen-binding experimentally measured. Values taken from publications; this column is directly taken from SAbDab output. |
| affinity_method | SAbDab | Method used to measure antigen-antibody affinity. Note this column is directly taken from SAbDab output.|
| temperature | SAbDab | Temperature under which antigen-antibody affinity was measured. Note this column is directly taken from SAbDab output.|
| pmid | SAbDab | PubMed identifier of the associated publication to the listed PDB structure. |
| H_seq | PDBe API | Author-submitted sequence of the Heavy chain queried from the PDBe Application Programming Interface (API). |
| H_coordinate_seq | VCAb | Sequence with ATOM coordinates found in the heavy chain in the PDB file. | 
| L_seq | PDBe API | Author-submitted sequence of the Light chain queried from the PDBe Application Programming Interface (API). |
| L_coordinate_seq | VCAb | Sequence with ATOM coordinates found in the light chain in the PDB file. | 
| special_cases | VCAb | (*true/false*) indicates whether the listed structure is a special case (domain-swapped antibody). | 
| iden_code | VCAb | Format: pdb_HL, where 'pdb' is the PDB identifier, and 'H' and 'L' are the first listed heavy and light chains in columns Hchain and Lchain for this given entry respectively. |
| Htype | VCAb | Heavy chain isotype and allele for the best-scoring BLAST alignment between the CH sequence and the IMGT reference allele set. The percentage identity from BLAST is also given. | 
| Ltype | VCAb | Light chain type and allele for the best-scoring BLAST alignment between the CL sequence and the IMGT reference allele set. The percentage identity from BLAST is also given. |
| LSubtype | VCAb | CL gene parsed from the column 'Ltype'. |
| Alternative_Htype | VCAb | list of alignments to isotypes/alleles other than the one given in 'Htype', but with identical BLAST scores. |
| Alternative_Ltype | VCAb | list of alignments to isotypes/alleles other than the one given in 'Ltype', but with identical BLAST scores. |
| carbohydrate_polymer | PDBe API | Full name of carbohydrate ligands found in the PDB structure. The associated chain identifiers are listed. |
| align_info | VCAb | Details of the alignment for the allele given in 'Htype'. Format: [(region in H coordinate sequence), (region in reference H allele sequence), [CH domain, % of domain covered in structure, % of CH region in structure belonging to the domain) ]] |
| Domains in HC | VCAb | A verbal description of the % covered statistics given in column 'align_info'. |
| Structural Coverage | VCAb | Classification into 'Fab' or 'Full antibody'. | 
| H_seq_VC_boundary | VCAb | Position in author-submitted heavy chain sequence which marks the end of the VH domain and the beginning of the CH domain.| 
| L_seq_VC_boundary | VCAb | Position in author-submitted light chain sequence which marks the end of the VL domain and the beginning of the CL domain.| 
| H_coordinate_seq_VC_boundary | VCAb | Position in the heavy chain sequence parsed from PDB ATOM records, which marks the end of the VH domain and the beginning of the CH domain.|
| L_coordinate_seq_VC_boundary | VCAb | Position in the light chain sequence parsed from PDB ATOM records, which marks the end of the VL domain and the beginning of the CL domain.|
| pdb_H_VC_Boundary | VCAb | Residue number in the ATOM records of PDB corresponding to the heavy chain sequence which marks the end of the VH and the beginning of CH. Note this can be different from 'H_coordinate_seq_VC_boundary' if there are missing loops in the structure, or if the residue numbering in the PDB ATOM records contain insertion codes.|
| pdb_L_VC_Boundary | VCAb | Residue number in the ATOM records of PDB corresponding to the light chain sequence which marks the end of the VL and the beginning of CL. Note this can be different from ':_coordinate_seq_VC_boundary' if there are missing loops in the structure, or if the residue numbering in the PDB ATOM records contain insertion codes.|
| HC_coordinate_seq | VCAb | Sequence for the CH domain found in the ATOM records. |
| LC_coordinate_seq | VCAb | Sequence for the CL domain found in the ATOM records. |
| HV_seq | VCAb | Sequence for the VH domain parsed from the author-submitted sequence. |
| HC_seq | VCAb | Sequence for the CH domain parsed from the author-submitted sequence. |
| LV_seq | VCAb | Sequence for the VL domain parsed from the author-submitted sequence. |
| LC_seq | VCAb | Sequence for the CL domain parsed from the author-submitted sequence. |
| disulfide_bond | VCAb | Comma-separated list of pairs of cysteine residues involved in a disulphide bond. Format: [Residue 1](Chain ID 1)-[Residue 2](Chain ID 2): [C-alpha distance]. |
| elbow_angle | VCAb | Calculation of the elbow angle (i.e. torsion angle between two pseudoaxes defined on the H and L chains in a Fab) performed following method described in [Fernández-Quintero et al. Front Immunol 2020](https://doi.org/10.3389/fmolb.2020.609088). |
| CH1-CL_interface_angle | VCAb | Calculation of CH1-CL interface packing angle performed following method described in [Fernández-Quintero et al. Front Immunol 2020](https://doi.org/10.3389/fmolb.2020.609088). |