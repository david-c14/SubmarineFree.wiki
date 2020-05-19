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


## Algorithm

![Path through the gradient space](https://github.com/david-c14/media/blob/master/noise_path.svg)
*figure 1.*

We define a rectangular grid, and at each node specify a gradient in a random direction. As the algorith proceeds it will follow the red path. The speed of motion in the x direction (left to right) is controlled by the 1V/oct input to the device, and is scaled such that an input at 0V will move 261.625 grid square every second. (i.e. middle C).  The speed of motion in the y direction (upwards) is controlled by the evolution input to the device, and is constrained to be non-negative. When the evolution is 0, there is no upward motion and the resulting waveform repeats every time that the path wraps from the right-hand edge back to the left. A positive evolution results in a waveform which changes over time.

Because the evolution value is constrained, the algorithm tracks only 1 row of grid squares. Once the path reaches the top of the row, the gradients from the nodes at the top of the row are copied down to the bottom nodes, and a new set of gradients are randomly selected for the nodes at the top. In this way a random grid of fixed width, but infinite length is simulated. If evolution were not constrained in this way, it would be possible to move back down the grid, and there would be a need to remember all the previous random node values.

![Skew rectangular grid to simplex grid](https://github.com/david-c14/media/blob/master/noise_grid_row.svg)
*figure 2.*

A single row of the rectangular grid, can be skewed into a row of 2D simplices (equilateral triangles). By doing this, any point in the rectangular grid now falls into a simplex and the noise value of that point is a summation of the contributions of the nodes at the three corners of the simplex. The point also lies within one of the original square cells in the grid, so there is a fourth node for that cell. However, we arrange that the contribution of each node falls away to zero at the edge of the simplex. The result of this is that of the 4 nodes, the one which is furthest away from the point (after skewing) makes no contribution to the result.

![Detail of the calculations of a single cell](https://github.com/david-c14/media/blob/master/noise_grid_cell.svg)
*figure 3.*

For a given point in the gradient space we can determine which rectangular grid cell the point falls into. The point is depicted as a small circle. The point and corresponding grid are skewed into a pair of equilateral triangles. 

Each node of the has an associated randomly chosen gradient vector (depicted in blue), and there is a corresponding displacement vector between the node and the point (depicted in red). To calculate the contribution each node provides to the noise value for that point in space: 
- we first calculate the dot product between the gradient vector and the displacement vector.
- Then we adjust this by some function of the magnitude of the displacement vector so that the contribution falls away as the point is further from the node.

If we assume that the length of the grid square edge is 1, then the corresponding edges of the simplices are also 1. If we arrange for the displacement function to fall to zero at a distance of <img src="https://render.githubusercontent.com/render/math?math=\frac{\sqrt{3}}{2}">, then the contribution of any node outside of the simplex is 0 and we can restrict our calculations just to the bounding simplex (or indeed grid cell) and not worry about anything further afield.

## Code

```C++
	struct Gridcell {
		float llx;// x-coord lower left
		float lrx;// x-coord lower right
		float ulx;// x-coord upper left
		float urx;// x-coord upper right
		float lly;// y-coord lower left
		float lry;// y-coord lower right
		float uly;// y-coord upper left
		float ury;// y-coord upper right
	};

	const unsigned int maxGridWidth = 16;

	float sineLookup[16] = {
		0.195090322016128f,
		0.555570233019602f,
		0.831469612302545f,
		0.980785280403230f,
		0.980785280403230f,
		0.831469612302545f,
		0.555570233019602f,
		0.195090322016128f,
		-0.195090322016128f,
		-0.555570233019602f,
		-0.831469612302545f,
		-0.980785280403230f,
		-0.980785280403230f,
		-0.831469612302545f,
		-0.555570233019602f,
		-0.195090322016128f
	};

	alignas(64) Gridcell grid[maxGridWidth];
	__m128i lfsr;
	int effectiveGridWidth = 4.0f;
	float x = 0.0f;
	float y = 0.0f;

	inline float noiseFunction(float xoffset)
	{
		int cell = (int)xoffset;
		xoffset = xoffset - cell;
		cell %= effectiveGridWidth;

		__m128 dvX = _mm_set_ps(xoffset - 1.0f, xoffset, xoffset - 1.0f, xoffset);
		__m128 dvY = _mm_set_ps(y - 1.0f, y - 1.0f, y, y);

		dvY = _mm_mul_ps(dvY, _mm_set1_ps(0.5f));
		dvX = _mm_sub_ps(dvX, dvY);
		dvY = _mm_mul_ps(dvY, _mm_set1_ps(1.73205080757f));

		__m128 dot = _mm_add_ps(_mm_mul_ps(dvX, _mm_load_ps(&(grid[cell].llx))), _mm_mul_ps(dvY, _mm_load_ps(&(grid[cell].lly))));

		dvX = _mm_mul_ps(dvX, dvX);
		dvY = _mm_mul_ps(dvY, dvY);
		dvX = _mm_sub_ps(_mm_set1_ps(0.75f), _mm_add_ps(dvX, dvY));
		dvX = _mm_max_ps(dvX, _mm_set1_ps(0.0f));
		dvX = _mm_mul_ps(dvX, dvX);
		dvX = _mm_mul_ps(dvX, dvX);
		dvX = _mm_mul_ps(dvX, dot);
		alignas(16) float nodes[4];
		_mm_store_ps(nodes, dvX);
		return (nodes[0] + nodes[1] + nodes[2] + nodes[3]);
	}
```

The `Gridcell` structure contains the 8 floating point values which represent the gradient vectors at the 4 corners of a grid cell. They are arranged in a particular fashion. All four x values are given first followed by the four y values in the same order. This is to allow the 4 fold SSE calculations on the x and y values, and subsequently to allow the correct calculation of vector magnitudes and dot products, where it is necessary to associate each pair of x and y values.

The `sineLookup` is a table of 16 sine values. Starting with sin(π/16) and proceeding in increments of π/8; 16 values evenly distributed around a circle but with neither horizontal, vertical nor primary diagonal values present. This table is used directly to lookup x values when new gradient vectors are required, and the same lookup into the table, rotated through 4 places gives a cosine value. Then result is that every gradient vector selected by this process is a unit vector.

`grid[maxGridWidth]` is a representation of a single row of the gradient space. As explained above, only a single row of grid cells is required because the direction of travel through the space is restricted. The space is 16 cells wide. Every node value is duplicated within this arrangement, the right node values of a cell are also found as the left node values in the previous cell. (The extreme nodes are also duplicated, so that the noise is continuous as the path wraps from the right hand edge to the left.)  This duplication means that the SSE code can always work with a set of values which align with 16-byte memory boundaries.  In fact the array is aligned to 64-byte boundaries; this ensures that both the x and y values will fall within the same cache-line, useful since both will be by the calculation, but other cells will not.

`lfsr` is a parallelised random number generator as described in [another article](Parallel-random-number-generator)

The noise function operates on the x and y values of a point in the gradient space, and returns a value for the noise at that point. Because the SN-101 devices can produce fractal noise by adding in harmonic signals, the function operates on a x value passed into it as `xoffset`. It may be called several times, each time to produce a different harmonic. The y value however is always the same for each of these harmonic signals and so is accessed directly.

`cell` is the integer value of `xoffset` and after modulo reduction to the current width of the gradient space; it is used as a lookup into the `grid` array. `xoffset` is then reduced to its fractional component. `xoffset` and `y` now represent a point within the selected cell.

registers `dvX` and `dvY` are loaded with the distances from `xoffset` and `y` to the corners of the cell. They now represent the 4 displacement vectors from the square cell corners to the point of interest.

`dvX` and `dvY` are now skewed. They now reflect the displacement vectors to the point of interest within the simplex grid cell (the red arrows in figure 3.)

`dot` is the dot product of these displacement vectors and the gradient vectors stored in the `grid` array. The x and y gradient vector values from the selected cell in the array are loaded, multiplied by `dvX` and `dvY` respectively and then summed.

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math={\displaystyle \overrightarrow{g} \cdot \overrightarrow{d} = g_x \times d_x %2B g_y \times d_y }">
<br /><br />
</div>

`dvX` and `dvY` are multiplied by themselves and added together. This gives the square of the magnitude of the displacement vector. This is then subtracted from 3/4, and clamped to zero if it goes negative. This is the term that ensures that the closer the point of interest is to a node, the more influence that node has on the output. But the influence falls to zero beyond the boundaries of the simplex.

This contribution weighting is squared twice more to give a sharp *x<sup>8</sup>* exponential drop-off; and then it is multiplied by the dot product.  Finally the contributions from each of the 4 grid cells are summed.

The result is normalised outside of this function after all the harmonics are summed.