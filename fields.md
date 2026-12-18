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
