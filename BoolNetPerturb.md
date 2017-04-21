**Author(s)**: Mariana Esther Martínez Sánchez   
**Short description (80 characters)**: R package to study robustness and plasticity in regulatory networks   
**Project**: [[CD4+ T cells|CD4+ T cell]]    
**Code**: [[BoolNetPerturb|https://github.com/mar-esther23/boolnet-perturb]]   
**License**: [[GNU GPL v.3.0|https://github.com/LabGeMEDEP/LabGeMEDEP/blob/master/LICENSE]]   
**Language (with version)**: R 3.3.3   
**Dependencies**: BoolNet   


## Description
The BoolNetPerturb package adds functions to BoolNet for perturbing Boolean Regulatory Networks. This functions can be used for the study of biological systems. This package is capable of labeling states, simulating multiple knock-outs and over-expressions and simulating fixed and transient perturbations in the states and trajectory of a network. 

### Inputs 
The inputs change depending on the function, see the documentation for more information.
* Network in boolnet format
* List of states
* Type of perturbation (see functions)
* Target nodes
* Environments
* Labelling rules

### Outputs
The outputs change depending on the function, see the documentation for more information.
* Simulations and attractors after a perturbation

### Functions (optional)
* attractor2dataframe	Convert attractor to data frame.
* attractorsLists2Dataframe	Convert a list of attractors to a data frame.
* int2binState	Convert integer to binary state vector with node names. '
* isGeneInput	Determine if a node is an input of the network.
* labelAttractors	Label attractor.
* labelState	Label a state.
* perturbNetworkFixedNodes	Perturb network functions.
* perturbPathToAttractor	Perturb network state or trajectory.
* setStateValues	Modify state, set new value to target nodes.

### Examples
See [[Tutorials|https://github.com/mar-esther23/boolnet-perturb/tree/master/tutorials]]

### Exceptions and special cases (optional)

### Errors (optional)


## Related code (optional)


## Others (optional)