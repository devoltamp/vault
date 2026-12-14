#### $\boxed \wp$
---
~ full adder
inputs -- $A$, $B$, $C_{in}$
outputs -- $S$, $C_{out}$

| **A** | **B** | **Cin​** | **S (Sum)** | **Cout​ (Carry-out)** |   **Arithmetic Value**   |
| :---: | :---: | :------: | :---------: | :-------------------: | :----------------------: |
|   0   |   0   |    0     |      0      |           0           |     $0 + 0 + 0 = 0$      |
|   0   |   0   |    1     |      1      |           0           |     $0 + 0 + 1 = 1$      |
|   0   |   1   |    0     |      1      |           0           |     $0 + 1 + 0 = 1$      |
|   0   |   1   |    1     |      0      |           1           | $0 + 1 + 1 = 2$ ($10_2$) |
|   1   |   0   |    0     |      1      |           0           |     $1 + 0 + 0 = 1$      |
|   1   |   0   |    1     |      0      |           1           | $1 + 0 + 1 = 2$ ($10_2$) |
|   1   |   1   |    0     |      0      |           1           | $1 + 1 + 0 = 2$ ($10_2$) |
|   1   |   1   |    1     |      1      |           1           | $1 + 1 + 1 = 3$ ($11_2$) |
$S$ is `1` whenever an **odd** number of inputs are `1`
$C_{\text{out}}$ is `1` whenever **at least two** of the three inputs are `1`
$$S = A \oplus B \oplus C_{\text{in}}$$
$$C_{\text{out}} = AB + C_{\text{in}}(A \oplus B)$$

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, thick, >=stealth]
    % Downward-pointing XOR gate
    \node[xor port, rotate=-90, scale=0.8] (xor1) at (1.5, 2.3) {};
    % Input X
    \node[above] at (0.4, 3.8) {$X$};
    \draw[->] (0.4, 3.8) -- (0.4, 1.0);
    % Input Y
    \node[above] at (xor1.in 2 |- 0, 3.8) {$Y$};
    \draw (xor1.in 2 |- 0, 3.8) -- (xor1.in 2);
    % Input Z and branch to carry-in
    \node[above] at (xor1.in 1 |- 0, 3.8) {$Z$};
    \draw (xor1.in 1 |- 0, 3.8) -- (xor1.in 1);
    \fill (xor1.in 1 |- 0, 3.35) circle (2pt);
    \draw[->] (xor1.in 1 |- 0, 3.35) -- (3.0, 3.35) -- (3.0, 0.5) -- (2.25, 0.5);
    % XOR output to Full Adder
    \draw[->] (xor1.out) -- (xor1.out |- 0, 1.0);
    % Full Adder trapezoid block
    \draw (-0.3, 1.0) -- (2.5, 1.0) -- (2.0, 0.0) -- (0.2, 0.0) -- cycle;
    \node[align=center] at (1.1, 0.5) {full\\adder};
    % 2-bit output F
    \draw[->] (1.1, 0.0) -- (1.1, -0.95) node[below] {$F$};
    \draw (0.98, -0.52) -- (1.22, -0.32);
    \node[right] at (1.18, -0.42) {$2$};
\end{circuitikz}
\end{document}

```

control bit is `0`: $P \oplus 0 = P$
control bit is `1`: $P \oplus 1 = \bar P$

$\text{S} = X \oplus Y \oplus 1 = \overline{X \oplus Y}$
as such, $$\text{S} = (X \oplus Y) \oplus 1 = \overline{X \oplus Y}$$
adding $1$ via the $C_{in}$ performs the 2's compliment aka $\boxed {subtraction}$
<hr style="margin: 20px 0;">
