# Molecular Dynamics files for GlyR alpha2 homopentamer in the closed state

This repository contains the files required to repeat Molecular Dynamics simulations of the closed glycine receptor alpha2 (GlyR alpha2) homopentamer in an 80% POPC and 20% cholesterol lipid bilayer. These simulations were performed using the GROMOS 54a7 united atom ForceField with GROMACS v2023.

The contents of this repository relate to the following publication:

Fraser SD, Wiessler A, Choi WY, Schaefer N, Sutton P, Arpin S, Gueguen P, O'Mara MLO, Vandenberg RJ, Villman C, Harvey RJ. Expanded molecular pathomechanisms of GlyR α2 subunit variants in neurodevelopmental disorders and epilepticencephalopathy. *Sci Rep* **2026**, DOI: 10.1038/s41598-026-61911-x

The S285 folder contains files for the Wild-type GlyR alpha2 homopentamer simulations in the closed state.

The P285 folder contains files for the S285P mutant of GlyR alpha2 homopentamer simulations in the closed state.

Included files:

~~~text
.
|__S285
|   |__run1
|   |   |__GlyRa2_closed_S285_POPC_CLR_r1_start.gro
|   |   |__GlyRa2_closed_S285_POPC_CLR_r1.top
|   |   |__GlyRa2_closed_S285_POPC_CLR_r1.ndx
|   |   |__GlyRa2_closed_S285_POPC_CLR_r1.tpr
|   |   
|   |__run2
|   |   |__GlyRa2_closed_S285_POPC_CLR_r2_start.gro
|   |   |__GlyRa2_closed_S285_POPC_CLR_r2.top
|   |   |__GlyRa2_closed_S285_POPC_CLR_r2.ndx
|   |   |__GlyRa2_closed_S285_POPC_CLR_r2.tpr
|   |
|   |__run3
|       |__GlyRa2_closed_S285_POPC_CLR_r3_start.gro
|       |__GlyRa2_closed_S285_POPC_CLR_r3.top
|       |__GlyRa2_closed_S285_POPC_CLR_r3.ndx
|       |__GlyRa2_closed_S285_POPC_CLR_r3.tpr
|
|__P285
|   |__run1
|   |   |__GlyRa2_closed_P285_POPC_CLR_r1_start.gro
|   |   |__GlyRa2_closed_P285_POPC_CLR_r1.top
|   |   |__GlyRa2_closed_P285_POPC_CLR_r1.ndx
|   |   |__GlyRa2_closed_P285_POPC_CLR_r1.tpr
|   |   
|   |__run2
|   |   |__GlyRa2_closed_P285_POPC_CLR_r2_start.gro
|   |   |__GlyRa2_closed_P285_POPC_CLR_r2.top
|   |   |__GlyRa2_closed_P285_POPC_CLR_r2.ndx
|   |   |__GlyRa2_closed_P285_POPC_CLR_r2.tpr
|   |
|   |__run3
|       |__GlyRa2_closed_P285_POPC_CLR_r3_start.gro
|       |__GlyRa2_closed_P285_POPC_CLR_r3.top
|       |__GlyRa2_closed_P285_POPC_CLR_r3.ndx
|       |__GlyRa2_closed_P285_POPC_CLR_r3.tpr
|
|
|__gromos54a7.ff # Contains the force field files required to repeat the simulations.
|
|__prod.mdp # Molecular Dynamics parameters file to repeat the Molecular Dynamics simulations with Gromacs v2023.

~~~
