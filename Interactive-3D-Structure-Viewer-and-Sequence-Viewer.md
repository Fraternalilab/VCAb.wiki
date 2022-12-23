In this panel, three tabs are available:

1. <a href="#struc">Structure Viewer</a>
1. <a href="#seq_cov">Sequence Coverage</a>
1. <a href="#seq_num">Sequence numbering</a>

<a name="struc" />

## Structure Viewer

To enable this tab, one entry in the "Antibody Information" tab in the [[Antibody Information]] panel must be selected. The structural viewer has two modes. 

1. By default, only the H-L chain pair of the antibody indicated in the iden_code would be shown. You can roate, zoom in/out the displayed structure 

2. By ticking the "View all the chains with the same PDB ID", the visualization of other chains is enabled, such as antigen chain(s) (if any) or other ligand(s) (if any). You can also tick the box ("Zoom in to the heavy-light chain pair of the selected VCAb entry" to focus on the H-L chain pair under this mode.

The coloring scheme and the option to download the structure are listed below the viewer.

Please see the demonstration below.

<p align="center"><img src="images/struc_view_demo.gif" width="560"></p> 

The structure viewer is interactive with all the tabs in [[Antibody Information]] panel.

<a name="seq_cov" />

## Sequence Coverage

To enable this tab, one entry in the "Antibody Information" tab in the [[Antibody Information]] panel must be selected.

<p align="center">[[images/seq_cov_viewer.png | width = 680px]] </p>

Here, "atomic corrdinate (HC)" refers to the sequence of heavy chain constant region, directly extracted from PDB file. "authour-submitted sequence (HC)" is the heavy chain constant region sequence downloaded from PDBe API. And in the first row, the matched reference allele labeled with the domain (region) name is specified. In some cases, the sequence coverage for the atomic sequence and author-submitted sequence differs, like the example shown above (7c2l_HL). 

In 7c2l_HL, the HC seq with atomic coordinate covers only CH1, while the author-submitted sequence (HC) covers all the domains of IgG1. One would classify the 7c2l_HL as full antibody if judged by author-submitted sequence (i.e. the sequence directly downloaded from PDBe API). Thus, in VCAb, coordinate sequence is applied for the structural coverage assignment, and 7c2l_HL would be correctly assigned as "Fab". 

<a name="seq_num"/>

## Sequence numbering

To enable this tab, one entry in the "Antibody Information" tab in the [[Antibody Information]] panel must be selected.

<p align="center"><img src="images/seq_num_demo.gif" width="560"></p> 

All the sequence is number under IMGT scheme (for both V and C regions). If you hover on the residue, the numbering information would be displayed. You can switch between heavy and light chain sequences by selecting options under __Choose the sequence to display__.
