# Molecular Docking: [Ligand Name] vs [Target Protein]
 
## Project Summary
Docking of [ligand name] against [target protein] (PDB: [PDB code]),
using AutoDock Vina.
 
## Tools Used
- PubChem (ligand structure)
- Avogadro (ligand geometry optimization)
- AutoDockTools (file preparation)
- ChimeraX (visualization and cleanup)
- AutoDock Vina (docking)
 
## Method
1. Receptor: co-crystallized ligand and water removed, polar
   hydrogens and Gasteiger charges added, saved as .pdbqt
2. Ligand: downloaded from PubChem, optimized in Avogadro,
   saved as .pdbqt
3. Grid box: center (X, Y, Z), size 22.5 x 22.5 x 22.5 A
4. Docking run with AutoDock Vina
 
## Result
Top binding energy: **X.X kcal/mol**
 
![Docked pose](results/docked_pose.png)
 
## Files
- `receptor/`: prepared receptor files
- `ligand/`: prepared ligand files
- `config/`: Vina configuration file
- `results/`: docking output, log, and image
