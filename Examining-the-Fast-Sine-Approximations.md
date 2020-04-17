# Examining Fast Sine Approximations

*This is a work in progress.*

## Abstract

Calculating trigonometric functions can be time-consuming, and where extreme accuracy is not necessary, approximate methods can give satisfactory results in a fraction of the time. This paper examines one example, that of a commonly used approximation to the sine function.

The paper looks at this in three parts:

1. [An overview of the mathematical approach used in the approximation](#1-overview-of-the-pure-mathematical-approach)
2. [An explanation of a non-parallel single precision floating point implementation](#2-single-precision-floating-point-implementation)
3. An explanation of the parallelised single precision SSE2 implementation

## 1. Overview of the pure mathematical approach

The approach to approximation used in the example implementations is based on a Taylor polynomial. If you are not familiar with Taylor series and Taylor polynomials, there is good article on [Wikipedia](https://en.wikipedia.org/wiki/Taylor_series). Usefully, this article covers the sine function approximation that we will be considering;
[Here](https://en.wikipedia.org/wiki/Taylor_series#Approximation_error_and_convergence) and [Here](https://en.wikipedia.org/wiki/Taylor_series#Trigonometric_functions).

Taylor series are not necessarily useful for every function, but they can be very effective for some functions, and they work well for the sine function. The Taylor series perfectly describes a sine wave as a polynomial with an infinite number of terms.

However an infinite polynomial would take an infinite amount of computing power to evaluate.

Let's take a look at that polynomial:

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math={\Large \mathrm{sin} x \: = \: \sum_{n=0}^{\infty}\frac{(-1)^n}{(2n %2B 1)!}x^{2n %2B 1} \: = \: x - \frac{x^3}{3!} %2B \frac{x^5}{5!} } \: \cdots \: \mathrm{for} \, \mathrm{all} x">
<br /><br />
</div>

What if we just work it out to the 7th order term:

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math=\Large x - \frac{x^3}{3!} %2B \frac{x^5}{5!} - \frac{x^7}{7!}">
<br /><br />
</div>

Figure 1 shows what that looks like.

![7th Order Sine approximation](https://github.com/david-c14/media/blob/master/500px-Taylorsine.png "Image copyright Riojajar\~commonswiki released into the public domain")
*figure 1*

The pink line shows the graph of the polynomial truncated to the *x*<sup>7</sup> term. The blue line of course shows the sine curve that we want to approximate. We can see from this curve that even this short polynomial tracks the desired curve pretty well and only starts to diverge noticeably just before we reach &pi;

If we were satisfied with a **very** rough approximation, this might do us. Because the sine curve is cyclical, we can use this approximation for any value of *x* between -&pi; and +&pi;. By adding or subtracting multiples of 2&pi; we could get *x* into this range and have a rough function for any value of *x*. But it would be very rough, and we would have to add many more terms to the polynomial to smooth out the problems at the extremes of the functions range.

Instead, let's take a closer look at the sine curve itself.

![Sections of a Sine Wave](https://github.com/david-c14/media/blob/master/Sine_cosine_plot.svg)
*figure 2*

Figure 2 shows a sine curve, and I have highlighted some sections in different colors. As I pointed out earlier, the sine curve is cyclical, so we can use just the part of the curve between 0 and 2&pi; to represent the entirety of the curve. If we take our input value of *x* and reduce it modulo (2&pi;) we can try to calculate sin *x* within that range, and it will suffice. 

Now let's consider the pink section of the curve. It has exactly the same shape below the line, as the first part of the curve has above the line. So if we can calculate sin *x* just as far as &pi;, then we can produce values between &pi; and 2&pi; just by reflecting the first part of the curve in the x-axis (by multiplying the value by -1).

Now for the dark blue section of the curve, between &half;&pi; and &pi;. It is actually a mirror image of the first part of the curve between 0 and &half;&pi;. So again we could calculate this dark blue section of the curve by calculating the first part and reflecting in the y axis (subtract *x* from &pi;).

Finally if we consider the pale blue section of the curve, and also the green curve. The green curve is part of a cosine curve. You can see that the pale blue section of the curve is a mirror-image of the first part of the green curve. So if we could calculate the first part of the cosine curve, we could reflect that to get the pale blue section.  As it happens, there is an equally good Taylor series for the cosine curve.

<div align="center">
<img src="https://render.githubusercontent.com/render/math?math={\Large \mathrm{cos} x \: = \: \sum_{n=0}^{\infty}\frac{(-1)^n}{(2n)!}x^{2n} \: = \: 1 - \frac{x^2}{2!} %2B \frac{x^4}{4!} } \: \cdots">
<br /><br />
</div>

So actually the only part of the curve we need is in that red region, between 0 and &frac14;&pi;

Now we have the essence of the algorithm. For any given value of *x* we can reduce it down to fit within a single cycle between 0 and 2&pi;. Then if we determine which octant *x* lies within, we can calculate a value for it from either the sine approximation, or the cosine approximation between 0 and &frac14;&pi; and they possibly reflecting it.

So while our 7th order polynomial is pretty good for most of the curve between 0 and &pi;. It turns out to be remarkably accurate between 0 and &frac14;&pi;. And this can give us a very fast approximation, accurate to around 1 part in 1 billion.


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
- `z` is set to the square of x. Because the polynomials have all even ordered terms (*x*<sup>2</sup>, *x*<sup>4</sup>, *x*<sup>6</sup>, *x*<sup>8</sup>) or all odd ordered terms (*x*, *x*<sup>3</sup>, *x*<sup>5</sup>, *x*<sup>7</sup>). It will save time to use `z` in the calculations rather than multiplying by `x` twice.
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





