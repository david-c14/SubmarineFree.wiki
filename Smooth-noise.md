# The smooth noise algorithm in the SN-101

*This is a work in progress*

## Abstract

The SN-101 generates a random waveform with an associated fundamental frequency, but with random peaks and troughs. It borrows heavily from Ken Perlin's [simplex noise algorithm](https://en.wikipedia.org/wiki/Simplex_noise) but is significantly modified in a few aspects to improve efficiency where the downsides are not significant for this use-case. 

The implementation has been designed to be parallelised using SSE.

## Background

A good explanation of the original simplex noise algorithm can be found [here](http://webstaff.itn.liu.se/~stegu/simplexnoise/simplexnoise.pdf).

The SN-101 algorithm differs from 2D simplex noise in the following ways:
- The gradient vectors for nodes are selected randomly, rather than deterministically via a hash. The hash lookup in the original algorithm allows for repeatability which is not needed here. Instead, a random evolution is desirable.
- The skew transformation is simplified. This is possible because the algorithm can only traverse the gradient space in one direction, and therefore it is feasible to maintain a small window of the gradient space and discard regions once the algorithm has progressed.
- The simplex determination step (figuring out which simplex applies to a given point in a 2D hypercube) is not necessary. In the non-parallel algorithm this step reduces the number of nodes to be calculated. However in the 2D case using SSE, 4 nodes can be calculated as quickly as 3. The contribution of the extra node falls to 0 automatically and so all 4 nodes can be calculated in parallel and summed.

## Code

```C++

