Based on the sse_mathfun_sincos function.

The cephes library function that this is based on calculates sine or cosine using a Taylor polynomial with 4 terms (7th or 8th order poly because alternate coefficients are 0 and therefore ignored).  This has reasonably accuracy to the limits at -π, +π. But it has remarkable accuracy between -π/4, π/4.  The downside of using this limited range is 3 sets of flipping to extend a pair of calculations across all 8 of the 45° segments that can be mapped.

If we don't need that much accuracy we could use a simpler scheme where we just calculate the entire range from -π to +π with a single poly (or both if we want to do cosines at the same time) A 6 term poly (11th or 12th order) has a maximum error of less that 4.66e-4 at the limit.

Furthermore rather than calculated sin(x) where x is in radians. We can calculate sin(2πx) where x is in turns. We can recalculate the coefficients of the polynomials to factor in 2π for x. This has the advantage that we can modulate the input phase to 0 ≤ x < 1. This keeps the phase in line with the non-trigonometric waveforms (square, saw, tri) working directly from a modf modulator. We avoid the need to multiply by 2π, and swapping out the polynomial coefficient constants one for another has no net cost.

After modulation, we subtract 0.5f from the input value x. This shifts the range of the calculation to -0.5 ≤ x < 0.5 turns, (π ≤ x < π radians), and compensate for that by flipping the result of the calculation, or better yet flipping the sign of the coefficients.

The first 12 coefficients (2ⁿπⁿ/n!) are:
```
6.283185307179590
19.739208802178700
41.341702240399800
64.939394022668300
81.605249276075000
85.456817206693700
76.705859753061400
60.244641371876600
42.058693944897600
26.426256783374400
15.094642576823000
7.903536371318470
3.819952584848280
```
