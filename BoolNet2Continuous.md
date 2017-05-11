**Author(s)**: Juan A. Arias Del Angel    
**Advisor**: Dra. Mariana Benitez Keinrad  
**Laboratory**: Laboratorio Nacional de Ciencias de la Sostenibilidad (Lancis)   
**Short description (80 characters)**: Translate a Boolean model into a system of ODEs   
**Project**: [[Curso: Biología de Sistemas 2017-1|Curso: Biología de Sistemas 2017-1]]   
**Code**: [[BoolNet2Continuous|https://github.com/LabGeMEDEP/LabGeMEDEP/tree/master/CursoBiologiaSistemas2016/BoolNet2Continuous]]   
**License**: [[GNU GPL v.3.0|https://github.com/LabGeMEDEP/LabGeMEDEP/blob/master/LICENSE]]   
**Language (with version)**: R 3.2.3   
**Dependencies**: Perl v5.24.0   


## Description
Translate a Boolean model into a system of ODEs. For each Boolean variable in the model, an analogous continuous variable is created by transforming the original Boolean functions into Fuzzy logical functions and describing the rate by ODEs.

### Inputs 
a) Net (file). A text plain file containing the variables and their respective Boolean functions in the format o BoolNet.  
b) eq (character string). A string specifying the equations employed to described the rate of change. Values: CarlosVillarreal or LuisMendoza. Default: LuisMendoza  
c) logic (character string). A string specifying the fuzzy logic to create fuzzy logic functions for the variables in the model. Values: Fuzzy (i.e. Zadeeh) or Probabilistic. Default: Fuzzy [Cambiar el nombre de los parámetros. Dado que ambos son fuzzy es confuso.]  
d) mode (character string). Values: Deterministic. [Eliminar en la revisión]  
**Próximas opciones**  
e) sep = ",  

### Outputs
A function containing a system of ODEs being able to be simulated using odeSolve R package.

### Functions (optional)

### Examples
    network = BoolToContinuous("Arabidopsis_thaliana_CC.net")
    
    # Parameter list may vary depending on the eq chosen.
    parameters = c(h = 50, alphaCYCD31 = 1,
    alphaSCF = 1,
    alphaRBR = 1,
    alphaE2Fa = 1,
    alphaE2Fb = 1,
    alphaE2Fc = 1,
    alphaE2Fe = 1,
    alphaMYB77 = 1,
    alphaMYB3R14 = 1,
    alphaCYCB11 = 1,
    alphaCDKB11 = 1,
    alphaCYCA23 = 1,
    alphaKRP1 = 1,
    alphaAPCC = 1)
    
    # Set the initial state of the system
    state = c(CYCD31 = 1, SCF = 0, RBR = 0, E2Fa = 0, E2Fb = 0, E2Fc = 0, E2Fe = 0, MYB77 = 0, MYB3R14 = 0, CYCB11 = 0, CDKB11 = 0, CYCA23 = 0, KRP1 = 0, APCC = 0)
    times = seq(0, 20, by = 0.1)
    
    
    o = ode(y = state, times = times, func = network, parms = parameters)
    colores = rainbow(length(state),start=0.1,end=1)
    
    
    # Plot results
    plot(o[,1], o[,2], ylim=c(0, 1), type = "l", col=colores[1], xlab="Timesteps", ylab="Relative activity", main = "LM/Zadeh logic", cex = 0.75)
    
    for(n2 in 2:length(state)){
        lines(o[,1],o[,(n2+1)], col=colores[n2])
    }
    
    # Add legend
    legend("topright", lwd=2, names(state), col=colores, cex=0.6, box.lwd = 0, box.col = "white", bg = "white") 

### Exceptions and special cases (optional)
Does not accept networks with input nodes (yet).

### Errors (optional)
So far, the only valid separator in the BoolNet file is the comma (','). In future version this will change.

### Comments: 
Be sure that the perl script be in the current working directory (also to be corrected.)

## Related code (optional)


## Others (optional)