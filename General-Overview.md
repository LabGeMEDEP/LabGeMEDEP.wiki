## Bottom-up approach to systems biology

The resources presented here integrate a simulation framework to approach System Biology questions with a bottom-up perspective that aims at going beyond the description of the components involved in complex biological systems, to search for mechanistic understanding of complex behaviors at different levels of biological organization: regulatory networks and other types of biological networks (eg., metabolic), cell differentiation, morphogenesis, ecological and evolutionary developmental processes, etc. The work done with the type of simulation resources integrated in this repository should benefit from the continuous feedback with experimental biologists that are expert in the systems under study. 

The approach that has been followed in the LabGeMEDEP include:

0. Determine a thouroughly studied regulatory module (or modules) implied in cellular or morphogenetic processes that suggest an underlying generic and robust system-level mechanism to be discovered and/or further studied
1. Integrate available experimental data concerning the system.
2. Determine the components of the system to be studied using dynamic network models. Such components may be genes, proteins, metabolites or other types of entities of chemical or physical nature that are relevant for the system under consideration.
3. Define an overall structure of interactions among the components based on available experimental data. Such structure should include which components interact with which others withing the system under study, and the logical functions with which such components interact. There exist multiple [[modeling formalism and approaches|Modeling Formalism]], but we propose to start the system's analysis with a Boolean approach.
4. Study the dynamics of the system to recover: a) the attractors, b) basins of attraction, c) transitory trajectories in cases that their analyses becomes relevant. Compare recovered attractors and behavior of the model proposed, with expected biologically reported configurations.
5. Validation of the model via different [[robustness analyses|Robustness]] (small perturbations in the truth tables, transient perturbations in the value of the nodes, simulate loss and gain of function mutations, etc).
6. Extend the Boolean model to a [[different formalism|Modeling Formalism]], including continuous and stochastic models that better captures the behavior of the system under study. Such extensions may include: continuous models, stochastic models, etc.
7. Perform analyses of the [[epigenetic landscape|Epigenetic Landscape]] that emerge from the postulated network model under consideration.
8. Controllability of the regulatory module under study.
9. Coupled Regulatory Modules: a) Propose a meta-network of coupled modules via movement of the module´s components, b) couple module with other modules, or c) with physico-chemical fields.
10.  Multi-level modeling approaches: (a) Physico-chemical fields. (b) Pots models. 

