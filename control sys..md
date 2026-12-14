#### $\boxed \wp$
---
~ gain crossover freq. ($\omega_{gc}$) -- magnitude of $O/L$ transfer f'n being 1
		- $\vert{}G(j\omega_{gc})H(j\omega_{gc})\vert{} = 1$
		- intersection with the *unit circle*
~ phase crossover freq. ($\omega_{pc}$) -- phase angle being $-180\degree$
		- $\angle G(j\omega_{pc})H(j\omega_{pc}) = -180^\circ$
		- intersection with the *negative real axis*

![[Pasted image 20261213224257.png|466]]

point $S$ lies on the unit circle ($\omega_S$ is gain crossover) and point $Q$ lies on the negative real axis ($\omega_Q$ is phase crossover).
unit circle $\implies$ gain crossover
$-ve$ real axis $\implies$ phase crossover
<hr style="margin: 20px 0;">
#rem
for the value of $K$ -- gotta check both the conditions

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[thick, >=stealth]
    % --- Figure (i): Control System Block Diagram ---
    \draw[->] (1.2, 5.2) -- (2.2, 5.2) node[midway, below=1pt] {$R(s)$};
    % Summing junction
    \draw (2.6, 5.2) circle (0.4);
    \draw (2.317, 5.483) -- (2.883, 4.917);
    \draw (2.317, 4.917) -- (2.883, 5.483);
    \node[font=\footnotesize] at (2.4, 5.2) {$+$};
    \node[font=\footnotesize] at (2.6, 4.98) {$-$};
    % Block K
    \draw[->] (3.0, 5.2) -- (3.4, 5.2);
    \draw (3.4, 4.85) rectangle (4.5, 5.55) node[midway] {$K$};
    % Block G(s)
    \draw[->] (4.5, 5.2) -- (4.9, 5.2);
    \draw (4.9, 4.85) rectangle (6.0, 5.55) node[midway] {$G(s)$};
    % Output Y(s)
    \draw[->] (6.0, 5.2) -- (7.0, 5.2) node[midway, below=1pt] {$Y(s)$};
    % Unity Feedback Path
    \fill (6.3, 5.2) circle (1.5pt);
    \draw (6.3, 5.2) -- (6.3, 4.3);
    \draw[->] (6.3, 4.3) -- (4.45, 4.3);
    \draw (4.45, 4.3) -- (2.6, 4.3);
    \draw[->] (2.6, 4.3) -- (2.6, 4.8);
    \node[font=\footnotesize] at (4.45, 4.0) {Figure (i)};
    % --- Figure (ii): Root Locus Plot ---
    % Axes
    \draw[->] (0.7, 0.2) -- (0.7, 3.1);
    \node[rotate=90, font=\small] at (0.15, 1.65) {Imaginary axis};
    \draw[->] (0.7, 0.2) -- (7.6, 0.2);
    \node[font=\small] at (4.4, -0.35) {Real axis};
    % Y-axis ticks & dashed lines
    \draw (0.62, 2.95) -- (0.7, 2.95) node[left=2pt, font=\small] {$j1$};
    \draw (0.62, 0.2) -- (0.7, 0.2) node[left=2pt, font=\small] {$-j1$};
    \node[left=3pt, font=\small] at (0.7, 1.575) {$0$};
    \draw[dashed, thin] (0.7, 2.95) -- (7.3, 2.95);
    \draw[dashed, thin] (0.7, 1.575) -- (7.3, 1.575);
    % X-axis ticks & vertical dashed lines
    \foreach \x/\lbl in {1.6/-4, 3.45/-3, 5.3/-2, 7.15/-1} {
        \draw (\x, 0.2) -- (\x, 0.12) node[below=1pt, font=\small] {$\lbl$};
        \draw[dashed, thin] (\x, 0.2) -- (\x, 2.95);
    }
    % Circular Locus (centered between x=-2 and x=-3 -> x=4.375, radius=1.375)
    \draw[very thick] (4.375, 1.575) circle (1.375);
    \draw[->, very thick] (4.37, 2.95) -- (4.38, 2.95);
    \draw[->, very thick] (4.37, 0.2) -- (4.38, 0.2);
    % Real-axis branches and directional arrows
    \draw[very thick] (1.6, 1.575) -- (3.45, 1.575);
    \draw[very thick] (5.3, 1.575) -- (7.15, 1.575);
    \draw[->, very thick] (6.8, 1.575) -- (6.55, 1.575);
    \draw[->, very thick] (5.65, 1.575) -- (5.9, 1.575);
    \draw[->, very thick] (2.6, 1.575) -- (2.3, 1.575);
    \draw[->, very thick] (2.95, 1.575) -- (3.15, 1.575);
    % Open-loop zeros (O at -4 and -3)
    \draw[very thick, fill=white] (1.6, 1.575) circle (2.8pt);
    \draw[very thick, fill=white] (3.45, 1.575) circle (2.8pt);
    % Open-loop poles (X at -2 and -1)
    \foreach \px in {5.3, 7.15} {
        \draw[very thick] (\px-0.09, 1.575-0.09) -- (\px+0.09, 1.575+0.09);
        \draw[very thick] (\px-0.09, 1.575+0.09) -- (\px+0.09, 1.575-0.09);
    }
    % Legend Box
    \draw (0.65, -0.45) rectangle (3.35, -1.15);
    \draw[very thick] (0.85, -0.65) circle (2.2pt);
    \node[right, font=\footnotesize] at (0.98, -0.65) {Open loop zeros};
    \draw[very thick] (0.78, -1.02) -- (0.92, -0.88);
    \draw[very thick] (0.78, -0.88) -- (0.92, -1.02);
    \node[right, font=\footnotesize] at (0.98, -0.95) {Open loop poles};
    \node[font=\footnotesize] at (4.4, -0.95) {Figure (ii)};
\end{tikzpicture}
\end{document}

```

a point $s_0 = -1 + j1$ lies on the root locus for $K \ge 0$
only if $$\sum \angle(s_0 - z_i) - \sum \angle(s_0 - p_k) = (2m + 1)180^\circ$$
	- the angle sum is not an odd multiple of $180\degree$ for any postive $K$
	- $\boxed{\text{for no positive value of K}}$
$$or$$
to lie on root locus -- it must satisfy the angle and magnitude condition BOTH
$\dagger$ angle condition
	- $s = -1 + j1$
	- $\angle{G(S_0)} = \pm \ 180\degree$
	- $$G(s) = \frac{(s + 3)(s + 4)}{(s + 1)(s + 2)}$$
	- putting $s = -1 + j1$
	- $$G(-1 + j1) = \frac{(2 + j1)(3 + j1)}{(j1)(1 + j1)}$$
	- in the 1st quadrant$$\angle(a + jb) = \arctan\!\left(\frac{b}{a}\right)$$
	- final sum,
	- numerator factors $+\angle$
	- denominator factor $-\angle$
	- like this,$$\angle G(-1 + j1) = 26.57^\circ + 18.43^\circ - 90^\circ - 45^\circ$$
	- $\angle G(-1 + j1) = -90\degree \ne 180\degree$
	- $\boxed{\text{for no positive value of K}}$
<hr style="margin: 20px 0;">
