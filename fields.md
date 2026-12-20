#### $\boxed \wp$
---
>surface charge integral

square sheet
$x \in [-2, 2]$
$y \in [-2, 2]$
surface charge density $\to \rho_s(x, y) = 4|y|\,\mu\text{C/m}^2$
charge $Q = \ ?$

```tikz
\usetikzlibrary{patterns,arrows.meta}
\begin{document}
\begin{tikzpicture}[line width=1pt, scale=1.2]

  % Hatched square
  \draw[pattern=north east lines, pattern color=gray!60, line width=1.2pt]
        (-2,-2) rectangle (2,2);

  % Axes
  \draw[-{Latex[length=3mm]}] (-3.6,0) -- (3.5,0)
        node[right] {$x$ (m)};
  \draw[-{Latex[length=3mm]}] (0,-3.4) -- (0,3.6)
        node[above] {$y$ (m)};

  % Corner labels
  \node[above left]  at (-2,2)  {$(-2,\,2)$};
  \node[above right] at (2,2)   {$(2,\,2)$};
  \node[below left]  at (-2,-2) {$(-2,\,-2)$};
  \node[below right] at (2,-2)  {$(2,\,-2)$};

\end{tikzpicture}
\end{document}
```

$$Q = \int_{-2}^{2}\int_{-2}^{2} 4|y|\,dx\,dy = 4 \times 4 \times 2\int_{0}^{2} y\,dy $$
$$= 32 \left[\frac{y^2}{2}\right]_{0}^{2} = 32 \times 2 = \boxed{64\,\mu\text{C}}$$
<hr style="margin: 20px 0;">
>ohm's law in point form

$E = 0.01\text{ V/m}$
diameter $d = 1\text{ mm} = 10^{-3}\text{ m}$ 
$r = 0.5 \times 10^{-3}\text{ m}$
conductivity $\to \sigma = 5.8 \times 10^7\text{ S/m}$

$$A = \pi r^2 \approx 7.854 \times 10^{-7}\text{ m}^2$$
$$J = \sigma E = 5.8 \times 10^5\text{ A/m}^2$$
$$I = J A \approx \boxed{0.46\text{ A}}$$
<hr style="margin: 20px 0;">
>transmission line power

characteristic -- $Z_0 = 50\ \Omega$
load -- $Z_L = (50 - j75)\ \Omega$
average incident power -- $P_i = 10\text{ mW}$

reflection coefficeint,
$$\Gamma_L = \frac{Z_L - Z_0}{Z_L + Z_0}$$
$$\Gamma_L = \frac{-j3}{4 - j3}$$
take the mod
$$\vert{}\Gamma_L\vert{} = \frac{\vert{}-j3\vert{}}{\vert{}4 - j3\vert{}} = \frac{3}{\sqrt{4^2 + (-3)^2}} = \frac{3}{\sqrt{16 + 9}} = \frac{3}{5} = 0.6$$
power @load
$$P_L = P_i \left(1 - \vert{}\Gamma_L\vert{}^2\right)$$
$$ = 10\text{ mW} \times (1 - 0.36) = 10 \times 0.64 = \boxed{6.4\text{ mW}}$$
<hr style="margin: 20px 0;">
>faraday's law

```tikz
\usepackage{tikz}
\usetikzlibrary{patterns,arrows.meta,decorations.pathmorphing}

\begin{document}
\begin{tikzpicture}[
    line width=1pt,
    scale=1.1,
    resistor/.style={
      decorate,
      decoration={zigzag, segment length=4.2mm, amplitude=1.4mm}
    }
  ]

  % Hatched loop area (xy-plane)
  \fill[pattern=north east lines, pattern color=gray!60]
    (-1.5,-1.5) rectangle (1.5,1.5);

  % Top and bottom conductors
  \draw[line width=1.2pt] (-1.5,1.5) -- (1.5,1.5);
  \draw[line width=1.2pt] (-1.5,-1.5) -- (1.5,-1.5);

  % Left 2 Ohm resistor branch
  \draw[line width=1.2pt] (-1.5,1.5) -- (-1.5,0.75);
  \draw[line width=1.2pt, resistor] (-1.5,0.75) -- (-1.5,-0.75);
  \draw[line width=1.2pt] (-1.5,-0.75) -- (-1.5,-1.5);
  \node[left=3pt] at (-1.5,0) {$2\,\Omega$};

  % Right 2 Ohm resistor branch
  \draw[line width=1.2pt] (1.5,1.5) -- (1.5,0.75);
  \draw[line width=1.2pt, resistor] (1.5,0.75) -- (1.5,-0.75);
  \draw[line width=1.2pt] (1.5,-0.75) -- (1.5,-1.5);
  \node[right=3pt] at (1.5,0) {$2\,\Omega$};

  % Current arrow I on top branch
  \draw[-{Latex[length=3mm]}, line width=1.2pt] (0.55,1.5) -- (-0.45,1.5);
  \node[above=2pt] at (0.05,1.5) {$I$};

  % Loop Area label and curved pointer
  \node[below=4pt] (lbl) at (0,-1.65) {Loop Area};
  \draw[-{Latex[length=3mm]}] (lbl.north) to[bend left=22] (0.15,-0.15);

  % 3D coordinate axes (x, y, z)
  \begin{scope}[shift={(3.8,0)}, dashed]
    \draw[-{Latex[length=3mm]}] (0,0) -- (2.1,0) node[right] {$x$};
    \draw[-{Latex[length=3mm]}] (0,0) -- (0,2.1) node[above] {$y$};
    \draw[-{Latex[length=3mm]}] (0,0) -- (-1.05,-1.05) node[below left] {$z$};
  \end{scope}

\end{tikzpicture}
\end{document}
```

$A = 5\text{ m}^2$ -- $xy$ plane
$B(t) = 0.5t\,\hat{z}\text{ T}$
$2\ \Omega$ each res.

magnetic flux
$$\Phi(t) = B(t) \cdot A = (0.5t) \times 5 = 2.5t\text{ Wb}$$
induced emf
using faraday's law of electromagnetic induction
$$\vert{}\mathcal{E}\vert{} = \left\vert{}\frac{d\Phi}{dt}\right\vert{} = \left\vert{}\frac{d}{dt}(2.5t)\right\vert{} = 2.5\text{ V}$$
$$R_{\text{total}} = 2\ \Omega + 2\ \Omega = 4\ \Omega$$
ohm's law
$$\vert{}I\vert{} = \frac{\vert{}\mathcal{E}\vert{}}{R_{\text{total}}} = \frac{2.5\text{ V}}{4\ \Omega}\approx \boxed{0.63\text{ A}}$$
<hr style="margin: 20px 0;">
