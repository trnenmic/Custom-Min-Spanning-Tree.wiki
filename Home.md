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

## Input
The first line of the input consists of two integers N and M separated by space. Value N is the number of detectors. Value M is the number of possible connections between pairs of detectors. Next, there are M lines, where each line represents one possible connection. The line contains three integers D1, D2, L separated by space, meaning that the length of possible connection between detectors D1 and D2 is equal to L. The detectors are numbered from 1 to N. The possible connections are listed in a random order. It holds N ≤ 30000 and M ≤ 300000. Each length is at most 109.

## Output
The output is one line containing the minimum total length of the required network. The result is not greater than 260.

## Example 1
### Input
5 6

1 2 6

2 3 6

5 3 1

5 4 5

1 5 5

4 1 2

### Output
15

Example 1 input data and the resulting network are depicted in Image 1 a).
## Example 2
### Input
5 9

1 2 1

2 4 3

4 3 2

3 1 2

1 4 2
3 5 2
1 5 1
2 5 1
4 5 3
### Output
7
Example 2 input data and the resulting network are depicted in Image 1 b).
## Example 3
### Input
9 20
1 2 5
2 3 1
3 4 2
4 5 2
5 6 1
6 7 7
7 8 6
8 1 6
9 1 5
9 2 7
9 3 3
9 4 5
9 5 4
9 6 7
9 7 4
9 8 3
7 1 4
1 3 6
3 5 2
5 7 3
### Output
19