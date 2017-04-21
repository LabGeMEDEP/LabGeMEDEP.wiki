**Author(s)**: Mariana Esther Martínez Sánchez   
**Short description (80 characters)**: Takes rules in boolnet format and returns a networkx DiGraph.   
**Project**: [[CD4+ T cell|CD4+ T cell]]   
**Code**: [[boolnet2networkx.py|https://github.com/LabGeMEDEP/LabGeMEDEP/blob/master/CD4Tcell-MEMS/boolnet2networkx.py]]   
**License**: [[GNU GPL v.3.0|https://github.com/LabGeMEDEP/LabGeMEDEP/blob/master/LICENSE]]   
**Language (with version)**: Python 2.7   
**Dependencies**: networkx   


## Description
Takes rules in boolnet format and returns a networkx DiGraph.
Ignores sign of boolean rules, only returns edges.

### Inputs 
filename   path to file with network in boolnet format
header   True/False to ignore header
comment   string with comment character, default '#'

### Outputs
G   networkx DiGraph

### Functions (optional)

### Examples
    import networkx as nx   
    G = nx.DiGraph()   
    G = boolnet2networkx('example_net.txt')   
    G.nodes()    
    G.edges()   



### Exceptions and special cases (optional)

### Errors (optional)


## Related code (optional)


## Others (optional)