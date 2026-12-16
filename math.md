#### $\boxed \wp$
---
~ row-echelon form rank equals the number of non-zero rows
~ a sequence or series *converges* when it settles toward a single, finite number as you go further along, 
	  - and *diverges* when it fails to settle toward any finite number
	  - conv. $\sum \frac{1}{n} = 0$
	  - div. $(-1)^n \text{ = -1 or 1}$
	  - $p$-series test: $$\sum_{n=1}^{\infty} \frac{1}{n^p}$$ converges for $p > 1$, diverges for $p \le 1$
	  - telescoping series: $$\frac{1}{n(n+1)} = \frac{1}{n} - \frac{1}{n+1}$$
	  - ratio test / Exponential series: $$\sum_{n=0}^{\infty} \frac{1}{n!} = e$$
	    & if change the limit from 0 to 1, the o/p will be $\text{e - 1}$
<hr style="margin: 20px 0;">
~ global maximizer & minimizer, with the values
*steps;*
$f(x)$
$f'(x) = 0$ -- find roots
$f''(x)$ -- put the roots back 
$f''(x) < 0$ -- local maximum $\implies$ $f(x)$ -- put the value of $x$
$f''(x) < 0$ -- local mini $\implies$ $f(x)$ -- put the value of $x$

As $x \to +\infty$, $f(x) \to +\infty$ -- no global maximum 
as $x \to -\infty$, $f(x) \to -\infty$ -- no global minimum
<hr style="margin: 20px 0;">
~ discrete-time fourier transform #DTFT
- DTFT exists if and only if the Z-transform region of convergence (ROC) includes the unit circle $\vert{}z\vert{} = 1$ 
		- (provided $x[n]$ is absolutely summable for uniform convergence).
- For $x[n] = \alpha \delta[n]$: 
		- $X(z) = \alpha$, which has no poles or zeros in the finite $z$-plane, so its ROC is the entire $z$-plane.
<hr style="margin: 20px 0;">
[cauchy -- euler](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Euler_equation)
aka diff. equations
kinda goat

$t^2 y''(t) - 2t y'(t) + 2y(t) = 0$ 
$y'(0) = 1$
$y'(1) = -1$

take,
$y''(t) = m(m - 1)$
$y'(t) = m$
$y(t) = 1$

- $y(t) = t^m$
- $m(m-1) - 2m + 2 = 0 \implies m^2 - 3m + 2 = 0 \implies (m-1)(m-2) = 0$
- $\therefore m = 1, 2$
- general eq'n,$$y(t) = C_1 t + C_2 t^2$$ $$y'(t) = C_1 + 2C_2 t$$
- find $C_1$ &  $C_2$
- $y'(0) = 1$ $\implies \boxed{C_1 = 1}$
- $y'(1) = -1$: $1 + 2C_2 = -1 \implies \boxed{C_2 = -1}$
- $y(t) = t - t^2$ on $[0, 1]$
- maximum occurs at $$y'(t) = 1 - 2t = 0 \implies t = 0.5$$
- putting it back$$y(0.5) = 0.5 - 0.25 = \boxed{0.25}$$
---
