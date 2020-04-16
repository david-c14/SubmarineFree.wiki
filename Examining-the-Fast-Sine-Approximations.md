# Examining Fast Sine Approximations

*This is a work in progress.*

## Abstract

Calculating trigonometric functions can be time-consuming, and where extreme accuracy is not necessary, approximate methods can give satisfactory results in a fraction of the time. This paper examines one example, that of a commonly used approximation to the sine function.

The paper looks at this in three parts:

1. An overview of the mathematical approach used in the approximation
2. An explanation of a non-parallel single precision floating point implementation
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




---

### Everything down here is work in progress








cephes library.
Methods and Programs for Mathematical Functions   section 4.4

```C
/*							sinf.c
 *
 *	Circular sine
 *
 * Copyright    Stephen L. Moshier
 *   moshier@na-net.ornl.gov
 *
 * Abridged by David O'Rourke for the purposes of this paper.
 *
 * SYNOPSIS:
 *
 * float x, y, sinf();
 *
 * y = sinf( x );
 *
 *
 *
 * DESCRIPTION:
 *
 * Range reduction is into intervals of pi/4.  The reduction
 * error is nearly eliminated by contriving an extended precision
 * modular arithmetic.
 *
 * Two polynomial approximating functions are employed.
 * Between 0 and pi/4 the sine is approximated by
 *      x  +  x**3 P(x**2).
 * Between pi/4 and pi/2 the cosine is represented as
 *      1  -  x**2 Q(x**2).
 *
 *
 * ACCURACY:
 *
 *                      Relative error:
 * arithmetic   domain      # trials      peak       rms
 *    IEEE    -4096,+4096   100,000      1.2e-7     3.0e-8
 *    IEEE    -8192,+8192   100,000      3.0e-7     3.0e-8
 * 
 * ERROR MESSAGES:
 *
 *   message           condition        value returned
 * sin total loss      x > 2^24              0.0
 *
 * Partial loss of accuracy begins to occur at x = 2^13
 * = 8192. Results may be meaningless for x >= 2^24
 * The routine as implemented flags a TLOSS error
 * for x >= 2^24 and returns 0.0.
 */

/*							cosf.c
 *
 *	Circular cosine
 *
 *
 *
 * SYNOPSIS:
 *
 * float x, y, cosf();
 *
 * y = cosf( x );
 *
 *
 *
 * DESCRIPTION:
 *
 * Range reduction is into intervals of pi/4.  The reduction
 * error is nearly eliminated by contriving an extended precision
 * modular arithmetic.
 *
 * Two polynomial approximating functions are employed.
 * Between 0 and pi/4 the cosine is approximated by
 *      1  -  x**2 Q(x**2).
 * Between pi/4 and pi/2 the sine is represented as
 *      x  +  x**3 P(x**2).
 *
 *
 * ACCURACY:
 *
 *                      Relative error:
 * arithmetic   domain      # trials      peak         rms
 *    IEEE    -8192,+8192   100,000      3.0e-7     3.0e-8
 */

/*
Cephes Math Library Release 2.2:  June, 1992
Copyright 1985, 1987, 1988, 1992 by Stephen L. Moshier
Direct inquiries to 30 Frost Street, Cambridge, MA 02140
*/


/* Single precision circular sine
 * test interval: [-pi/4, +pi/4]
 * trials: 10000
 * peak relative error: 6.8e-8
 * rms relative error: 2.6e-8
 */
#include "mconf.h"


static float FOPI = 1.27323954473516;

extern float PIO4F;
/* Note, these constants are for a 32-bit significand: */
/*
static float DP1 =  0.7853851318359375;
static float DP2 =  1.30315311253070831298828125e-5;
static float DP3 =  3.03855025325309630e-11;
static float lossth = 65536.;
*/

/* These are for a 24-bit significand: */
static float DP1 = 0.78515625;
static float DP2 = 2.4187564849853515625e-4;
static float DP3 = 3.77489497744594108e-8;
static float lossth = 8192.;
static float T24M1 = 16777215.;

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

#ifdef ANSIC
float sinf( float xx )
#else
float sinf(xx)
double xx;
#endif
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
if( x > T24M1 )
	{
	mtherr( "sinf", TLOSS );
	return(0.0);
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

if( x > lossth )
	{
	mtherr( "sinf", PLOSS );
	x = x - y * PIO4F;
	}
else
	{
/* Extended precision modular arithmetic */
	x = ((x - y * DP1) - y * DP2) - y * DP3;
	}
/*einits();*/
z = x * x;
if( (j==1) || (j==2) )
	{
/* measured relative error in +/- pi/4 is 7.8e-8 */
/*
	y = ((  2.443315711809948E-005 * z
	  - 1.388731625493765E-003) * z
	  + 4.166664568298827E-002) * z * z;
*/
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
/* Theoretical relative error = 3.8e-9 in [-pi/4, +pi/4] */
/*
	y = ((-1.9515295891E-4 * z
	     + 8.3321608736E-3) * z
	     - 1.6666654611E-1) * z * x;
	y += x;
*/
	p = sincof;
	y = *p++;
	y = y * z + *p++;
	y = y * z + *p++;
	y *= z * x;
	y += x;
	}
/*einitd();*/
if(sign < 0)
	y = -y;
return( y);
}

```
