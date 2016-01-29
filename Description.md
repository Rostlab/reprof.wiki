# Introduction
reprof is a secondary structure prediction program. Prediction accuracy goes from 72% - 94% [1] Note that the prediction accuracy is averaged over a set of proteins meaning that depending on the protein you choose within that set it could be predicted with more or less accuracy than the average. One of the key features is the use of evolutionary information by the use of multiple sequence alignment.
# Secondary Structure
The secondary structure of a protein refers to its three dimensional form of local segments governed by the patterns of hydrogen bonds. This hydrogen bonds are formed between amine hydrogen and carbonyl oxygen atoms contained in the backbone peptide bonds of the protein. Secondary structure does not describe the specific identity of amino acids in the protein which are defined as the primary structure, nor the global atomic positions in three-dimensional space, which are considered to be tertiary structure. [2]
Types
There are eight secondary structures that differ in angle, number of residues per turn, parallel or antiparallel, etc. 

Seven of them may be classified inside this two major types:
 
* Alpha Helix
* Beta Sheets

Those proteins who fail to have any of these conformations are random coils [4] 
## The importance secondary structure prediction
Secondary structure prediction is easier to achieve than tertiary structure prediction, and it could form a scaffold for a further 3D structure description of some proteins.
Through repeating patterns, location of the ordered structures, etc., it can address certain very important aspects regarding the protein’s function, evolutionary information, location within the cell…
## Implementation
The algorithm's implementation first started in Mar 24, 2011 and the language chosen was Perl. The only developers were: 
* Guy Yachdav 
* Peter Hönigschmid 
* Laszlo Kajan

We found that reprof algorithm is explained in [1] [3] [5]. 
# Algorithm description
A graphical overview of the method can be found in the following link:

https://drive.google.com/file/d/0By_QspOgAMatZGlVMS1YTmk2X0k/view

Firstly, we load SWISSPROT database. We will perform an homology targeted sortment in three steps: 

1. BLAST: Global alignment.

2. MaxHom: Re-examination.

3. Filter: Length dependent cut off (25%+5%).

# Algorithm description
## First layer
A window of 7 residues is centered at each amino acid.
Each of the residues is an input for our neuronal network.
Three numbers are obtained as outputs for our first layer. This are the probabilities assigned to our central amino acid correspond to either α-helix, ß-structure, or undetermined. 
## Second layer
Through the described procedure we obtain the three probabilities for each of the amino acids considered in a new 13 residues long window.
The output node gives the result of the sum from the different probabilities returned by the second layer (α-helix, ß-structure, or undetermined) for the central amino acid.
# Performance Evaluation
Out of 128 proteins, 108 were chosen for training.
7 fold was used for training.
Comparing reprof to similar methods [3] found out: 

1) The overall accuracy is 70.8% (about 6% above). 

2) The improvement in per residue accuracy is particularly significant for ß-sheet. 

3) The length distribution prediction is much more protein-like. 

4) The reliability is two times higher than the average.

# References
[1] Rost, B. (1996). PHD: predicting 1D protein structure byprofile based neural networks. Methods Enzymol, 266, 525-539. 

[2] Kabsch W, Sander C (Dec 1983). Dictionary of protein secondary structure: pattern recognition of hydrogen-bonded and geometrical features. Biopolymers 22 (12): 2577–2637. 

[3] Rost, B., & Sander, C. (1993). Prediction of protein secondary structure at better than 70% accuracy. Journal of molecular biology, 232(2), 584-599. 

[4] MSOE Center for BioMolecular Modeling (1995- 2016) Visualizing Complex Protein Structures http://cbm.msoe.edu/teachingResources/proteinStructure/secondary.html

[5] Rost, B., & Sander, C. (1994). Combining evolutionary information and neural networks to predict protein secondary structure. Proteins: Structure, Function, and Bioinformatics, 19(1), 55-72.

# Slides

1st Presentation
https://docs.google.com/presentation/d/1cltCaO6TDi-RXeRGLOITAXVpdgjg0uE3YqPwF2rdcfY/edit?usp=sharing

2nd Presentation
https://docs.google.com/presentation/d/1BRKVOn247z1WlMTH4FqzKIa_ZCSwzsM4zPh2xgwksR4/edit?usp=sharing

3rd Presentation
https://docs.google.com/presentation/d/1PobpJEtl3MY1F1NT3rBSl1MgE9yBPuZIaHAqAfhUmrI/edit?usp=sharing