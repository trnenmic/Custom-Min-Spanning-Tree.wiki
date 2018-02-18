# Custom Minimal Spanning Tree

## Description 
Considering the theory, the technical advisory board of the observatory has decided that the network building strategy should include three basic rules:

1. The graph has to be a tree.
2. The graph should contain maximum possible number of edges of some particular length, regardless of the cost associated with those edges.
3. The total sum of edge-lengths of resulting graph respecting the first and the second rule should be minimized.

The total sum of edge lengths of the resulting graph is equal to the sum of lengths of all connections in the network.
![Image 1](https://i.imgur.com/kWlbEW3.png)

_Image 1. Schemes of possible connections between graph nodes. Possible connections are depicted as edges. The connections which may form the desired spanning tree are highlighted in red. The cases a), b), c) correspond to the Examples 1, 2, 3 below. In some cases (e.g. in cases b and c) more than one spanning tree may satisfy the problem demands. However, all such spanning trees share the same total length. The case a) illustrates the importance of rule 3. There exist spanning trees containing edges (1, 5) and (5, 4) which satisfy rule 2 but do not satisfy rule 3 as the total length of any of them is at least 17._

## Task
List of all possible connections between the nodes and the respective connection lengths is given. Calculate the total length of a spanning tree which satisfies all three rules presented in description.