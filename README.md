Codes for "Two-dimensional Disordered Projected Branes: Stability and Quantum Criticality via Dimensional Reduction", Alexander C. Tyner[1,2], Vladimir Juricic[3], Bitan Roy[4,5]

1. Nordita, KTH Royal Institute of Technology and Stockholm University, Hannes Alfv´ens v¨ag 12, 106 91 Stockholm, Sweden
2. Department of Physics, University of Connecticut, Storrs, Connecticut 06269, USA
3. Departamento de Fisica, Universidad Tecnica Federico Santa Maria, Casilla 110, Valparaiso, Chile
4. Department of Physics, Lehigh University, Bethlehem, Pennsylvania, 18015, USA
5. Centre for Condensed Matter Theory, Physics Department, Indian Institute of Science, Bengaluru 560012, India

DOI: https://doi.org/10.48550/arXiv.2507.23780


Description of files:



Brane_Construction_WSM.nb: The included mathematica file allows for generation of the two-diemensional projected branes, derived from a cubic WSM model and a cubic Anderson model.

Brane_Construction_Anderson.nb: The included mathematica file allows for generation of the two-diemensional projected branes, derived from a cubic Anderson model.

Compute_Avg_DoS.ipynb: Code to compute the average denisty of states, both via KPM and exact diagonalization, for both the branes and parent models presented in the manuscript.

Compute_Typ_DoS.ipynb: Code to compute the typical denisty of states, both via KPM and exact diagonalization, for both the branes and parent models presented in the manuscript.



Parent_Hamiltonians_MTX_Form.zip contains files named: WSMXXPTB.mtx and ANDXXPTB.mtx

WSMXXPTB.mtx and ANDXXPTB.mtx: These matrix market files represent the cubic WSM model Hamiltonian and Anderson model Hamiltonian of linear systtem size XX constructed in the proper block diagonal form:

####

H=

H11 H12

H21 H22

####

allowing for direct construction of the projected brane Hamiltonain, 

H_{PB}= H_{11} - H_{12}H^{-1}_{22} H_{21}

either through inclusion of disorder in the parent Hamiltonian or inclusion of disorder in the resulting projected brane. These files can be created for arbitrary system sizes using the mathematica files.
