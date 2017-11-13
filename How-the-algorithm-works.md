# CPPN

A CPPN (Compositional Pattern Producing Network) represents a (multi-variate) mathematical function. It maps a multi-dimensional input to an output value (potentially multi-dimensional). We use this approach to generate networks, in that we query the CPPN with a pair of coordinates. Each coordinate represents a single node of our network. By feeding the CPPN with two coordinates, we determine the connection weight between the two nodes (or, in case it is below a threshold, no connection at all). Other properties of the network can be calculated in the same way.

# Substrate / Placement

As we have to pass in pairs of coordinates into the CPPN, we need to know, which coordinates to pass into it. This we call the substrate or placement. We haven't done much research in this area yet. We need to know the potential number of nodes. The placement should not be too important, as the goal is to optimize the CPPN in order to construct good graphs. So, keeping the placement fixed should be ok.

