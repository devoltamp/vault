#### $\boxed \wp$
---
~ linearity & time-invarience
	  - $h_1[n]$ and $h_2[n]$ are LTI subsystems
	  - $b > 0$ is a constant
	  - $\delta[n]$ is the unit impulse
	  - $\forall$ is linear & timeinvarient. so, the sys. is also gonna be LTI.

```tikz
\begin{document}
\begin{tikzpicture}[
    thick,
    >=stealth,
    block/.style={draw, rectangle, minimum width=1.1cm, minimum height=0.9cm, align=center},
    sum/.style={draw, circle, minimum size=0.6cm, inner sep=0pt, font=\bfseries}
]
    % Nodes
    \node (x) at (0, 0) {$x[n]$};
    \node[block] (h1) at (1.8, 0) {$h_1[n]$};
    \node[font=\footnotesize] at (1.8, -0.75) {Subsystem 1};
    \node[sum] (sum1) at (3.6, 0) {$+$};
    \node (in1) at (3.6, -1.3) {$b\,\delta[n]$};
    \node[block] (h2) at (5.4, 0) {$h_2[n]$};
    \node[font=\footnotesize] at (5.4, -0.75) {Subsystem 2};
    \node[sum] (sum2) at (7.2, 0) {$+$};
    \node (in2) at (7.2, -1.3) {$-b\,\delta[n]$};
    \node (y) at (9.0, 0) {$y[n]$};
    % Arrows
    \draw[->] (x) -- (h1);
    \draw[->] (h1) -- (sum1);
    \draw[->] (in1) -- (sum1);
    \draw[->] (sum1) -- (h2);
    \draw[->] (h2) -- (sum2);
    \draw[->] (in2) -- (sum2);
    \draw[->] (sum2) -- (y);
    % Outer dashed enclosure
    \draw[dashed] (0.9, -1.75) rectangle (8.1, 0.95);
\end{tikzpicture}
\end{document}

```
<hr style="margin: 20px 0;">
~ continuous time signal
	  - $f(t)$
	  - $F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-j\omega t}\,dt$ -- fourier tranform
	  - using triangle inequality for integrals$$|F(\omega)| = \left|\int_{-\infty}^{\infty} f(t)e^{-j\omega t}\,dt\right| \le \int_{-\infty}^{\infty} |f(t)|\,|e^{-j\omega t}|\,dt = \int_{-\infty}^{\infty} |f(t)|\,dt$$
	  - here, $\vert{}e^{-j\omega t}\vert{} = 1$, rest is just taking mods & finding out the ans.
<hr style="margin: 20px 0;">
#rem 
~ sampling theorem
$f(t)$ 
bandlimited to $[-\omega_c, \omega_c]$
sampled by $p(t) = \sum_{n=-\infty}^{\infty} \delta(t - \tau - nT_s)$
passed through ideal LPF

$y(t) = f(t) \cdot p(t)$
$t - \tau - nT_s = 0 \implies t = nT_s +\tau$ 
$$y(t) = \sum_{n=-\infty}^{\infty} f(nT_s + \tau)\delta(t - \tau - nT_s)$$
shifting time by $\tau$ gives a standard uniform impulse train sampling shifted by $\tau$
$$\omega_s = \frac{2\pi}{T_s} > 2\omega_c$$
$$f_s > 2f_c$$
$\omega_c \to \text{cutoff}$
$T_s \to \text{passband gain}$
spectral replicas do not overlap, and recovering from the shifted impulse train yields $f(t - \tau)$.
$$\boxed{f(t - \tau) \implies T_s < \pi/\omega_c}$$
<hr style="margin: 20px 0;">
>fourier series scaling

$f(t)\to$ periodic
$T_0\to$ fundamental per.
$y(t) = f(\alpha t)$
$\alpha > 1$
fourier series expansion of $f(t)$ & $y(t)$ is not that important

$f(t) \implies f(\alpha t)$
time scaling $f(\alpha t)$ compresses period to $$T_y = \frac{T_0}{\alpha}$$
while Fourier series coefficients remain unchanged
$$d_k = c_k$$
-- for all $k$
<hr style="margin: 20px 0;">
