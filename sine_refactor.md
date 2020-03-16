# Refactoring the SSE sine approximation for a specific use-case

In my code for the [PO-204 Phase Modulation Engine](https://github.com/david-c14/SubmarineFree/blob/45667a9ac9ec5a14d1256fb5db28bbc79ec20c62/src/PO2.cpp#L74) I have made use of a fast approximation of the sine function which takes an SSE2 register containing 4 floating point angles, and returns 4 floating point sine values. 

This is not my code, I copied it from the [VCVRack api](https://github.com/VCVRack/Rack/blob/476a49b33b0539b825f53a51bfa7758558433ecc/include/simd/sse_mathfun.h#L209) but that wasn't it's original source either.

The thing is, that I have altered what I copied, and the result is slightly less accurate than the original. Why did I do it?

First, it might help to make sure that you understand the principle of the fast approximation in the first place:

[Wikipedia](https://en.wikipedia.org/wiki/Taylor_series) has an excellent article on the idea of using a polynomial expression to approximate a function, within a limited range of values.

The original code uses this approach, it calculates a 7th order polynomial. This diagram shows that polynomial (in pink), and the sine wave which it approximates (in blue).

![7th Order Sine approximation](https://github.com/david-c14/media/blob/master/500px-Taylorsine.png)

Mathematically, this approximation is:

![](https://github.com/david-c14/media/blob/master/sin_approx_classic.png)

if we expand it, it looks like this:

![](https://github.com/david-c14/media/blob/master/sin_approx_poly.png)

and we can see that the coefficients of this expansion, match the coefficients of the original code that I copied:

```c++
	__m128 y2 = _mm_set_ps1(-1.9515295891E-4);
	y2 = _mm_mul_ps(y2, z);
	y2 = _mm_add_ps(y2, _mm_set_ps1(8.3321608736E-3));
	y2 = _mm_mul_ps(y2, z);
	y2 = _mm_add_ps(y2, _mm_set_ps1(-1.6666654611E-1));
```

![classic](https://github.com/david-c14/media/blob/master/f_approx_classic.png)

![](https://github.com/david-c14/media/blob/master/f_approx_classic_partial.png)

![](https://github.com/david-c14/media/blob/master/f_approx_complete.png)

![](https://github.com/david-c14/media/blob/master/f_approx_scaled.png)

![](https://github.com/david-c14/media/blob/master/sin_approx_scaled.png)

![](https://github.com/david-c14/media/blob/master/sin_rad_to_sin_turn.png)
