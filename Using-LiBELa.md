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

The first section (#mode) indicates that docking mode is to be used.