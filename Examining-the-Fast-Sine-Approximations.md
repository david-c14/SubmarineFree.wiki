# Examining Fast Sine Approximations

## Abstract

Calculating trigonometric functions can be time-consuming, and where extreme accuracy is not necessary, approximate methods can give satisfactory results in a fraction of the time. This paper examines one example, that of a commonly used approximation to the sine function.

The paper looks at this in three parts:

1. [An overview of the mathematical approach used in the approximation](#1-overview-of-the-pure-mathematical-approach)
2. [An explanation of a non-parallel single precision floating point implementation](#2-single-precision-floating-point-implementation)
3. [An explanation of the parallelised single precision SSE2 implementation](#3-single-precision-sse-implementation)

## 1. Overview of the pure mathematical approach

The approach to approximation used in the example implementations is based on a Taylor polynomial. If you are not familiar with Taylor series and Taylor polynomials, there is good article on [Wikipedia](https://en.wikipedia.org/wiki/Taylor_series). Usefully, this article covers the sine function approximation that we will be considering;
[Here](https://en.wikipedia.org/wiki/Taylor_series#Approximation_error_and_convergence) and [Here](https://en.wikipedia.org/wiki/Taylor_series#Trigonometric_functions).

Taylor series are not necessarily useful for every function, but they can be very effective for some functions, and they work well for the sine function. The Taylor series perfectly describes a sine wave as a polynomial with an infinite number of terms.

However an infinite polynomial would take an infinite amount of computing power to evaluate.

Let's take a look at that polynomial:

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math={\displaystyle \mathrm{sin} x \: = \: \sum_{n=0}^{\infty}\frac{(-1)^n}{(2n %2B 1)!}x^{2n %2B 1} \: = \: x - \frac{x^3}{3!} %2B \frac{x^5}{5!} } \: \cdots \: \mathrm{for} \, \mathrm{all} x">
<br /><br />
</div>

What if we just work it out to the 7th order term:

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math=\displaystyle x - \frac{x^3}{3!} %2B \frac{x^5}{5!} - \frac{x^7}{7!}">
<br /><br />
</div>

Figure 1 shows what that looks like.

![7th Order Sine approximation](https://github.com/david-c14/media/blob/main/500px-Taylorsine.png "Image copyright Riojajar\~commonswiki released into the public domain")
*figure 1*

The pink line shows the graph of the polynomial truncated to the *x*<sup>7</sup> term. The blue line of course shows the sine curve that we want to approximate. We can see from this curve that even this short polynomial tracks the desired curve pretty well and only starts to diverge noticeably just before we reach &pi;

If we were satisfied with a **very** rough approximation, this might do us. Because the sine curve is cyclical, we can use this approximation for any value of *x* between -&pi; and +&pi;. By adding or subtracting multiples of 2&pi; we could get *x* into this range and have a rough function for any value of *x*. But it would be very rough, and we would have to add many more terms to the polynomial to smooth out the problems at the extremes of the functions range.

Instead, let's take a closer look at the sine curve itself.

![Sections of a Sine Wave](https://github.com/david-c14/media/blob/main/Sine_cosine_plot.svg?v3)
*figure 2*

Figure 2 shows a sine curve, and I have highlighted some sections in different colors. 

Can we restrict our calculations to just that part of the curve between -&pi;/4 and &pi;/4; the red part of the curve? If we stick this close to the origin, the accuracy of our truncated polynomial in remarkable. Let's try to do that.

Notice that the entirety of the curve to the right of the origin, is equivalent to the curve to the left of the origin, but upside down. This is perhaps easier to see if you start with the red section of the curve, and then work outwards. In fact this equality holds true:

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math={\displaystyle \mathrm{sin} x = - \mathrm{sin} (-x)}">
<br /><br />
</div>

So anything to the left of the origin can be handled as though it were to the right. If *x* is negative, then we can flip the sign of *x* to positive, and then flip the sign of the final result to compensate.

And because the sine curve is cyclical, anything to the right of 2&pi; can be handled if we reduce x by modulo 2&pi;

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math={\displaystyle \mathrm{sin} x = \mathrm{sin} (x - 2n\pi)}">
<br /><br />
</div>

So we need to be able to calculate all parts of the curve between 0 and 2&pi;, ideally just using the polynomial between -&pi;/4 and &pi;/4.

If we divide the curve into octants of &pi;/4 length and number them from 0 - 7 we can see how this breaks down step by step.

The red curve, which is the sine approximation between -&pi;/4 and &pi;/4 is octant 0 (between 0 and &pi;/4) and also octant 7 (between -&pi;/4 and 0) shifted to the left by 2&pi;.

The blue curve is octants 1 and 2. Notice that it has the same shape as the green curve. This green curve is the cosine of *x* because of course the cosine of *x* is just the sine of *x* phase shifted by &pi;/2. And it just so happens that there is an equally good Taylor series for cosine curves.

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math={\displaystyle \mathrm{cos} x \: = \: \sum_{n=0}^{\infty}\frac{(-1)^n}{(2n)!}x^{2n} \: = \: 1 - \frac{x^2}{2!} %2B \frac{x^4}{4!} } \: \cdots">
<br /><br />
</div>

Now let's consider the pink section of the curve. It has exactly the same shape below the line, as the first part of the curve has above the line. So if we take octants 3 to 6 to be equivalent to the red and blue octants that we have already derived, but reflected in the *x*-axis; then we can calculate these by multiplying the result by -1.

Now we have the essence of the algorithm. For any given value of *x* we can deal with negative values of *x* by flipping the sign before and after the calculation, reduce it down to fit within a single cycle between 0 and 2&pi;. Then if we determine which octant *x* lies within, we can calculate a value for it from either the sine approximation, or the cosine approximation between -&frac14;&pi; and &frac14;&pi; and then possibly reflecting it.

## 2. Single Precision Floating Point Implementation

Now let's look at an implementation of this algorithm in C. This implementation is by Stephen L. Moshier and under copyright. It is part of the cephes library which is a commercial library of mathematical functions. It is also described in section 4.4 of Stephen's book 'Methods and Programs for Mathematical Functions' (ISBN: 978-0135789988)

I have abridged the source code for the purposes of this paper. In particular I have taken out the code which checks for inputs which are too large. Large input values (outside of the range -8192 to +8192) will result in a loss of precision, so the library code issues warnings if that occurs. 

```C
/*
Cephes Math Library Release 2.2:  June, 1992
Copyright 1985, 1987, 1988, 1992 by Stephen L. Moshier
Direct inquiries to 30 Frost Street, Cambridge, MA 02140
*/

static float FOPI = 1.27323954473516;

static float DP1 = 0.78515625;
static float DP2 = 2.4187564849853515625e-4;
static float DP3 = 3.77489497744594108e-8;

static float sincof[] = {
	-1.9515295891E-4,
	 8.3321608736E-3,
	-1.6666654611E-1
};
static float coscof[] = {
	 2.443315711809948E-005,
	-1.388731625493765E-003,
	 4.166664568298827E-002
};

float sinf( float xx )
{
	float *p;
	float x, y, z;
	register unsigned long j;
	register int sign;

	sign = 1;
	x = xx;
	if( xx < 0 )
	{
		sign = -1;
		x = -xx;
	}
	j = FOPI * x; /* integer part of x/(PI/4) */
	y = j;
	/* map zeros to origin */
	if( j & 1 )
	{
		j += 1;
		y += 1.0;
	}
	j &= 7; /* octant modulo 360 degrees */
	/* reflect in x axis */
	if( j > 3)
	{
		sign = -sign;
		j -= 4;
	}

	/* Extended precision modular arithmetic */
	x = ((x - y * DP1) - y * DP2) - y * DP3;
	z = x * x;
	if( (j==1) || (j==2) )
	{
		p = coscof;
		y = *p++;
		y = y * z + *p++;
		y = y * z + *p++;
		y *= z * z;
		y -= 0.5 * z;
		y += 1.0;
	}
	else
	{
		p = sincof;
		y = *p++;
		y = y * z + *p++;
		y = y * z + *p++;
		y *= z * x;
		y += x;
	}
	if(sign < 0)
		y = -y;
	return( y);
}
```

let's start with the constants:

- `FOPI` is 4/&pi; which will be used to multiply the input value later
- `DP1`, `DP2`, `DP3` Add up to &pi;/4 and will be used in the modulo reduction
- `sincof[]` and `coscof[]` are the coefficients to the polynomials. For the sine approximation, these values are approximately -1/6, +1/120 and -1/5040  or -1/3!, +1/5! and -1/7! discussed in [part 1](#1-overview-of-the-pure-mathematical-approach). Because the Taylor series has been truncated, these coefficients have been tweaked to find a best fit which minimizes errors across the desired range of the function.

The function itself:

- `sign` will hold the sign of the input value.
- `x` is set to the absolute (positive) value of the input.
- `j` and `y` are set to `x` divided by &pi;/4 (by multiplying by 4/&pi;). Since `j` is an integer, this will be the number of *octants* in the input value. E.g. if our input value is 3&pi;, which is one-and-a-half cycles, `j` will be 12;
- `/* map zeros to origin */` If `j` is odd, round it and `y` up to the next even number.
- `j &= 7; /* octant modulo 360 degrees */` Reduce `j` to the range 0-7 giving us the octant that we are in. (note that `j` is even at this point because of the 'zero mapping' earlier).
- `/* reflect in x axis */` If `j` is in octant 4 or 6 then we move it to octant 0 or 2, and we flip the `sign`. This means that for the second half of the curve, we will calculate it as the first half, but when we reapply the `sign` later, the result will be upside down.
- `/* Extended precision modular arithmetic */` This reduces our positive input value by `y` which is the whole number of octants. The complicated used of `DP1`, `DP2` and `DP3` ensures that there are minimal losses of floating point precision even up to input values in the thousands. First a large proportion of the necessary value is removed from `x`, without risking the fine detail being lost in precision. Then a proportion of the necessary remaining value is removed; and finally the last detailed part is removed. Note that because `y` was adjusted earlier for the odd octants, the final value of `x` in this calculation might be negative. It will fall in the range -&pi;/4 to +&pi;/4.
- `z` is set to the square of `x`. Because the polynomials have all even ordered terms (*x*<sup>2</sup>, *x*<sup>4</sup>, *x*<sup>6</sup>, *x*<sup>8</sup>) or all odd ordered terms (*x*, *x*<sup>3</sup>, *x*<sup>5</sup>, *x*<sup>7</sup>). It will save time to use `z` in the calculations rather than multiplying by `x` twice.
- If `j` is in octant 1 or 2 (I don't believe it can be in octant 1 at this point), we will do a cosine calculation, otherwise we will do a sine calculation. These calculations iterate through the array of coefficients.
- The cosine calculation is 

| step | result |
|---|---|
| 1/8! | <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{8!}"> |
| multiply by *z* (which is *x*<sup>2</sup>) and add -1/6! | <img src="https://render.githubusercontent.com/render/math?math=-\frac{1}{6!} %2B \frac{x^2}{8!}"> |
| multiply by *z* and add 1/4! | <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{4!} - \frac{x^2}{6!} %2B \frac{x^4}{8!}"> |
| multiply by ***z***<sup>2<sup> | <img src="https://render.githubusercontent.com/render/math?math=\frac{x^4}{4!} - \frac{x^6}{6!} %2B \frac{x^8}{8!}"> |
| subtract *z*/2 | <img src="https://render.githubusercontent.com/render/math?math=- \frac{x^2}{2!} %2B \frac{x^4}{4!} - \frac{x^6}{6!} %2B \frac{x^8}{8!}"> |
| add 1 | <img src="https://render.githubusercontent.com/render/math?math=1 - \frac{x^2}{2!} %2B \frac{x^4}{4!} - \frac{x^6}{6!} %2B \frac{x^8}{8!}"> |

- The sine calculation is

|step|result|
|---|---|
| -1/7! | <img src="https://render.githubusercontent.com/render/math?math=- \frac{1}{7!}"> |
| multiply by *z* and add 1/5! | <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{5!} - \frac{x^2}{7!}"> |
| multiply by *z* and add -1/3! | <img src="https://render.githubusercontent.com/render/math?math=- \frac{1}{3!} %2B \frac{x^2}{5!} - \frac{x^4}{7!}"> |
| multiply by *z* and by *x* | <img src="https://render.githubusercontent.com/render/math?math=- \frac{x^3}{3!} %2B \frac{x^5}{5!} - \frac{x^7}{7!}"> |
| add *x* | <img src="https://render.githubusercontent.com/render/math?math=x - \frac{x^3}{3!} %2B \frac{x^5}{5!} - \frac{x^7}{7!}"> |

- Finally if `sign` is negative, flip the sign of the result.

## 3. Single precision SSE implementation

Finally we can look at an SSE implentation by Julien Pommier. This is based directly on the cephes library code above. The code sample below comes from VCVRack and contains some minor edits by Andrew Belt to remove the optional SSE1 (non-SSE2) sections and to remove the typedefs in the original.

This code is written using the [Intel Intrinsics library](https://software.intel.com/sites/landingpage/IntrinsicsGuide/). A library of functions and macros which closely mirror the actual functionality provided by the SSE instruction sets, and which the compiler will generally use as a 'basis' for generating the SSE instructions.

```C++
/* Copyright (C) 2007  Julien Pommier
  This software is provided 'as-is', without any express or implied
  warranty.  In no event will the authors be held liable for any damages
  arising from the use of this software.
  Permission is granted to anyone to use this software for any purpose,
  including commercial applications, and to alter it and redistribute it
  freely, subject to the following restrictions:
  1. The origin of this software must not be misrepresented; you must not
     claim that you wrote the original software. If you use this software
     in a product, an acknowledgment in the product documentation would be
     appreciated but is not required.
  2. Altered source versions must be plainly marked as such, and must not be
     misrepresented as being the original software.
  3. This notice may not be removed or altered from any source distribution.
  (this is the zlib license)
*/

#pragma once
#include <pmmintrin.h>

inline __m128 sse_mathfun_sin_ps(__m128 x) { // any x
	__m128 xmm1, xmm2 = _mm_setzero_ps(), xmm3, sign_bit, y;

	__m128i emm0, emm2;
	sign_bit = x;
	/* take the absolute value */
	const __m128 inv_sign_mask = _mm_castsi128_ps(_mm_set1_epi32(~0x80000000));
	x = _mm_and_ps(x, inv_sign_mask);
	/* extract the sign bit (upper one) */
	const __m128 sign_mask = _mm_castsi128_ps(_mm_set1_epi32(0x80000000));
	sign_bit = _mm_and_ps(sign_bit, sign_mask);

	/* scale by 4/Pi */
	const __m128 cephes_FOPI = _mm_set_ps1(1.27323954473516); // 4 / M_PI
	y = _mm_mul_ps(x, cephes_FOPI);

	/* store the integer part of y */
	emm2 = _mm_cvttps_epi32(y);
	/* j=(j+1) & (~1) (see the cephes sources) */
	emm2 = _mm_add_epi32(emm2, _mm_set1_epi32(1));
	emm2 = _mm_and_si128(emm2, _mm_set1_epi32(~1));
	y = _mm_cvtepi32_ps(emm2);

	/* get the swap sign flag */
	emm0 = _mm_and_si128(emm2, _mm_set1_epi32(4));
	emm0 = _mm_slli_epi32(emm0, 29);
	/* get the polynom selection mask
	   there is one polynom for 0 <= x <= Pi/4
	   and another one for Pi/4<x<=Pi/2
	   Both branches will be computed.
	*/
	emm2 = _mm_and_si128(emm2, _mm_set1_epi32(2));
	emm2 = _mm_cmpeq_epi32(emm2, _mm_setzero_si128());

	__m128 swap_sign_bit = _mm_castsi128_ps(emm0);
	__m128 poly_mask = _mm_castsi128_ps(emm2);
	sign_bit = _mm_xor_ps(sign_bit, swap_sign_bit);

	/* The magic pass: "Extended precision modular arithmetic"
	   x = ((x - y * DP1) - y * DP2) - y * DP3; */
	xmm1 = _mm_set_ps1(-0.78515625);
	xmm2 = _mm_set_ps1(-2.4187564849853515625e-4);
	xmm3 = _mm_set_ps1(-3.77489497744594108e-8);
	xmm1 = _mm_mul_ps(y, xmm1);
	xmm2 = _mm_mul_ps(y, xmm2);
	xmm3 = _mm_mul_ps(y, xmm3);
	x = _mm_add_ps(x, xmm1);
	x = _mm_add_ps(x, xmm2);
	x = _mm_add_ps(x, xmm3);

	/* Evaluate the first polynom  (0 <= x <= Pi/4) */
	y = _mm_set_ps1(2.443315711809948E-005);
	__m128 z = _mm_mul_ps(x, x);

	y = _mm_mul_ps(y, z);
	y = _mm_add_ps(y, _mm_set_ps1(-1.388731625493765E-003));
	y = _mm_mul_ps(y, z);
	y = _mm_add_ps(y, _mm_set_ps1(4.166664568298827E-002));
	y = _mm_mul_ps(y, z);
	y = _mm_mul_ps(y, z);
	__m128 tmp = _mm_mul_ps(z, _mm_set_ps1(0.5));
	y = _mm_sub_ps(y, tmp);
	y = _mm_add_ps(y, _mm_set_ps1(1.0));

	/* Evaluate the second polynom  (Pi/4 <= x <= 0) */

	__m128 y2 = _mm_set_ps1(-1.9515295891E-4);
	y2 = _mm_mul_ps(y2, z);
	y2 = _mm_add_ps(y2, _mm_set_ps1(8.3321608736E-3));
	y2 = _mm_mul_ps(y2, z);
	y2 = _mm_add_ps(y2, _mm_set_ps1(-1.6666654611E-1));
	y2 = _mm_mul_ps(y2, z);
	y2 = _mm_mul_ps(y2, x);
	y2 = _mm_add_ps(y2, x);

	/* select the correct result from the two polynoms */
	xmm3 = poly_mask;
	y2 = _mm_and_ps(xmm3, y2); //, xmm3);
	y = _mm_andnot_ps(xmm3, y);
	y = _mm_add_ps(y, y2);
	/* update the sign */
	y = _mm_xor_ps(y, sign_bit);
	return y;
}
```

Let's break it down in the same steps as the non-parallel implementation in [part 2](#2-single-precision-floating-point-implementation).

In this code `__m128` and `__m128i` are types representing 128-bit SSE registers and they are being used to hold 4 &times; 32-bit floating point numbers and 4 &times; 32-bit integers respectively.

- `sign_bit` is set to the input `x`. It will store the sign of the output.
- `x` is now made absolute by ANDing it with a bitmask that unsets the sign-bit of `x`.
- `sign_bit` which currently contains the original value of `x` is now ANDed with a bitmask to leave JUST the sign-bit.
- at this point we have separated the original input into its magnitude (now in `x`) and its sign (now in `sign_bit`).
- `y` is set to `x` divided by &pi;/4 (by multiplying by 4/&pi;). This is now the number of octants in `x`.
- `/* store the integer part of y` `emm2` stores the integer part of `y`; achieved by casting it to 32-bit integers.
- `/* j=(j+1) & (~1) */` Now emm2 is adjusted as in the 'map zeros to origin' code in part 2. In the part 2 code, this is done using a branch IF the least significant bit was set, we incremented j. Here in this SSE code we increment first and then unset the least significant bit. This has the effect that if the least significant bit was not set, the increment sets it (and makes no other changes) then the unsetting reverts it; otherwise the increment leaves the least significant bit unset, and subsequently unsetting it leaves the value incremented.
- `y` is now retrieved by casting the possibly incremented emm2 back to 32-bit floats.
- `/*  get the swap sign flag */` `emm0` is set to a bitmask (all 1s) if bit 2 of `emm2` is set. This is equivalent to the branch in the part 2 code `if( j > 3)`
- `/* get the polynom selection mask */` `emm2` is now set to a bitmask (all 1s) if bit1 is set. This is equivalent to the branch in the part 2 code `if( (j==1) || (j==2) )`, because as discussed above, j could not actually be 1 at that point. Because we are not branching, we can generate this selection mask here earlier than in the part 2 code, and then we will use it later.
- `swap_sign_bit` is stored by casting `emm0` to 32-bit floats.
- `poly_mask` is stored by casting `emm2` to 32-bit floats.
- `sign_bit` is combined with `swap_sign_bit` by XORing. `sign_bit` now contains a sign-bit only which is set if the input was positive, but in the second half of the cycle; or negative but in the first half of the cycle.
- `/* The magic pass: "Extended precision modular arithmetic" */` `x` our original input magnitude is now reduced by the number of octants stored in `y`. Because `y` might have been adjusted by the `j=(j+1) & (~1)` step earlier, `x` will now fall into the range -&pi;/4 to +&pi;/4;. The extended precision modular arithmetic works in the same way here as in the part 2 code, gradually reducing x in 3 steps.
- `/* Evaluate the first polynom */` This is the evaluation of the cosine curve approximation. It works in the same way as in part 2. `z` is set to `x`<sup>2</sup>. The result is stored in `y`.
- `/* Evaluate the second polynom */` This is the evaluation of the sine curve approximation. The result is stored in `y2`.
- `/* select the correct result from the to polynoms */` Because we can't branch in SSE code, both the sine and the cosine polynomials are calculated for each of the 4 values of `x` in the SSE registers. At this point the `poly_mask` calculated earlier is ANDed with `y2`; and its inverse is ANDed with `y`. When `y` and `y2` and added together, the result in `y` is either the sine polynomial or the cosine polynomial for each of the 4 floats, according to the `poly_mask`.
- `/* update the sign */` Finally the `sign_bit` is XORed with the output to correctly adjust it.

It's interesting to note that because SSE forces us to forego the branching and calculate both the sine and cosine values, a function which can output BOTH sine and cosine for 4 floating point values simultaneously has very little extra cost.

## Conclusion

We have looked at how the symmetries inherent in a sine curve, and its phase relation to the cosine curve allow us to calculate an entire curve from just a quarter of the whole curve cycle. A 7th order Taylor polynomial approximation of a sine curve based at the origin, and a similar 8th order approximation of a cosine curve, are thus sufficient to provide an approximation of entire sine function which retains excellent accuracy with input magnitudes even in the thousands.