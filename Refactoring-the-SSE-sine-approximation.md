# Refactoring the SSE sine approximation for a specific use-case

In my code for the [PO-204 Phase Modulation Engine](https://github.com/david-c14/SubmarineFree/blob/45667a9ac9ec5a14d1256fb5db28bbc79ec20c62/src/PO2.cpp#L74) I have made use of a fast approximation of the sine function which takes an SSE2 register containing 4 floating point angles, and returns 4 floating point sine values. 

This is not my code, I copied it from the [VCVRack api](https://github.com/VCVRack/Rack/blob/476a49b33b0539b825f53a51bfa7758558433ecc/include/simd/sse_mathfun.h#L209) but that wasn't it's original source either.

The thing is, that I have altered what I copied, and the result is slightly less accurate than the original. Why did I do it?

First, it might help to make sure that you understand the principle of the fast approximation in the first place:

[Wikipedia](https://en.wikipedia.org/wiki/Taylor_series) has an excellent article on the idea of using a polynomial expression to approximate a function, within a limited range of values.

The original code uses this approach, it calculates a 7th order polynomial. This diagram shows that polynomial (in pink), and the sine wave which it approximates (in blue).

![7th Order Sine approximation](https://github.com/david-c14/media/blob/master/500px-Taylorsine.png "Image copyright Riojajar\~commonswiki released into the public domain")

Mathematically, this approximation is:

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math=\Large sin(x) \approx x - \frac{x^3}{3!} %2B \frac{x^5}{5!} - \frac{x^7}{7!}">
<br /><br />
</div>

if we expand it, it looks like this:

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math=\Large sin(x) \approx 1x - \frac{1}{6}x^3 %2B \frac{1}{120}x^5 - \frac{1}{5040}x^7">
<br /><br />
</div>

and we can see that the coefficients of this expansion, match (approximately*) the coefficients of the original code that I copied:

```c++
	__m128 y2 = _mm_set_ps1(-1.9515295891E-4);
	y2 = _mm_mul_ps(y2, z);
	y2 = _mm_add_ps(y2, _mm_set_ps1(8.3321608736E-3));
	y2 = _mm_mul_ps(y2, z);
	y2 = _mm_add_ps(y2, _mm_set_ps1(-1.6666654611E-1));
```

The problem with the existing algorithm however, is that it is a general purpose sine calculation. Although it is not explicitly documented, it takes it's input in radians, and of course it returns a value in the range ±1.

But when writing oscillators for VCVrack, most often we are not thinking it terms of radians. We will be doing our calculations in cycles, especially if that same oscillator code is going to also generate square or triangular waves. And in the case of the PO-204, I need an output in the range ±5V.

So to use this general purpose function in my oscillator, I have to multiply my cycle phase by 2π, and then I have to multiply the output of the function by 5.

What if we re-wrote the function to work directly in cycles. Let's write a new function in *y* such that:

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math=\Large y = 2\pi{x}">
<br /><br />
<img src="https://render.githubusercontent.com/render/math?math=\Large f(y) \approx y - \frac{y^3}{3!} %2B \frac{y^5}{5!} - \frac{y^7}{7!}">
<br /><br />
</div>

Combining these two, we get the following:

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math=\Large f(y) = f(2\pi{x}) \approx 2\pi{x} - \frac{(2\pi{x})^3}{3!} %2B \frac{(2\pi{x})^5}{5!} - \frac{(2\pi{x})^7}{7!}">
<br /><br />
</div>

Which expands to:

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math=\Large f(y) = f(2\pi{x}) \approx 2\pi{x} - \frac{8\pi^3}{6}x^3 %2B \frac{32\pi^5}{120}x^5 - \frac{128\pi^7}{5040}x^7">
<br /><br />
</div>

Now if we want to multiply the result by 5, we could incorporate that into the function also.

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math=\Large 5sin(y) = 5sin(2\pi{x}) \approx 10\pi{x} - \frac{40\pi^3}{6}x^3 %2B \frac{160\pi^5}{120}x^5 - \frac{640\pi^7}{5040}x^7">
<br /><br />
</div>

These approximations yield new coefficients. Since we need to apply the coefficients as we calculate the polynomial value, irrespective of the value of those coefficients; incorporating the external values of 2π and 5 into the coefficients has saved us 2 multiplication operations.

The coefficients from the last equation above, are what now appear in my modified code:

```c++
	__m128 y2 = _mm_set_ps1(-3.83529298765307E2);
	y2 = _mm_mul_ps(y2, z);
	y2 = _mm_add_ps(y2, _mm_set_ps1(4.08026246380375E2));
	y2 = _mm_mul_ps(y2, z);
	y2 = _mm_add_ps(y2, _mm_set_ps1(-2.06708511201999E2));
	y2 = _mm_mul_ps(y2, z);
	y2 = _mm_add_ps(y2, _mm_set_ps1(3.14159265358979E1));
	y2 = _mm_mul_ps(y2, x);
```

and I no longer need to premultiply my inputs, or to post-multiply the outputs.

\* The original algorithm has coefficients which do not exactly match those of the first 4 terms of the Taylor series, because they have been tweaked to compensate for the truncation of the Taylor series at the 4th term. The modified values minimise the error across the range in which the function will operate.  I have not made any attempt to optimise my coefficients in the same way, largely because I lack the know-how. But my function is more than accurate enough for my needs.