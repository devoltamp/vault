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
stability

```tikz
\usepackage{tikz}
\begin{document}

\begin{tikzpicture}[thick, >=stealth, font=\large]
    % Input arrow and label
    \draw[->] (-2.2, 0) -- (-0.55, 0);
    \node[below] at (-1.45, -0.05) {$R(s)$};

    % Summing junction
    \draw (0, 0) circle (0.55);
    \draw (-0.389, 0.389) -- (0.389, -0.389);
    \draw (-0.389, -0.389) -- (0.389, 0.389);
    \node at (-0.3, 0) {$+$};
    \node at (0, -0.32) {$-$};

    % Arrow to M(s)
    \draw[->] (0.55, 0) -- (1.2, 0);

    % Block M(s)
    \draw (1.2, -0.5) rectangle (2.6, 0.5);
    \node at (1.9, 0) {$M(s)$};

    % Arrow to G(s)
    \draw[->] (2.6, 0) -- (3.3, 0);

    % Block G(s)
    \draw (3.3, -0.5) rectangle (4.7, 0.5);
    \node at (4.0, 0) {$G(s)$};

    % Output arrow and label
    \draw[->] (4.7, 0) -- (6.3, 0);
    \node[below] at (5.85, -0.05) {$Y(s)$};

    % Unity negative feedback loop with mid-segment arrows
    \draw[->] (5.3, 0) -- (5.3, -0.8);
    \draw (5.3, -0.8) -- (5.3, -1.5);
    \draw[->] (5.3, -1.5) -- (2.6, -1.5);
    \draw (2.6, -1.5) -- (0, -1.5);
    \draw[->] (0, -1.5) -- (0, -0.55);
\end{tikzpicture}

\end{document}

```

$G(s) = \frac{1}{10s^2}$
$H(s) = 1$
$M(s) \to$ controller

$\to 1$
$M(s) = \frac{K_I}{s}$ ($K_I > 0$)
char. eq'n 
$$1 + G(s)\cdot H(s)\cdot M(s) = 0$$
$$1 + \frac{K_I}{10s^3} = 0$$$$10s^3 + K_I = 0$$
the $s^2$ coefficient is $0$, 
by routh–hurwitz there are always poles in the right-half plane / imaginary axis for any $K_I > 0 \implies \boxed{\text{unstable}}$ -- true

$\to 2$
$M(s) = K_P + sK_D$
char. eq'n
$$10s^2 + K_D s + K_P = 0$$
forall, $10, K_D, K_P > 0$
$\boxed{stable}$ for any postive value of $K_P \ \& \ K_D$
<hr style="margin: 20px 0;">
RH method
$p(s) = s^5 + 7s^4 + 3s^3 - 33s^2 + 2s - 40$

| $s^5$ |                   $1$                    |      $3$       |  $2$  | $0$ |
| :---: | :--------------------------------------: | :------------: | :---: | :-: |
| $s^4$ |                   $7$                    |     $-33$      | $-40$ | $0$ |
| $s^3$ | $\frac{7*3 - (-33*1)}{7} = \frac{54}{7}$ | $\frac{54}{7}$ |  $0$  | $0$ |
| $s^3$ |                   $1$                    |      $1$       |  $0$  | $0$ |
| $s^2$ |                  $-40$                   |     $-40$      |  $0$  | $0$ |
| $s^2$ |                   $-1$                   |      $-1$      |  $0$  | $0$ |
| $s^1$ |                   $-2$                   |      $0$       |  $0$  | $0$ |
| $s^0$ |                   $-1$                   |      $0$       |  $0$  | $0$ |
auxiliary polynomial $A(s)$ from the row immediately above the row of zeros (the $s^2$ row)
$$A(s) = -s^2 - 1 = 0$$
$$s^2 + 1 = 0 \implies s = \pm j$$
$s = +j$ and $s = -j$ -- $\boxed{I = 2}$ 
$$\frac{dA(s)}{ds} = -2s$$
only $1$ sign change -- $\boxed{R = 1}$
degree of the polynomial is $5$
the total number of roots is $L + I + R = 5$
$$L = 5 - I - R = 5 - 2 - 1 = 2$$
$$\boxed{L = 2}$$
factorized $p(s)$
-- [last part](https://gemini.google.com/app/4a99834b7fa69671) is done totally random by taking $s = 2$ & other things
$$p(s) = (s - j)(s + j)(s - 2)(s + 4)(s + 5)$$
<hr style="margin: 20px 0;">
>state space stability

$$\dot{\mathbf{x}}(t) = \begin{bmatrix} 2 & 0 & 0 \\ 0 & -2 & 0 \\ 0 & 0 & 0 \end{bmatrix}\mathbf{x}(t) + \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}u(t)$$
eigenvalues;
$\lambda_1 = +2$ (unstable)
$\lambda_2 = -2$ (stable)
$\lambda_3 = 0$ (integrator / marginally stable).

because $\lambda_1 = +2 > 0$ and $\lambda_3 = 0$, there exist bounded inputs $u(t)$ that drive state trajectories to become unbounded
& for $u(t) = 0$ with non-zero initial state $x_1(0) \neq 0$, $x_1(t)$ grows exponentially

$\boxed{ans}$
there exists a bounded input such that the signal $x_1(t)$, $x_2(t)$, and $x_3(t)$ are unbounded
&
there exists a bounded input such that atleast one of the signals $x_1(t)$, $x_2(t)$ and $x_3(t)$ is unbounded
bounded i/p $\iff$ $x_{1, \ 2, \ 3}$ being unbounded
<hr style="margin: 20px 0;">
>sfg

```tikz
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}[line width=1pt, >={Latex[length=2.5mm]}]

  % ---------- Summing junctions ----------
  \draw (0,0) circle (0.75);
  \draw (-0.53,-0.53) -- (0.53,0.53);
  \draw (-0.53, 0.53) -- (0.53,-0.53);
  \node[font=\small] at (-0.42,0.02) {$+$};
  \node[font=\small] at (0,-0.42)    {$-$};

  \draw (6.9,0) circle (0.75);
  \draw (6.37,-0.53) -- (7.43,0.53);
  \draw (6.37, 0.53) -- (7.43,-0.53);
  \node[font=\small] at (6.9,0.42)  {$+$};
  \node[font=\small] at (6.48,0.02) {$+$};

  % ---------- Blocks ----------
  \draw (2.35,-0.6) rectangle (3.85,0.6);
  \node at (3.1,0) {$G_1$};
  \draw (3.39,1.4) rectangle (4.89,2.6);
  \node at (4.14,2) {$G_2$};

  % ---------- Input ----------
  \draw[->] (-2.5,0) -- (-0.75,0);
  \node at (-2.1,-0.55) {$R(s)$};

  % ---------- Forward path through G1 ----------
  \draw (0.75,0) -- (1.5,0);
  \draw[->] (1.5,0) -- (2.35,0);
  \draw[->] (3.85,0) -- (6.15,0);

  % ---------- Upper path through G2 ----------
  \draw (1.5,0) -- (1.5,2) -- (3.39,2);
  \draw[->] (1.5,0.5) -- (1.5,1.0);
  \draw[->] (3.2,2) -- (3.39,2);
  \draw (4.89,2) -- (6.9,2);
  \draw[->] (5.6,2) -- (5.9,2);
  \draw[->] (6.9,2) -- (6.9,0.75);

  % ---------- Output ----------
  \draw[->] (7.65,0) -- (9.3,0);
  \node at (9.0,-0.55) {$Y(s)$};

  % ---------- Feedback path ----------
  \draw (5.0,0) -- (5.0,-1.6) -- (0,-1.6);
  \draw[->] (0,-1.6) -- (0,-0.75);
  \draw[->] (5.0,0) -- (5.0,-0.8);
  \draw[->] (2.7,-1.6) -- (2.3,-1.6);

\end{tikzpicture}
\end{document}
```


```tikz
\usetikzlibrary{arrows.meta,decorations.markings}
\begin{document}
\begin{tikzpicture}[line width=1pt,
  mid arrow/.style={postaction={decorate, decoration={markings,
      mark=at position 0.5 with {\arrow{Latex[length=2.8mm]}}}}},
  dot/.style={circle, draw, fill=white, inner sep=2pt}]

  % ---------- Nodes ----------
  \node[dot, label={[label distance=2pt]left:$R(s)$}]  (R) at (0,0)   {};
  \node[dot] (A) at (2,0)   {};
  \node[dot] (B) at (5.2,0) {};
  \node[dot] (C) at (7.2,0) {};
  \node[dot, label={[label distance=2pt]right:$Y(s)$}] (Y) at (9.2,0) {};

  % ---------- Straight branches ----------
  \draw[mid arrow] (R) -- node[below=2pt] {$1$}   (A);
  \draw[mid arrow] (A) -- node[below=2pt] {$G_1$} (B);
  \draw[mid arrow] (B) -- node[below=2pt] {$1$}   (C);
  \draw[mid arrow] (C) -- node[below=2pt] {$1$}   (Y);

  % ---------- Forward branch G2 (arc above) ----------
  \draw[mid arrow] (A) .. controls (2.3,1.7) and (6.9,1.7) .. (C)
        node[pos=0.5, above=2pt] {$G_2$};

  % ---------- Feedback branch (arc below) ----------
  \draw[mid arrow] (B) .. controls (5.0,-2.0) and (2.2,-2.0) .. (A);
  \node at (3.6,-2.2) {$-1$};

\end{tikzpicture}
\end{document}
```

keep an eye on the two summing part at the right side
<hr style="margin: 20px 0;">
>bode magnitude plot

**1 decade** corresponds to a frequency ratio of $10$
**1 octave** corresponds to a frequency ratio of $2$

gotta convert db/decade $\to$ db/octave
$$[-]\text{ dB/decade} \times \log_{10}(2)$$
$$40\text{ dB/decade} \times \log_{10}(2) \approx 12\text{ dB/octave}$$
ans -- $\boxed{12\text{ dB/octave}}$
<hr style="margin: 20px 0;">
>final value theorem

```tikz
\begin{document}
\begin{tikzpicture}[>=stealth, thick, scale=1.2, transform shape]
  % Summing junction and block
  \node[draw, circle, minimum size=0.6cm, inner sep=0pt] (sum) at (2.5,0) {$+$};
  \node[draw, rectangle, minimum width=2.6cm, minimum height=1.3cm] (G) at (5.6,0) {$G(s)$};

  % Forward path
  \draw[->] (0,0) -- node[above, pos=0.3] {$R(s)$} node[above, pos=0.9] {$+$} (sum);
  \draw[->] (sum) -- node[above] {$E(s)$} (G);
  \draw[->] (G) -- node[above, pos=0.65] {$Y(s)$} (9.4,0);

  % Feedback path
  \draw[->] (8.4,0) -- (8.4,-1.6) -- (2.5,-1.6) -- node[left, pos=0.75] {$-$} (sum);
\end{tikzpicture}
\end{document}
```

unity feedback
$$R(s) = \frac{1}{s}$$
error laplace
$$E(s) = \frac{R(s)}{1 + G(s)} = \frac{1}{s\left(1 + \frac{6}{s(s+1)(s+2)}\right)}$$
final value theorem
$$\lim_{s \to 0} sE(s) = 0$$
valid only when all poles of $E(s)$ $\implies$ $1 + G(s)$ lies in the left half plane
in $s$ domain
$$1 + G(s) = 0 \implies s(s+1)(s+2) + 6 = 0$$
$$s^3 + 3s^2 + 2s + 6 = 0$$
$$(s^2 + 2)(s + 3) = 0$$
$$s = -3$$
$$s = \pm j\sqrt{2}$$
its response contains a sustained sinusoidal component at $\omega = \sqrt{2}\text{ rad/s}$
so $e(t)$ oscillates indefinitely and $\lim_{t \to \infty} e(t)$ does $\boxed{not}$ exist
<hr style="margin: 20px 0;">
