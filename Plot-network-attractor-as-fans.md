**Author(s)**: Mariana Esther Martínez Sánchez   
**Short description (80 characters)**: Plot the attractor of a boolean network with fans.   
**Project**: [[CD4+ T cell|CD4+ T cell]]   
**Code**: [[plotNetAttrFans.py|https://github.com/LabGeMEDEP/LabGeMEDEP/blob/master/CD4Tcell-MEMS/plotNetAttrFans]]   
**License**: [[GNU GPL v.3.0|https://github.com/LabGeMEDEP/LabGeMEDEP/blob/master/LICENSE]]   
**Language (with version)**: Python 2.7   
**Dependencies**: logging, networkx, matplotlib, math, colorsys, random 


## Description
Plot a state transition graph (directed tree) with fans.   
    The graph should be a TREE except for the root, the nodes have only one succesor and many predescesors. Also, the graph should have only one ROOT, the root can be a single node or cycle.   
    If the color and size of the root nodes are previously defined as attributes it will respect them and use them as a basis for coloring. The color most be a float, that will be evaluated according to cmap. The resulting network will have a color attribute as hsv.   
    In particular it was designed for the state transitions graphs that are the result of synchronous directed boolean networks. This representation was inspired by Maximino Aldana's graphs.


### Inputs 
G:      nx Digraph to plot   
root_size:  size of root nodes   
fan_radius: radius of fan   
spread:     spread of fan   
coloring:   algorithm for coloring   
    'layer':  the layer has the similar color   
              parent color + color_gradient + color_random,   
    'random': each fan has a random color   
color_gradient: change between fans color   
color_random:   random change between fans color   
cmap:       cmap to color grap.   
plot:       if true plots graphs,  
            if string saves in file plot   

### Outputs
G:      nx DiGraph with x, y, size and color attributes.   
plot:   matplotlib plot with attractor   

### Functions (optional)

### Examples
Code to plot the cell cycle using data from 'StrikingAtCC.csv'

    fan_radius = 750
    root_size = 150
    spread = 60
    
    color_gradient = 0.025
    color_random = 0.05
    coloring = 'layer'
    cmap = 'hsv'
    
    # Open network
    G = nx.DiGraph()
    f = open('StrikingAtCC.csv')
    for line in f:
        line = line.strip().split(',')
        G.add_edge(int(line[0]), int(line[1]))
    f.close()
    print len(G)
    
    # set default colors
    G.node[2346 ]['color'] = 0.33 #G1 g
    G.node[10508]['color'] = 0.33 #G1 g
    G.node[8193 ]['color'] = 0.00 #S  r
    G.node[9345 ]['color'] = 0.00 #S  r
    G.node[10113]['color'] = 0.00 #S  r
    G.node[14273]['color'] = 0.16 #G2 y
    G.node[5887 ]['color'] = 0.16 #G2 y
    G.node[7165 ]['color'] = 0.16 #G2 y 
    G.node[6589 ]['color'] = 0.66 #M  b
    G.node[6461 ]['color'] = 0.66 #M  b
    G.node[6462 ]['color'] = 0.66 #M  b
    
    plotNetworkFans(G, root_size, fan_radius, spread, 
        coloring, color_gradient, color_random , cmap, plot=True)

![](https://github.com/LabGeMEDEP/LabGeMEDEP/blob/master/CD4Tcell-MEMS/plotNetAttrFans/CCattractor.png)


### Exceptions and special cases (optional)

### Errors (optional)


## Related code (optional)


## Others (optional)