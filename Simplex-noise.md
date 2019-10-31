2d simplex noise usually starts with a skew along the xy axis. Given the intended isotropy of the noise, it should make no difference that this assumes a simplex grid which has no prime axes in common with the resulting square grid.

However for my limited simplex space, it would be easier to start with a nominally square grid, and treat it as a simplex grid for just some parts of the algorithm. 

Therefore, instead of the standard skew transform which adding to both x and y a factor of `(sqrt 3 - 1)/2 * (x + y)`
Instead a transform from a simplex grid aligned on the square grid x axis.

```
x => x + y/sqrt(3)
y => 2y/sqrt(3)
```

This can be computationally achieved as 

```
y = y/sqrt(3);
x += y;
y += y;
```

A Single line of square cells (bounded by two parallel rows of nodes) can thus be mapped from a single line of equilateral triangles of unit side length.

The actual altitude of the simplex is `sqrt(3)/2`  and the transform will map it to 1. But this is not particularly relevant to the application in mind, because the scale of the y dimension is not apparent in the resulting output noise. 

The corresponding inverse transform would be:

```
y = y/2;
x -= y;
y *= sqrt(3)
```

obviously sqrt(3) and its inverse should be pre-calculated.
