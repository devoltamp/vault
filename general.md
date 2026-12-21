#### $\boxed \wp$
---
charm $\to$ enamor $\to$ bewitch
bored $\to$ `jaded` $\to$ weary
<hr style="margin: 20px 0;">
two siblings can't share the room
allocation 1: `{P, R}`, `{T, S}`, `{Q}`
allocation 2: `{P, Q}`, `{R, T}`, `{S}`

& eliminate the single child -- S & Q out

```tikz
\usepackage{tikz}
\usetikzlibrary{positioning, arrows.meta}

\begin{document}
\begin{tikzpicture}[
  >=Stealth,
  node distance=1.2cm,
  box/.style={draw, minimum size=0.7cm, inner sep=2pt, font=\bfseries}
]
  \node (P) {$P$};
  \node (Q) [right=of P] {$Q$};
  \node (R) [box, right=of Q] {$R$};
  \node (S) [right=of R] {$S$};
  \node (T) [right=of S] {$T$};

  % Arcs from P to Q and R (above)
  \draw[->, bend left=35] (P.north) to (Q.north);
  \draw[->, bend left=45] (P.north) to (R.north);

  % Arcs from T to S and R (below)
  \draw[->, bend left=35] (T.south) to (S.south);
  \draw[->, bend left=45] (T.south) to (R.south);
\end{tikzpicture}
\end{document}
```
so, $\boxed{P}$ and $\boxed{T}$ are siblings
<hr style="margin: 20px 0;">
aman's age five years ago be $x$
& his father's age five years ago be $4x$
10 years after "five years ago"
- aman's age $= x + 10$
- father's age = $4x + 10$

take the ratio
$$\frac{x + 10}{4x + 10} = \frac{2}{5}$$
$$5(x + 10) = 2(4x + 10)$$
$$5x + 50 = 8x + 20$$
$$3x = 30 \implies \boxed{x = 10}$$
father's age when aman was born
the difference between their ages is always constant
$$4x - x = 3x = 3(10) = \boxed{30 \text{ years}}$$
<hr style="margin: 20px 0;">
$x = ?$
$$\frac{1}{\log_2 x} + \frac{1}{\log_3 x} + \frac{1}{\log_4 x} = 1$$
base changing
$$\frac{1}{\log_a x} = \log_x a$$
$$\log_x 2 + \log_x 3 + \log_x 4 = 1$$
$$\log_x (2 \times 3 \times 4) = 1$$
$$\log_x 24 = 1$$
$$x^1 = 24 \implies x = 24$$
rem. the $e^x$ form
<hr style="margin: 20px 0;">
>greatest prime factor

$$(3^{199} - 3^{196})$$
$$3^{196}(3^3 - 1)$$
$$3^3 - 1 = 27 - 1 = 26$$
$$3^{196} \times 26 = 3^{196} \times 2 \times 13$$
the prime factors are **2, 3, and 13**. The greatest among them is $\boxed{13}$
<hr style="margin: 20px 0;">
>logical seq.

**R:** _Shifu once proclaimed that all life is illusion._ — Introduces the context and Shifu's philosophy.
**S:** _One day, when a bull gave him chase, Shifu began running for his life._ — Presents the incident that contrasts with his claim.
**P:** _Shifu’s student exclaimed, “Why do you run since the bull is an illusion?”_ — The student questions Shifu's reaction based on his earlier proclamation in **R**.
**Q:** _Shifu said, “Surely my running away from the bull is also an illusion.”_ — Provides Shifu's witty reply, concluding the story.
<hr style="margin: 20px 0;">
$r = 0.5\text{ cm}$
$l = 10\text{ cm}$
duct tape -- width $= l$

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta, calc}

\begin{document}
\begin{tikzpicture}[
  >=Stealth,
  line cap=round,
  line join=round,
  thick
]
  % Parameters
  \def\r{0.48}
  \def\L{4.2}
  \def\ang{30}

  % Extrusion vector (length L at angle \ang)
  \coordinate (V) at ({\L*cos(\ang)}, {\L*sin(\ang)});

  % Circle centers (front face)
  \coordinate (C00) at (0, 0);
  \coordinate (C10) at ({2*\r}, 0);
  \coordinate (C01) at (0, {2*\r});
  \coordinate (C11) at ({2*\r}, {2*\r});

  % Outer envelope (front face)
  \draw
    (-\r, 0) -- (-\r, {2*\r})
    arc[start angle=180, end angle=90, radius=\r]
    -- ({2*\r}, {3*\r})
    arc[start angle=90, end angle=0, radius=\r]
    -- ({3*\r}, 0)
    arc[start angle=0, end angle=-90, radius=\r]
    -- (0, -\r)
    arc[start angle=-90, end angle=-180, radius=\r]
    -- cycle;

  % Four cylinders (front face)
  \draw (C00) circle (\r);
  \draw (C10) circle (\r);
  \draw (C01) circle (\r);
  \draw (C11) circle (\r);

  % Radius r indicator
  \fill (C11) circle (1.3pt);
  \draw[->] (C11) -- ++(0, \r) node[midway, left, inner sep=1.5pt] {$r$};

  % Parallel outer edges along extrusion vector V
  \foreach \P in {
    {(-\r, {2*\r})},
    {(0, {3*\r})},
    {({2*\r}, {3*\r})},
    {({3*\r}, {2*\r})},
    {({3*\r}, 0)},
    {({2*\r}, -\r)}
  } {
    \draw \P -- ++(V);
  }

  % Back-face visible rounded contour (shifted by exact V)
  \begin{scope}[shift={(V)}]
    \draw
      ({2*\r}, {3*\r})
      arc[start angle=90, end angle=0, radius=\r]
      -- ({3*\r}, 0)
      arc[start angle=0, end angle=-90, radius=\r]
      -- ({2*\r}, -\r);
  \end{scope}

  % Length l dimension line offset perpendicular to V
  \coordinate (A) at ({2*\r}, -\r);
  \coordinate (B) at ($(A)+(V)$);
  \coordinate (N) at ({0.55*sin(\ang)}, {-0.55*cos(\ang)});

  \draw[densely dotted] (A) -- ($(A)+(N)$);
  \draw[densely dotted] (B) -- ($(B)+(N)$);
  \draw[<->] ($(A)+0.8*(N)$) -- ($(B)+0.8*(N)$)
    node[midway, below right, inner sep=2pt] {$l$};
\end{tikzpicture}
\end{document}
```

length of each straight segment $= 2r$
total of $4 * 2r = 8r$

$4$ corner arcs -- each covering a quater
total of 
$$4 \times \left(\frac{1}{4} \cdot 2\pi r\right) = 2\pi r$$
adding both parts
$$P = 8r + 2\pi r = 2r(4 + \pi)$$
$$r = 0.5\text{ cm}$$
$$P = 2(0.5)(4 + \pi) = (4 + \pi)\text{ cm}$$
& area
$$P \times l = (4 + \pi) \times 10$$
$$area = 10(4 + \pi)\text{ cm}^2$$
<hr style="margin: 20px 0;">
```tikz
\usepackage{tikz}

\begin{document}
\begin{tikzpicture}[thick, line cap=round, line join=round, font=\sffamily\small]

  % --- Stage 1: Observed 5 . 2 4 ---
  \node[above] at (1.55, 1.30) {\textbf{Observed: }5$\cdot$24};
  % 5
  \draw (0.10,1.00) -- (0.65,1.00) (0.10,1.00) -- (0.10,0.50) (0.10,0.50) -- (0.65,0.50) (0.65,0.50) -- (0.65,0.00) (0.10,0.00) -- (0.65,0.00);
  % dot
  \fill (0.95,0.50) circle (1.5pt);
  % 2
  \draw (1.25,1.00) -- (1.80,1.00) (1.80,1.00) -- (1.80,0.50) (1.25,0.50) -- (1.80,0.50) (1.25,0.50) -- (1.25,0.00) (1.25,0.00) -- (1.80,0.00);
  % 4
  \draw (2.15,1.00) -- (2.15,0.50) (2.15,0.50) -- (2.70,0.50) (2.70,1.00) -- (2.70,0.00);

  % Arrow 1 -> 2
  \draw[->] (3.20,0.50) -- (4.50,0.50) node[midway, above] {Water ($V$)};

  % --- Stage 2: After vertical flip (order 5 . 2 4) ---
  \node[above] at (6.35, 1.30) {After $V$ flip};
  % 5 flipped V
  \draw (4.90,0.00) -- (5.45,0.00) (4.90,0.00) -- (4.90,0.50) (4.90,0.50) -- (5.45,0.50) (5.45,0.50) -- (5.45,1.00) (4.90,1.00) -- (5.45,1.00);
  % dot
  \fill (5.75,0.50) circle (1.5pt);
  % 2 flipped V
  \draw (6.05,0.00) -- (6.60,0.00) (6.60,0.00) -- (6.60,0.50) (6.05,0.50) -- (6.60,0.50) (6.05,0.50) -- (6.05,1.00) (6.05,1.00) -- (6.60,1.00);
  % 4 flipped V
  \draw (6.95,0.00) -- (6.95,0.50) (6.95,0.50) -- (7.50,0.50) (7.50,0.00) -- (7.50,1.00);

  % Arrow 2 -> 3
  \draw[->] (6.35,-0.30) -- (6.35,-1.40) node[midway, right] {Mirror ($H$)};

  % --- Stage 3: Both V and H applied (order 5 . 2 4) ---
  % 5 flipped V & H
  \draw (5.45,-2.80) -- (4.90,-2.80) (5.45,-2.80) -- (5.45,-2.30) (5.45,-2.30) -- (4.90,-2.30) (4.90,-2.30) -- (4.90,-1.80) (5.45,-1.80) -- (4.90,-1.80);
  % dot
  \fill (5.75,-2.30) circle (1.5pt);
  % 2 flipped V & H
  \draw (6.60,-2.80) -- (6.05,-2.80) (6.05,-2.80) -- (6.05,-2.30) (6.60,-2.30) -- (6.05,-2.30) (6.60,-2.30) -- (6.60,-1.80) (6.60,-1.80) -- (6.05,-1.80);
  % 4 flipped V & H (h shape)
  \draw (7.50,-2.80) -- (7.50,-2.30) (7.50,-2.30) -- (6.95,-2.30) (6.95,-2.80) -- (6.95,-1.80);

  % Arrow 3 -> 4
  \draw[->] (4.50,-2.30) -- (3.20,-2.30) node[midway, above] {Reverse order};

  % --- Stage 4: Original h 2 . 5 ---
  \node[below] at (1.55, -3.10) {\textbf{Original: }h2$\cdot$5};
  % h
  \draw (0.10,-1.80) -- (0.10,-2.80) (0.10,-2.30) -- (0.65,-2.30) (0.65,-2.30) -- (0.65,-2.80);
  % 2
  \draw (0.95,-1.80) -- (1.50,-1.80) (1.50,-1.80) -- (1.50,-2.30) (0.95,-2.30) -- (1.50,-2.30) (0.95,-2.30) -- (0.95,-2.80) (0.95,-2.80) -- (1.50,-2.80);
  % dot
  \fill (1.80,-2.30) circle (1.5pt);
  % 5
  \draw (2.10,-1.80) -- (2.65,-1.80) (2.10,-1.80) -- (2.10,-2.30) (2.10,-2.30) -- (2.65,-2.30) (2.65,-2.30) -- (2.65,-2.80) (2.10,-2.80) -- (2.65,-2.80);

  % Shortcut arrow: 180 deg rotation
  \draw[->, dashed] (1.55,-1.40) -- (1.55,-0.30) node[midway, left] {$180^\circ$ rot.};

\end{tikzpicture}
\end{document}
```

do this with a pencil & folding the paper
<hr style="margin: 20px 0;">
>sheet folding

$A$ & $B$ -- $24\text{ cm} \times 16\text{ cm}$
long edge $= 24\text{ cm}$
short edge $= 16\text{ cm}$

$\to$ sheet $A$ folded twice using $FO1$
the axis of folding is parallel to the **initial long edge** ($24\text{ cm}$), so the **short edge** ($16\text{ cm}$) gets halved each time
- after 1st fold: $24\text{ cm} \times 8\text{ cm}$
- after 2nd fold: $24\text{ cm} \times 4\text{ cm}$

permeter of $A$
$$P_A = 2(24 + 4) = 2(28) = 56\text{ cm}$$
$\to$ sheet $B$ folded twice using $FO2$
the axis of folding is parallel to the **initial short edge** ($16\text{ cm}$), so the **long edge** ($24\text{ cm}$) gets halved each time
- after 1st fold: $12\text{ cm} \times 16\text{ cm}$
- after 2nd fold: $6\text{ cm} \times 16\text{ cm}$

permeter of $B$
$$P_B = 2(6 + 16) = 2(22) = 44\text{ cm}$$
the ratio
$$\frac{P_A}{P_B} = \frac{56}{44} = \boxed{\frac{14}{11}}$$
<hr style="margin: 20px 0;">
