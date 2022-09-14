# Percolation App

![Percolate App](https://github.com/jekeymer/Percolate/blob/main/percolate.png)

The App is an application of [Percolation Theory](https://en.wikipedia.org/wiki/Percolation_theory) in the square 2D lattice.

It uses the [Hoshel-Kopelman algorithm](https://en.wikipedia.org/wiki/Hoshen%E2%80%93Kopelman_algorithm#Percolation_theory) (HK), to detect clusters in a percolation map of probability p. The HK algorithm is a version of the [Union Find algorithm](https://en.wikipedia.org/wiki/Disjoint-set_data_structure). The C language implementation of the HK algorithm is thanks to:

https://gist.github.com/tobin/909424

The code from this gist is mostly encapsulated in the "myHK.h" file of this repository. Read the [README](https://github.com/jekeymer/Percolate/blob/main/README.md) file for more details. 


