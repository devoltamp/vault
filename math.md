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
>random processes / stationarity

$$f(t) = \sum_{n=1}^{N} a_n \, p(t - nT)$$
where,
$$p(t) = \begin{cases} 1, & 0 \le t \le 0.5T \\ 0, & \text{otherwise} \end{cases}$$
$p(t - nT) \to$ it's the same thing, just shifted $\to$ $[nT,\, (n + 0.5)T]$
$$\boxed{E[a_n] = 0}$$
$$\qquad \operatorname{Var}(a_n) = E[a_n^2] - (E[a_n])^2 = 1 \implies \boxed{E[a_n^2] = 1}$$
$\to 1$
$$E[f(t)] = E\!\left[\sum_{n=1}^{N} a_n p(t - nT)\right]$$
$$ = \sum_{n=1}^{N} E[a_n]\, p(t - nT) $$
$$\text{but, }E[a_n] = 0$$
$$= \sum_{n=1}^{N} 0 \cdot p(t - nT) = 0$$
that's why the first sentence is $\boxed{true}$

$\to 2$
wide - sense stationary (WSS)
$$R_f(t, t+\tau) = E\big[f(t)\, f(t+\tau)\big]$$
it's already given in the que.
$$= E\!\left[\sum_{n=1}^{N}\sum_{m=1}^{N} a_n a_m \, p(t - nT)\, p(t + \tau - mT)\right]$$
$\text{n \& m}$ are diff. $\to E$ given inside 
$$\sum_{n=1}^{N}\sum_{m=1}^{N} E[a_n a_m]\, p(t - nT)\, p(t + \tau - mT)$$

Now use the properties of $a_n$:
- If $n \neq m$ (pairwise independence): $E[a_n a_m] = E[a_n]E[a_m] = 0 \cdot 0 = 0$.
- If $n = m$: $E[a_n^2] = \operatorname{Var}(a_n) + (E[a_n])^2 = 1 + 0 = 1$.

that's why the second sentence is $\boxed{false}$
<hr style="margin: 20px 0;">
>intrinsic resistivity

concentration -- $n_i = 2.5 \times 10^{16}\text{ m}^{-3}$
mobilities of $e^-$ & $holes$
$\mu_n = 0.15\text{ m}^2/\text{V}\cdot\text{s}$
$\mu_p = 0.05\text{ m}^2/\text{V}\cdot\text{s}$
$e = 1.6 \times 10^{-19}\text{ C}$

$$\boxed{\sigma_i = e n_i (\mu_n + \mu_p)}$$
$$ = (1.6 \times 10^{-19})(2.5 \times 10^{16})(0.15 + 0.05) = 4 \times 10^{-3} \times 0.20 = 0.8 \times 10^{-3}\text{ S/m}$$
$$\rho_i = \frac{1}{\sigma_i} = \frac{1}{0.8 \times 10^{-3}\,\Omega\cdot\text{m}} = 1250\,\Omega\cdot\text{m} = \boxed{1.25\text{ k}\Omega\cdot\text{m}}$$
note; unit matters the most -- even with the wrong one, the answer would be wrong
<hr style="margin: 20px 0;">
>einstein relation

mobility $\mu_n = 0.38\text{ m}^2/\text{V}\cdot\text{s} \to$ $T = 300\text{ K}$
boltzmann's constant $k_B = 1.38 \times 10^{-23}\text{ J/K}$
$e = 1.6 \times 10^{-19}\text{ C}$
electron diffusivity -- $D_n = \ ?$

the relation
$$V_T = \frac{k_B T}{e} = \frac{1.38 \times 10^{-23} \times 300}{1.6 \times 10^{-19}} \approx 0.025875\text{ V}$$
$$D_n = \mu_n V_T = 0.38 \times 0.025875 \approx 0.00983\text{ m}^2/\text{s} = 98.3\text{ cm}^2/\text{s} \quad $$
$$9.83\text{ cm}^2/\text{s}; \text{ in } \text{cm}^2/\text{s} \text{ rounded to nearest integer: } \boxed{98}$$
<hr style="margin: 20px 0;">
>definite integral bounds

$f(x) \to$ not $-ve$ & continuous
bounded $[2, 8]$
minimum $m$ and maximum $M$

Interval length is $\Delta x = 8 - 2 = 6$
$$6m \le \int_{2}^{8} f(x)\,dx \le 6M$$
since $m \ge 0$ and $M \ge m \ge 0$
Lower bound $\beta \le 6m$ is guaranteed for $\boxed{\beta = 5m}$ (since $5m \le 6m$)
Upper bound $\alpha \ge 6M$ is guaranteed for $\boxed{\alpha = 7M}$ (since $7M \ge 6M$)
<hr style="margin: 20px 0;">
>cauchy's theorem

counter-clockwise contour integral on unit circle $C$
$|z| = 1$

If $g(z)$ is analytic inside & on, then
$$\boxed{\oint_C g(z)\,dz = 0}$$
additional
$e^z$ and $\cos z$ are entire functions are analytic everywhere
$$\oint_C e^z\,dz = 0$$
$$\oint_C \cos z\,dz = 0$$
$z^n$ -- $n$ even integer, positive or negative $\to$ analytic & residue...
$$\oint_C z^n\,dz = 0$$
$\sec z = \frac{1}{\cos z}$ has poles at $z = \pm \frac{\pi}{2} \approx \pm 1.57$, which lie outside $|z| = 1$! Hence $\sec z$ is analytic inside and on $|z|=1$
$$\oint_C \sec z\,dz = 0$$
<hr style="margin: 20px 0;">
>information theory / entropy

random var. $X$
$\{-1, 0, 1\}$ -- with probabilities
$P(X=-1) = P(X=1) = \alpha$
$P(X=0) = 1 - 2\alpha$
$0 < \alpha < 0.5$

entropy formula
$$g(\alpha) = -2\alpha \log_2 \alpha - (1 - 2\alpha)\log_2(1 - 2\alpha)$$
max. entropy occurs when all three outcomes are equal
$2\alpha = 1 - 2\alpha \implies 4\alpha = 1 \implies \boxed{\alpha = 0.25}$
$$g(0.25) = \log_2 3 \approx 1.585\text{ bits}$$
& $g(\alpha)$ is concave -- it'll decreases away from $0.25$ to $0.5$
$$g(0.25) > g(0.3) > g(0.4)$$
<hr style="margin: 20px 0;">
>expectation of two dice

$X = X_1 + X_2$ -- each outcome of the dice
each having $\frac{1}{6}$ probability
$E[x] \to$  expectation

$$E[X_1] = E[X_2] = \frac{1 + 2 + 3 + 4 + 5 + 6}{6} = \frac{21}{6} = 3.5$$
$$E[X] = E[X_1] + E[X_2] = 3.5 + 3.5 = \boxed{\mathbf{7.00}}$$
<hr style="margin: 20px 0;">
>least square projection

$$\mathbf{a} = \begin{bmatrix} 1 \\ 1 \end{bmatrix}, \qquad \mathbf{b} = \begin{bmatrix} 0 \\ 3\sqrt{2} \end{bmatrix}$$
$$\mathbf{a}x - \mathbf{b} = \begin{bmatrix} x \\ x \end{bmatrix} - \begin{bmatrix} 0 \\ 3\sqrt{2} \end{bmatrix} = \begin{bmatrix} x \\ x - 3\sqrt{2} \end{bmatrix}$$
the euclidean norm,
$$\Vert{}\mathbf{a}x - \mathbf{b}\Vert{}_2 = \sqrt{x^2 + (x - 3\sqrt{2})^2}$$
minimize the squared norm $f(x) = \Vert{}\mathbf{a}x - \mathbf{b}\Vert{}_2^2$
take square
$$f(x)= 2x^2 - 6\sqrt{2}x + 18$$
$$f'(x) = 4x - 6\sqrt{2} = 0 \implies x = \frac{6\sqrt{2}}{4} = \frac{3\sqrt{2}}{2}$$
$$f''(x) = 4 > 0$$
put $x = \frac{3\sqrt{2}}{2}$
$$f\!\left(\frac{3\sqrt{2}}{2}\right)= \frac{18}{4} + \frac{18}{4} = \frac{36}{4} = 9$$
& take the square root again
to get the minimum euclidean norm
$$\min_x \Vert{}\mathbf{a}x - \mathbf{b}\Vert{}_2 = \sqrt{9} = \boxed{\mathbf{3.00}}$$
<hr style="margin: 20px 0;">
>mutual information

joint pmf
$P(X=0, Y=0) = 0.06$
$P(X=0, Y=1) = 0.14$
$P(X=1, Y=0) = 0.24$
$P(X=1, Y=1) = 0.56$

marginal proba.
take $x = 0$ for all & sum them together
$$P(X=0) = 0.06 + 0.14 = 0.20$$
$$P(X=1) = 0.24 + 0.56 = 0.80$$
$$P(Y=0) = 0.06 + 0.24 = 0.30$$
$$P(Y=1) = 0.14 + 0.56 = 0.70$$

independence 
-- $P(X,Y) = P(X)P(Y)$ -- for all $(x,y)$, $X$ and $Y$
$$P(X=0)P(Y=0) = 0.20 \times 0.30 = 0.06$$
$$P(X=0)P(Y=1) = 0.20 \times 0.70 = 0.14$$
$$P(X=1)P(Y=0) = 0.80 \times 0.30 = 0.24$$
$$P(X=1)P(Y=1) = 0.80 \times 0.70 = 0.56$$

mutual info.
$$I(X;Y) = \sum_{x \in \{0,1\}} \sum_{y \in \{0,1\}} P(x,y)\log\!\left(\frac{P(x,y)}{P(x)P(y)}\right)$$
$$= \sum_{x,y} P(x,y)\log(1) = \boxed{\mathbf{0.00}}$$
being obvious -- 0 or 1
<hr style="margin: 20px 0;">
>complementary f'n

$$y(t) = (At + B)e^{-2t}$$
the form $(At + B)e^{rt}$ indicates a **repeated real root** at $r = -2$ (with multiplicity 2)
$$(r - (-2))^2 = 0$$
$$(r + 2)^2 = 0$$
$$r^2 + 4r + 4 = 0$$
$$\Downarrow$$
$$\frac{\mathrm{d}^2 y}{\mathrm{d}t^2} + 4\frac{\mathrm{d}y}{\mathrm{d}t} + 4y = f(t)$$
<hr style="margin: 20px 0;">
