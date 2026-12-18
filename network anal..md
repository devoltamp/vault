#### $\boxed \wp$
---
~ it's calculated from the options
	  - name the node as $A$
	  - node voltage:$$V_A = 9\text{ V} - (1\text{ A})(3\,\Omega) = 6\text{ V}$$
	  - $R_eq$ on the left side$$R_{\text{eq}} = 2 + \frac{2 R_{\text{eq}}}{2 + R_{\text{eq}}}$$
	  - $R_{\text{eq}} = 2 + (2 \parallel R_{\text{eq}}) \implies R_{\text{eq}}^2 - 2R_{\text{eq}} - 4 = 0$ or standard $2\,\Omega$
	  - current leaving $A$ to the right $= \frac{6}{2} = 3\text{ A}$. 
	  - current entering $A$ from top $= 1\text{ A}$.
	  - so, $3 - 1 = 2 A$ is entering from the node $X$
	  - why $\frac{20}{3}$? because if current from $X$ to $A$ is $\frac{2}{3}\text{ A}$: $V_X = 6 + \frac{2}{3}(1) = \frac{20}{3}\text{ V}$
	  - a bunch of bs!

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, thick]
    % Main horizontal branch
    \draw (0,0) node[below=4pt] {$8\,\mathrm{V}$}
        to[R=$2\,\Omega$, *-*] (2.5,0) node[below=4pt] {$X$}
        to[R=$1\,\Omega$, -*] (5,0)
        to[R=$2\,\Omega$, -*] (7.8,0)
        to[R=$2\,\Omega$, -*] (10.6,0);
    % Vertical 3 Ohm branch and 1A arrow
    \draw (5,0) to[R=$3\,\Omega$, -*] (5,2.6) node[above=4pt] {$9\,\mathrm{V}$};
    \draw[-stealth] (4.45,1.8) -- (4.45,0.8);
    \node at (4.45,2.1) {$1\,\mathrm{A}$};
    % Lower triangle resistors
    \draw (7.8,0) to[R, l_=$2\,\Omega$, -*] (9.2,-1.8);
    \draw (10.6,0) to[R, l=$2\,\Omega$] (9.2,-1.8);
    % Dashed extensions
    \draw[dashed, very thick] (10.6,0) -- (11.4,0);
    \draw[dashed, very thick] (9.2,-1.8) -- (9.2,-2.6);
\end{circuitikz}
\end{document}

```
---
	  - $V = 1\angle 90^\circ\text{ V}$
	  - capacitor admittance: $Y_C = j0.25\text{ S}$
	  - inductor admittance: $Y_L = -j0.1\text{ S}$
	  - resistor admittance: $Y_R = 0.2\text{ S}$
	  - & main eq'n $I = YV$
	  - $I_C = (0.25\angle 90^\circ)(1\angle 90^\circ) = 0.25\angle 180^\circ\text{ A}$
	  - $I_L = (0.1\angle -90^\circ)(1\angle 90^\circ) = 0.1\angle 0^\circ\text{ A}$
	  - $I_R = (0.2\angle 0^\circ)(1\angle 90^\circ) = 0.2\angle 90^\circ\text{ A}$

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, thick]
    % Left AC voltage source branch
    \draw (0,0) to[sV, l=$1\angle 90^\circ\,\mathrm{V}$] (0,3.6);
    % Top and bottom rails with junction dots
    \draw (0,3.6) to[short, -*] (2.6,3.6) to[short, -*] (5.2,3.6) -- (7.8,3.6);
    \draw (0,0) to[short, -*] (2.6,0) to[short, -*] (5.2,0) -- (7.8,0);
    % Capacitor branch (i_C)
    \draw (2.6,3.6) -- (2.6,2.3) to[C, l_=$j0.25\,\mathrm{S}$] (2.6,0);
    \draw[-stealth] (2.25,3.35) -- (2.25,2.55);
    \node[left] at (2.2,2.95) {$i_C$};
    % Inductor branch (i_L)
    \draw (5.2,3.6) -- (5.2,2.3) to[L, l_=$-j0.1\,\mathrm{S}$] (5.2,0);
    \draw[-stealth] (4.85,3.35) -- (4.85,2.55);
    \node[left] at (4.8,2.95) {$i_L$};
    % Resistor branch (i_R)
    \draw (7.8,3.6) -- (7.8,2.3) to[R, l_=$0.2\,\mathrm{S}$] (7.8,0);
    \draw[-stealth] (7.45,3.35) -- (7.45,2.55);
    \node[left] at (7.4,2.95) {$i_R$};
\end{circuitikz}
\end{document}


```

---
~ as per the que. $V_o/V_s \ = \ ?$. so, find out $V_o$ & $V_s$ individually & take the ratio
	- take the middle point as ref.
	- $i_b$ from the left hand side, $i_b = \frac{v_s}{R_S + r_\pi}$
	- $v_s = i_b * (R_s + r_s)$
	- $v_o = -\beta i_b R_L$, only the current is given in the rev. direction
	- take the ratio
	- ans. $$\boxed {\frac{v_o}{v_s} = \frac{-\beta R_L}{R_S + r_\pi}}$$
```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, thick]
    % Input branch (v_s, R_S, i_b, r_pi)
    \draw (0,3) node[left] {$v_s$} to[R, l=$\mathrm{R_S}$, o-] (2.4,3) -- (3.4,3);
    \draw[-stealth] (2.5,3.25) -- (3.3,3.25) node[midway, above] {$i_b$};
    \draw (3.4,3) to[R, l=$\mathrm{r_\pi}$] (3.4,1);
    % Common ground rail
    \draw (3.4,1) to[short, -*] (4.6,1) -- (5.8,1);
    \draw (4.6,1) -- (4.6,0.3) node[ground] {};
    % Dependent current source (beta i_b)
    \draw (5.8,3) to[I, l=$\beta i_b$] (5.8,1);
    % Output branch (R_L, v_o)
    \draw (5.8,3) to[short, -*] (7.6,3) to[short, -o] (8.4,3) node[right] {$v_o$};
    \draw (7.6,3) to[R, l=$\mathrm{R_L}$] (7.6,1) -- (7.6,0.3) node[ground] {};
\end{circuitikz}
\end{document}

```

---
~ ideal BJT
$V_{CC} = 10\text{ V}$, $R_C = 5\text{ k}\Omega$, $R_E = 3\text{ k}\Omega$, $\beta = 100$, $I_B = 10\,\mu\text{A}$.
	- $I_C = \beta I_B = 100 \times 10\,\mu\text{A} = 1.0\text{ mA}$
	- $I_E = I_C + I_B = 1.01\text{ mA}$
	- $V_{CE} = V_{CC} - I_C R_C - I_E R_E = 10 - (1.0\text{ mA})(5\text{ k}\Omega) - (1.01\text{ mA})(3\text{ k}\Omega) = 10 - 5 - 3.03 = 1.97\text{ V}$ 
	- or with standard KVL $10 - 5 - 3.08 = 1.92\text{ V}$
	- once, start conducting it'll act as short ckt, one single continous path

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, thick]
    % NPN Transistor
    \draw (0,0) node[npn] (Q) {};
    % Top supply V_CC and 5k resistor
    \draw (0,2.8) node[above=2pt] {$V_{CC} = 10\,\mathrm{V}$};
    \draw (-0.35,2.8) -- (0.35,2.8);
    \draw (0,2.8) to[R, l=$5\,\mathrm{k}\Omega$, -*] (0,1.0) -- (Q.C);
    % Feedback resistor R_B and base path with I_B
    \draw (0,1.0) to[R, l_=$\mathrm{R_B}$] (-2.2,1.0) |- (Q.B);
    \draw[-stealth] (-1.8,-0.25) -- (-1.0,-0.25) node[midway, below] {$I_B$};
    % Emitter resistor 3k and ground
    \draw (Q.E) -- (0,-1.0) to[R, l=$3\,\mathrm{k}\Omega$, *-] (0,-2.8) node[ground] {};
    % V_CE measurement terminals and arrow
    \draw (0,1.0) to[short, -o] (0.9,1.0) node[right=2pt] {$+$};
    \draw (0,-1.0) to[short, -o] (0.9,-1.0) node[right=2pt] {$-$};
    \draw[stealth-stealth] (0.9,0.85) -- (0.9,-0.85) node[midway, right=2pt] {$V_{CE}$};
\end{circuitikz}
\end{document}

```

---
#rem
~ a 3-input majority gate outputs $F = 1$ whenever two or more of its inputs $X, Y, Z$ are $1$, which simplifies via a Karnaugh Map to $F = XY + YZ + ZX$

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, thick]
    % --- Left: 2x4 Karnaugh Map ---
    \draw (0,0) grid (4,2);
    \draw (0,2) -- (-0.6,2.5);
    \node at (-0.48,2.12) {$X$};
    \node at (-0.18,2.42) {$YZ$};
    \node at (-0.3,1.5) {$0$};
    \node at (-0.3,0.5) {$1$};
    \node at (0.5,2.25) {$00$};
    \node at (1.5,2.25) {$01$};
    \node at (2.5,2.25) {$11$};
    \node at (3.5,2.25) {$10$};
    % K-Map entries
    \node at (0.5,1.5) {$0$};
    \node at (1.5,1.5) {$0$};
    \node at (2.5,1.5) {$\mathbf{1}$};
    \node at (3.5,1.5) {$0$};
    \node at (0.5,0.5) {$0$};
    \node at (1.5,0.5) {$\mathbf{1}$};
    \node at (2.5,0.5) {$\mathbf{1}$};
    \node at (3.5,0.5) {$\mathbf{1}$};
    % K-Map grouping loops
    \draw[red, rounded corners=8pt] (2.18,0.12) rectangle (2.82,1.88);
    \draw[blue, dashed, rounded corners=8pt] (1.12,0.22) rectangle (2.88,0.78);
    \draw[teal, rounded corners=8pt] (2.12,0.14) rectangle (3.88,0.86);
    \node[blue] at (1.4,-0.35) {$XZ$};
    \node[red] at (2.5,-0.35) {$YZ$};
    \node[teal] at (3.6,-0.35) {$XY$};
    % --- Right: Two-Level AND-OR Logic Circuit ---
    \node at (5.3,2.5) {$X$};
    \node at (5.9,2.5) {$Y$};
    \node at (6.5,2.5) {$Z$};
    \draw (5.3,2.25) -- (5.3,-0.4);
    \draw (5.9,2.25) -- (5.9,-0.4);
    \draw (6.5,2.25) -- (6.5,-0.4);
    % AND Gates
    \node[and port, scale=0.75] (and1) at (8.2,1.9) {};
    \node[and port, scale=0.75] (and2) at (8.2,0.9) {};
    \node[and port, scale=0.75] (and3) at (8.2,-0.1) {};
    % Wire connections from rails to AND gates
    \draw (5.3,0 |- and1.in 1) node[circle, fill, inner sep=1.3pt] {} -- (and1.in 1);
    \draw (5.9,0 |- and1.in 2) node[circle, fill, inner sep=1.3pt] {} -- (and1.in 2);
    \draw (5.9,0 |- and2.in 1) node[circle, fill, inner sep=1.3pt] {} -- (and2.in 1);
    \draw (6.5,0 |- and2.in 2) node[circle, fill, inner sep=1.3pt] {} -- (and2.in 2);
    \draw (5.3,0 |- and3.in 1) node[circle, fill, inner sep=1.3pt] {} -- (and3.in 1);
    \draw (6.5,0 |- and3.in 2) node[circle, fill, inner sep=1.3pt] {} -- (and3.in 2);
    % Product labels
    \node[above] at (8.75,1.9) {$XY$};
    \node[above] at (8.75,0.9) {$YZ$};
    \node[above] at (8.75,-0.1) {$ZX$};
    % OR Gate and Output
    \node[or port, number inputs=3, scale=0.85] (or1) at (10.5,0.9) {};
    \draw (and1.out) -| (9.3,0 |- or1.in 1) -- (or1.in 1);
    \draw (and2.out) -- (or1.in 2);
    \draw (and3.out) -| (9.3,0 |- or1.in 3) -- (or1.in 3);
    \draw (or1.out) -- (11.1,0.9) node[right] {$F = XY + YZ + ZX$};
\end{circuitikz}
\end{document}

```


o/p eq'n, $F = \bar{X}YZ + X\bar{Y}Z + XY\bar{Z} + XYZ$

|   $X$   |   $Y$   |   $Z$   | Count of $1\text{s}$ | Output $F$ |        Minterm        |
| :-----: | :-----: | :-----: | :------------------: | :--------: | :-------------------: |
|   $0$   |   $0$   |   $0$   |         $0$          |    $0$     |           —           |
|   $0$   |   $0$   |   $1$   |         $1$          |    $0$     |           —           |
|   $0$   |   $1$   |   $0$   |         $1$          |    $0$     |           —           |
| **$0$** | **$1$** | **$1$** |       **$2$**        |  **$1$**   | $\bar{X}YZ$ ($m_{3}$) |
|   $1$   |   $0$   |   $0$   |         $1$          |    $0$     |           —           |
| **$1$** | **$0$** | **$1$** |       **$2$**        |  **$1$**   | $X\bar{Y}Z$ ($m_{5}$) |
| **$1$** | **$1$** | **$0$** |       **$2$**        |  **$1$**   | $XY\bar{Z}$ ($m_{6}$) |
| **$1$** | **$1$** | **$1$** |       **$3$**        |  **$1$**   |    $XYZ$ ($m_{7}$)    |

| $X \backslash YZ$ | $00$ |      $01$       |      $11$       |      $10$       |
| :---------------: | :--: | :-------------: | :-------------: | :-------------: |
|      **$0$**      | $0$  |       $0$       | **$1$** ($m_3$) |       $0$       |
|      **$1$**      | $0$  | **$1$** ($m_5$) | **$1$** ($m_7$) | **$1$** ($m_6$) 

|  #  |         Pair          |  Minterms  | Variable That Changes | Constant Variables | Product Term |
| :-: | :-------------------: | :--------: | :-------------------: | :----------------: | :----------: |
|  1  |     Vertical pair     | $m_3, m_7$ |    $X$ ($0 \to 1$)    |    $Y=1,\; Z=1$    |     $YZ$     |
|  2  | Left horizontal pair  | $m_5, m_7$ |    $Y$ ($0 \to 1$)    |    $X=1,\; Z=1$    |     $XZ$     |
|  3  | Right horizontal pair | $m_7, m_6$ |    $Z$ ($1 \to 0$)    |    $X=1,\; Y=1$    |     $XY$     |
each colored loop eliminates **one variable** to produce a 2-literal product term leading to the answer
<hr style="margin: 20px 0;">
ac steady - state

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, thick, scale=1, transform shape]
\ctikzset{bipoles/length=0.9cm}

% Source
\draw (0,0) to[sV] (0,3);
\node at (0.4,2.15) {$+$};
\node at (0.4,0.85) {$-$};
\node[left] at (-0.45,1.5) {$v_s(t)$};

% Input wires
\draw (0,3) -- (1.3,3);
\draw (0,0) -- (1.3,0);

% LTI block
\draw (1.3,-0.5) rectangle (4,3.5);
\node[align=center] at (2.65,1.5) {Linear\\Time\\Invariant\\Circuit};

% M1 in parallel
\node[draw, circle, minimum size=1cm] (M1) at (4.9,1.5) {$M_1$};
\draw (4,3) to[short, -*] (4.9,3) -- (M1.north);
\draw (4,0) to[short, -*] (4.9,0) -- (M1.south);
\node at (5.3,2.3) {$+$};
\node at (5.3,0.7) {$-$};

% M2 in series
\node[draw, circle, minimum size=1cm] (M2) at (6.4,3) {$M_2$};
\draw (4.9,3) -- (M2.west);
\draw (M2.east) -- (8.3,3);

% R, C, L branch
\draw (8.3,3)
  to[R, l=$5\,\Omega$] (8.3,2)
  to[vC, l=$C$] (8.3,1)
  to[L, l=$1\,\mathrm{H}$] (8.3,0)
  -- (4.9,0);
\end{circuitikz}
\end{document}
```

$v_s(t) = 100\cos(200t)$ 
$\omega = 200\text{ rad/s}$
$V_{s,\text{rms}} = \frac{100}{\sqrt{2}}\text{ V}$
$M_1 = 25\text{ V}$ -- volt meter
$M_2 = 5\text{ A}$ -- ameter
inductor $1\text{ H}$

$$\omega L = 200 \times 1 = 200\,\Omega$$
$$X_C = \frac{1}{\omega C} = \frac{1}{200C}$$
$$V = IR \implies R = V/I$$
$$\frac{25}{5} = 5\,\Omega$$
$$X_L = X_c$$
$$\frac{1}{200C} = 200 \implies \boxed{C = 25 \ \mu F}$$
<hr style="margin: 20px 0;">
$2$ port z -- parameters

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, line width=1pt, scale=1, transform shape]
  % Top branch: three series resistors
  \draw (0,3) to[R, l_=$2\,\Omega$, *-*] (3,3)
              to[R, l_=$2\,\Omega$, -*] (7,3)
              to[R, l_=$2\,\Omega$, -*] (10,3);

  % Shunt resistors
  \draw (3,3) to[R, l=$2\,\Omega$, -*] (3,0);
  \draw (7,3) to[R, l=$2\,\Omega$, -*] (7,0);

  % Bottom rail
  \draw (0,0) to[short, *-*] (10,0);

  % Currents
  \draw[-latex] (0.2,3.25) -- node[above] {$I_1$} (1.15,3.25);
  \draw[-latex] (9.8,3.25) -- node[above] {$I_2$} (8.85,3.25);

  % V1
  \node at (0,1.5) {$V_1$};
  \node at (0.3,2) {$+$};
  \node at (0.3,1) {$-$};
  \draw[-latex] (0,1.9) -- (0,2.8);
  \draw[-latex] (0,1.1) -- (0,0.2);

  % V2
  \node at (10,1.5) {$V_2$};
  \node at (9.7,2) {$+$};
  \node at (9.7,1) {$-$};
  \draw[-latex] (10,1.9) -- (10,2.8);
  \draw[-latex] (10,1.1) -- (10,0.2);
\end{circuitikz}
\end{document}
```

$$Z_{11} = \left.\frac{V_1}{I_1}\right|_{I_2=0}, \quad Z_{12} = \left.\frac{V_1}{I_2}\right|_{I_1=0}, \quad Z_{21} = \left.\frac{V_2}{I_1}\right|_{I_2=0}, \quad Z_{22} = \left.\frac{V_2}{I_2}\right|_{I_1=0}$$

 by taking the current conditions, from the eq'n
$$Z_{11} = Z_{22} = \frac{10}{3}\,\Omega$$
$$Z_{12} = Z_{21} = \frac{2}{3}\,\Omega$$
$I_2$ splits into $2\Omega$ & the $4\Omega$
$$I_{\text{BA}} = I_2 \cdot \frac{2\ \Omega}{2\ \Omega + 4\ \Omega} = \frac{2}{6} I_2 = \frac{1}{3} I_2$$
node A, voltages
$$V_A = I_{\text{BA}} \times 2\ \Omega = \frac{1}{3} I_2 \times 2\ \Omega = \frac{2}{3} I_2$$
because $I_1 = 0$, there is **no voltage drop** across the left-most $2\ \Omega$ resistor. Therefore, $V_1 = V_A$
$$V_1 = \frac{2}{3} I_2 \implies Z_{12} = \left.\frac{V_1}{I_2}\right\vert{}_{I_1 = 0} = \boxed{\frac{2}{3}\ \Omega }$$
$$\mathbf{Z} = \begin{bmatrix} Z_{11} & Z_{12} \\ Z_{21} & Z_{22} \end{bmatrix} = \begin{bmatrix} \dfrac{10}{3}\ \Omega & \dfrac{2}{3}\ \Omega \\ \dfrac{2}{3}\ \Omega & \dfrac{10}{3}\ \Omega \end{bmatrix}$$
<hr style="margin: 20px 0;">
