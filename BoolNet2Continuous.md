**Author(s)**: Juan A. Arias Del Angel    
**Advisor**: Dra. Mariana Benitez Keinrad  
**Laboratory**: Laboratorio Nacional de Ciencias de la Sostenibilidad (Lancis)   
**Short description (80 characters)**: Translate a Boolean model into a system of ODEs   
**Project**: [[Curso: Biología de Sistemas 2017-1|Curso: Biología de Sistemas 2017-1]]   
**Code**: [[BoolNet2Continuous|https://github.com/LabGeMEDEP/LabGeMEDEP/tree/master/CursoBiologiaSistemas2016/BoolNet2Continuous]]   
**License**: [[GNU GPL v.3.0|https://github.com/LabGeMEDEP/LabGeMEDEP/blob/master/LICENSE]]   
**Language (with version)**: R 3.2.3   
**Dependencies**: Perl v5.24.0, deSolve (R library)   


## Description
Translate a Boolean model into a system of ODEs. For each Boolean variable in the model, an analogous continuous variable is created by transforming the original Boolean functions into Fuzzy logical functions and describing the rate by ODEs.

### Inputs 
a) Net (file). A text plain file containing the variables and their respective Boolean functions in the format o BoolNet.  
b) eq (character string). A string specifying the equations employed to described the rate of change. Values: Villarreal or SQUAD. Default: SQUAD  
c) logic (character string). A string specifying the fuzzy logic to create fuzzy logic functions for the variables in the model. Values: Zadeh or Probabilistic. Default: Zadeh.   
d) sep (character). A character specifying the separator between targets and factors as employed in the BoolNet format. Default: ',' (comma).   
e) mutants (vector of strings). A vector containing the name of the nodes to simulate mutants. Mutatins are simulated by set the change rate to zero for each node in the vector. Please note that at difference of BoolNet networks, the state is not fixed and instead the state for the "mutant" nodes set in the intitial condition is mantained. Default: None  
f) keep.input (Boolean value). A logic value to indicate if the change rate of inputs nodes (those in the form 'A, A') has to be set to zero or not. Default: False  

### Outputs
A function containing a system of ODEs being able to be simulated using odeSolve R package.    
A vector called 'parameters' containing the default parameters of the model.   
A vector called 'state' containing the default initial condition.  

### Functions (optional)

### Examples
Example 1: Perform a basic translation of a Boolean Network to a Continuos model.  

    library(deSolve)
    
    network = BoolNet2ToContinuous("Arabidopsis_thaliana_CC.net")
    
    times = seq(0, 20, by = 0.1)
    o = ode(y = state, times = times, func = network, parms = parameters)
    
    colores = rainbow(length(state),start=0.1,end=1)
    
    plot(o[,1], o[,2], ylim=c(0, 1), type = "l", col=colores[1], xlab="Timesteps", ylab="Relative activity", cex = 0.75)
    
    for(n2 in 2:length(state)){
        lines(o[,1],o[,(n2+1)], col=colores[n2])
    }
    
    legend("topright", lwd=2, names(state), col=colores, cex=0.6, box.lwd = 0, box.col = "white", bg = "white") 

Example 2: Perform Boolean to Continuous model translation and introduce mutations and varies the behaviour of input nodes.

    library(deSolve)
    
    par(mfrow = c(1,2))
    network = BoolNet2ToContinuous("red_problema6.net.txt", logic = "Probabilistic", eq = "Villarreal",     mutants = c("SEP", "AG"), keep.input = T)
    
    # Set the value of the input node UFO to 0.25. In this case the value remains as 0.25 since keep.input = T.
    state[12] = 0.25
    times = seq(0, 20, by = 0.1)
    o = ode(y = state, times = times, func = network, parms = parameters)
    
    colores = rainbow(length(state),start=0.1,end=1)
    
    plot(o[,1], o[,2], ylim=c(0, 1), type = "l", col=colores[1], xlab="Timesteps", ylab="Relative activity", cex = 0.75)
    
    for(n2 in 2:length(state)){
        lines(o[,1],o[,(n2+1)], col=colores[n2])
    }
    
    legend("topright", lwd=2, names(state), col=colores, cex=0.6, box.lwd = 0, box.col = "white", bg = "white") 
    
    network = BoolNet2ToContinuous("red_problema6.net.txt", logic = "Probabilistic", eq = "Villarreal", mutants = c("SEP", "AG"), keep.input = F)
    
    # Set the value of the input node UFO to 0.25. In this case the value is allowed to change since keep.input = F.
    state[12] = 0.25
    
    times = seq(0, 20, by = 0.1)
    o = ode(y = state, times = times, func = network, parms = parameters)
    
    colores = rainbow(length(state),start=0.1,end=1)
    
    plot(o[,1], o[,2], ylim=c(0, 1), type = "l", col=colores[1], xlab="Timesteps", ylab="Relative activity", cex = 0.75)
    
    for(n2 in 2:length(state)){
        lines(o[,1],o[,(n2+1)], col=colores[n2])
    }
    
    legend("topright", lwd=2, names(state), col=colores, cex=0.6, box.lwd = 0, box.col = "white", bg = "white") 




### Exceptions and special cases (optional)
Does not accept networks with input nodes (yet).

### Errors (optional)
So far, the only valid separator in the BoolNet file is the comma (','). In future version this will change.

### Comments: 
Be sure that the perl script be in the current working directory (also to be corrected.)

## Related code (optional)


## Others (optional)