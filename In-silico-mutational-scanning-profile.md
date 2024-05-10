In silico mutational scanning in VCAb provides the scanning for both V and C regions, with three methods: [Rosetta point mutant scan](https://www.rosettacommons.org/docs/latest/application_documentation/design/pmut-scan-parallel) for both V and C region, [AntiBERTy](https://arxiv.org/abs/2112.07782) for V region, and [AlphaMissense](https://www.science.org/doi/10.1126/science.adg7492) for C region. For each wild-type (WT) residue on the sequence, its mutation to every one of the other 19 amino acids has been evaluated using these methods to yield a score measuring mutational impact.

All the results are shown in the format indicated in the figure below:
![supp-mut_scan](https://github.com/Fraternalilab/VCAb/assets/72282302/ec665995-a009-4673-b6cf-a4dca64527f3)

This results have two part: the sequence banner indicating the residues on the pdb structure (Residue info is shown when the user hover onto it), and the heatmap containing the values indicating the mutational effect predicted by these three methods (Predicted mutational impact shown when the user hover onto it). The user can select the residues on the sequence banner to localize it's position on 3D structural viewer.
