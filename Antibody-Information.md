Antibody Information panel contains four tabs, all of them are interactive with the 3D structural viewer:

1. <a href="#ab_info">Antibody information</a>
1. <a href="#contact_map">Fab H-L contact map</a>
1. <a href="#inter_residues">H-L interface residues</a>
1. <a href="#disulfide">Disulfide Bond</a>

<a name="ab_info" />

## Antibody information
<p align="center">[[images/antibody_information_panel.png | width = 680px]] </p>

The Antibody Information tab displays the search results given the input specified in the Query panel. Central to the panel is a tabulated list of VCAb entries in the search output. 

* Selecting the button 'Show' will display the selected VCAb structure in the structure viewer on the top right panel, and enable the other three tabs in the panel (Fab H-L contact map, H-L interface residues, Disulfide Bond) and tabs in the [[Interactive 3D Structure Viewer and Sequence Viewer]] panel.
* By default only some annotations are displayed in the table. You can search and select additional columns to be displayed (see below for a full description of the columns included in the database),
* If you query VCAb using the 'Sequence' tab in the Query panel, you will have additional functionalities to further filter the search results by isotype, structural coverage etc.
* You can download the search results as a zip file containing a comma separated value (CSV) file with the search results. Alternatively, you can select the option next to the button to download all entries in the search results in PDB format. 

### Description of columns

| Column name | Description |
| ----------- | ----------- |
| pdb | PDB identifier |
| Hchain | Chain identifier in the PDB entry corresponding to the Heavy chain. All chains encoding the same antibody are listed here. |
| Lchain | Chain identifier in the PDB entry corresponding to the Light chain. All chains encoding the same antibody are listed here. |
|heavy_vgene | The V gene of the heavy chain identified by BLAST against the V gene alleles for all the species|
|light_vgene | The V gene of the light chain identified by BLAST against the V gene alleles for all the species|
| antigen_chain | Chain identifier in the PDB entry corresponding to the antigen *bound by the listed heavy-light chain pair*. If multi-chain antigen, chain IDs are delimited by the pipe symbol. For antibody-only structures, this column will be empty. |
| ___antigen_type___ | Molecule type (protein / carbohydrate / nucleic acid ) of the corresponding antigen listed in antigen_chain. |
| ___antigen_description___ | Molecule name of the chain corresponding to the antigen. Empty if the structure does not contain antigen. |
| ___release-date___ | The 'DATE' entry in the PDB file. |
| ___resolution___ | Resolution in Angstrom of the structure. |
| ___method___ | Method of experimental structure determination |
| ___H_seq___ | Author-submitted sequence of the Heavy chain queried from the PDBe Application Programming Interface (API). |
| H_coordinate_seq |Sequence with ATOM coordinates found in the heavy chain in the PDB file. | 
| ___L_seq___ | Author-submitted sequence of the Light chain queried from the PDBe Application Programming Interface (API). |
| L_coordinate_seq | Sequence with ATOM coordinates found in the light chain in the PDB file. | 
| iden_code | Format: pdb_HL, where 'pdb' is the PDB identifier, and 'H' and 'L' are the first listed heavy and light chains in columns Hchain and Lchain for this given entry respectively. |
| Htype | Heavy chain isotype and allele for the best-scoring BLAST alignment between the CH sequence and the IMGT reference allele set. The percentage identity from BLAST is also given. | 
| Ltype | Light chain type and allele for the best-scoring BLAST alignment between the CL sequence and the IMGT reference allele set. The percentage identity from BLAST is also given. |
| LSubtype | CL gene parsed from the column 'Ltype'. |
| Alternative_Htype | list of alignments to isotypes/alleles other than the one given in 'Htype', but with identical BLAST scores. |
| Alternative_Ltype | list of alignments to isotypes/alleles other than the one given in 'Ltype', but with identical BLAST scores. |
| ___carbohydrate___ | Full name of carbohydrate ligands found in the PDB structure. The associated chain identifiers are listed. |
| align_info | Details of the alignment for the allele given in 'Htype'. Format: [(region in H coordinate sequence), (region in reference H allele sequence), [CH domain, % of domain covered in structure, % of CH region in structure belonging to the domain) ]] |
| Domains in HC | A verbal description of the % covered statistics given in column 'align_info'. |
| Structural Coverage | Classification into 'Fab' or 'Full antibody'. | 
| H_seq_VC_boundary | Position in author-submitted heavy chain sequence which marks the end of the VH domain and the beginning of the CH domain.| 
| L_seq_VC_boundary | Position in author-submitted light chain sequence which marks the end of the VL domain and the beginning of the CL domain.| 
| H_coordinate_seq_VC_boundary | Position in the heavy chain sequence parsed from PDB ATOM records, which marks the end of the VH domain and the beginning of the CH domain.|
| L_coordinate_seq_VC_boundary | Position in the light chain sequence parsed from PDB ATOM records, which marks the end of the VL domain and the beginning of the CL domain.|
| pdb_H_VC_Boundary | Residue number in the ATOM records of PDB corresponding to the heavy chain sequence which marks the end of the VH and the beginning of CH. Note this can be different from 'H_coordinate_seq_VC_boundary' if there are missing loops in the structure, or if the residue numbering in the PDB ATOM records contain insertion codes.|
| pdb_L_VC_Boundary | Residue number in the ATOM records of PDB corresponding to the light chain sequence which marks the end of the VL and the beginning of CL. Note this can be different from ':_coordinate_seq_VC_boundary' if there are missing loops in the structure, or if the residue numbering in the PDB ATOM records contain insertion codes.|
| HC_coordinate_seq | Sequence for the CH domain found in the ATOM records. |
| LC_coordinate_seq | Sequence for the CL domain found in the ATOM records. |
| HV_seq | Sequence for the VH domain parsed from the author-submitted sequence. |
| HC_seq | Sequence for the CH domain parsed from the author-submitted sequence. |
| LV_seq | Sequence for the VL domain parsed from the author-submitted sequence. |
| LC_seq | Sequence for the CL domain parsed from the author-submitted sequence. |
| disulfide_bond | Comma-separated list of pairs of cysteine residues involved in a disulphide bond. Format: [Residue 1](Chain ID 1)-[Residue 2](Chain ID 2): [C-alpha distance]. |
| elbow_angle | Calculation of the elbow angle (i.e. torsion angle between two pseudoaxes defined on the H and L chains in a Fab) performed following method described in [Fernández-Quintero et al. Front Immunol 2020](https://doi.org/10.3389/fmolb.2020.609088). |
| CH1-CL_interface_angle | Calculation of CH1-CL interface packing angle performed following method described in [Fernández-Quintero et al. Front Immunol 2020](https://doi.org/10.3389/fmolb.2020.609088). |

All the values of columns in ___italics___ are acquired from [PDBeAPI](https://www.ebi.ac.uk/pdbe/api/doc/)

<a name="contact_map" />

## Fab H-L contact map

To enable this tab, one entry in the "Antibody Information" tab must be selected.

In this tab, a Fab contact map would be shown, with residues of heavy chain (numbered under IMGT scheme) as the x-axis, and residues of light chain as the y-axis. The map is colored by the distance between C&alpha;, with the shorteset distance as the darkest orange. Thus, two dark orange square along the diagnol represents the contact map between VH-VL (lower left) and CH1-CL(upper right). The link to download the contact matrix is provided.

The button ___Hide non-interface residues___ would hide all the non-interface residues in the matrix and highlight only the H:L residue pairs if both residues are identified to be involved in H-L interface (__Please see the demo below__). 

If you hover on the points on the contact map, the information about the H & L residues corresponding to this point would be shown, including the name of residue, IMGT numbering, distance between C&alpha;s, and if both residues are involved in H-L interface.(__Please see the demo below__) 

<p align="center"><img src="images/contact_map_demo.gif" width="560"></p>


The Fab contact map is interactive with the 3D structural viewer. If the user drag a box on the contact map to select the residues, structure shown in the 3D structure viewer would be automatically zoomed into the selected residues, with the interface residues highlighted and shown in ball-and-stick.
![](images/contact_map_3d_viewer.gif)

<a name="inter_residues" />

##  H-L interface residues

To enable this tab, one entry in the "Antibody Information" tab must be selected.

You can select the H-L interface residues in the table, the corresponding residues would be interactively highlighted in the 3D structure viewer. Click the __Zoom in to selected residues__ to zoom in to selected residues.
![](images/inter_residue_demo.gif)

<a name="disulfide" />

## Disulfide Bond
To enable this tab, one entry in the "Antibody Information" tab must be selected.

You can select cysteines residues identified to be involved in disulfide bond in the table, the corresponding residues would be interactively highlighted in the 3D structure viewer. Click the __Zoom in to selected residues__ to zoom in to selected residues.
![](images/disulfide_demo.gif)
 
