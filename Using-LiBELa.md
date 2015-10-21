# Using LiBELa

LiBELa can be used for (ligand) docking in a receptor, for ligand-based comparison (ligand-**only**) and for simulation of the ligand dynamics in the receptor active site by using a Monte Carlo sampling (still under development). The sections below will describe how to use LiBELa for ligand docking and ligand-based comparisons. 

## Ligand Docking with LiBELa 

In order to start a ligand docking with LiBELa, a couple of files are required: 

* A receptor file in MOL2 format. We recommend using the DockPrep tool availabel in [UCSF Chimera](https://www.cgl.ucsf.edu/chimera/). LiBELa expects this file to contain **ALL** hydrogen atoms and atomic charges for each atom. 
* A _search _ligand file in MOL2 format. This is the ligand to be docked. Again, this file should have all atomic coordinates (including hydrogen atoms) and atomic charges. The same tool in Chimera can be used to prepare the ligand.  
* A _reference_ ligand in MOL2 format. This ligand is used for the initial placement of the search ligand on a solely ligand-based approach. 
* An input file, which will tell LiBELa what to do. 

A typical LiBELa input file would look like this

    # mode
    
    mode                    dock
    dock_parallel           yes
    parallel_jobs           3
    
    #
    # input files
    #
    
    rec_mol2                rec.mol2.gz
    lig_mol2                ref_lig.mol2.gz
    reflig_mol2		        ref_lig.mol2.gz
    mol2_aa                 no
    multifile               multimol.dat
    
    #
    # force field parameters
    #

    scoring_function        3
    deltaij                 0.0
    deltaij_es              0.0
    use_grids		        yes
    grid_spacing	        0.3
    grid_box                30.0    30.0    30.0
    write_grids		        McGrid
    
    #
    # Optimization
    #
    
    search_box              12.0    12.0    12.0
    minimization_tolerance  1.0e-10
    minimization_delta      1.0e-5
    dock_min_tol            1.0e-6
    minimization_timeout    60
    overlay_optimizer       ln_auglag
    energy_optimizer        direct
    ignore_h                no
    deal                    no
    elec_scale		        1.0
    vdw_scale		        1.0
    sort_by_energy	        yes
    dielectric_model	    r
    solvation_alpha	        0.2
    
    #
    # SA Options
    #
    
    sa_start_temp	        300
    temperature		        1.0
    sa_steps		        1000
    cushion			        1.0
    rotation_step		    15.0
    sa_mu_t			        1.1
    
    #
    # output
    #
    
    output_prefix		        LiBELa
    write_mol2                  yes
    
    #
    # flexible ligands
    #
    
    generate_conformers	        yes
    number_of_conformers	    20
    conformers_to_rank	        2
    conformer_generator	        GA

The lines beginning with "#" or "//" are ignored by parser and assumed to be a comment. 

The first section (#mode) indicates that docking mode is to be used. Docking can be performed in parallel (if compiled with the OpenMP option) using up to 3 threads.

The second section, defines the input files. An old _lig_mol2_ file option kept with no purpose in this context. Just repeat the _reflig_mol2_ file here. mol2_aa (mol2 amber atoms) option defines whether the atom types in the MOL2 file are in SYBYL or AMBER definition. We recommend using SYBYL. LiBELa internally converts this types to AMBER types using GAFF and AMBERFF99 force field parameters.

The third section (#force field parameters) defines how the interaction energies should be computed. LiBELa has 4 different scoring functions:

0. Smoothed AMBER force field + an empirical solvation function;
1. Smoothed AMBER force field;
2. AMBER force field + empirical solvation function;
3. AMBER force field

The option _scoring_function_ expects to receive one of these options (0-3). The options deltaij and deltaij_es define the smoothing parameters for the Smoothed potential and are relevant only if scoring_function is set to 0 or 1. The option use_grids define if the interaction energy will be computed directly from the atomic coordinates (slower) or through pre-computed grids. The size of the grid box is defined with the option (_grid_box_). The grid is computed defining the center of the box at the center of mass of the reference ligand. Finally, if the potential grids have to be computed, the option _write_grids_ should be called defining the name of the file where the grids will be saved. If grids were previously computed, it can be loaded with the option _load_grids_, followed by the file name.

The _Optimization_ option defines parameters for the two optimization steps in LiBELa. _search_box_ defines the maximum allowed translation for the ligand in each direction. A full rotation over Euler's angles is always allowed. The _minimization_tolerance_ defines the convergence of the optimization methods, while _minimization_delta_ defines the step for optimization. Different optimization algorithms can be used within LiBELa:

For overlay optimization, the following methods can be used:
* lbfgs - [Low-storage BFGS] (http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Low-storage_BFGS)
* ln_auglag - [Augmented Lagrangian algorithm](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Augmented_Lagrangian_algorithm)
* ld_auglag - [Augmented Lagrangian algorithm](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Augmented_Lagrangian_algorithm)
* mma - [Method of Moving Asymptotes] (http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#MMA_.28Method_of_Moving_Asymptotes.29_and_CCSA)
* subplex - [Subplex] (http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Sbplx_.28based_on_Subplex.29)
* cobyla - [Constrained Optimization BY Linear Approximations](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#COBYLA_.28Constrained_Optimization_BY_Linear_Approximations.29)
* crs - [Controlled Random Search](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Controlled_Random_Search_.28CRS.29_with_local_mutation)
* direct - [ DIviding RECTangles algorithm] (http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#DIRECT_and_DIRECT-L)
* none

For energy optimization, the following methods can be used:
* lbfgs - [Low-storage BFGS] (http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Low-storage_BFGS)
* cobyla - [Constrained Optimization BY Linear Approximations](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#COBYLA_.28Constrained_Optimization_BY_Linear_Approximations.29)
* crs - [Controlled Random Search](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Controlled_Random_Search_.28CRS.29_with_local_mutation)
* direct - [ DIviding RECTangles algorithm] (http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#DIRECT_and_DIRECT-L)
* ld_auglag - [Augmented Lagrangian algorithm](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Augmented_Lagrangian_algorithm)
* ln_auglag - [Augmented Lagrangian algorithm](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Augmented_Lagrangian_algorithm)
* mma - [Method of Moving Asymptotes] (http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#MMA_.28Method_of_Moving_Asymptotes.29_and_CCSA)
* simplex
* stogo
* isres
* esch
* subplex
* SA
* none