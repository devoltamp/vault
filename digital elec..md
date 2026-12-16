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
weighted -- registor DAC

```tikz
\usepackage{circuitikz}
\begin{document}

\begin{circuitikz}[american]
    % Op-amp placed first to anchor the summing line cleanly
    \draw (6.5, -0.5) node[op amp] (opamp) {};

    % Summing junction & bottom rail aligned to opamp.-
    \draw (opamp.-) -- ++(-0.6, 0) coordinate (sum)
        to[short, *-*] ++(-1.0, 0) coordinate (b0)
        to[short, -*] ++(-1.4, 0) coordinate (b1)
        to[short, -*] ++(-1.4, 0) coordinate (b2)
        -- ++(-1.4, 0) coordinate (b3);

    % Top V_REF rail (3 units above summing rail)
    \draw (b3) ++(-1.2, 3) node[left] {$V_{REF} = 2\,\mathrm{V}$}
        to[short, o-*] ++(1.2, 0) coordinate (t3)
        to[short, -*] ++(1.4, 0) coordinate (t2)
        to[short, -*] ++(1.4, 0) coordinate (t1)
        -- ++(1.4, 0) coordinate (t0);

    % Four weighted resistor and switch branches
    \draw (b3) to[nos, l=$b_3$] ++(0, 1.4) to[R, l=$R$] (t3);
    \draw (b2) to[nos, l=$b_2$] ++(0, 1.4) to[R, l=$2R$] (t2);
    \draw (b1) to[nos, l=$b_1$] ++(0, 1.4) to[R, l=$4R$] (t1);
    \draw (b0) to[nos, l=$b_0$] ++(0, 1.4) to[R, l=$8R$] (t0);

    % Non-inverting input & ground
    \draw (opamp.+) -- ++(-0.4, 0) -- ++(0, -0.6) node[ground] {};

    % Output & feedback resistor
    \draw (opamp.out) -- ++(0.4, 0) coordinate (out)
        to[short, *-o] ++(0.6, 0) node[right] {$V_O$};
    \draw (sum) -- ++(0, 1.5) coordinate (fb)
        to[R, l=$R$] (out |- fb) -- (out);
\end{circuitikz}

\end{document}
```
4 bit weighted reg. DAC
$V_{ref} = 2V$
feedback reg. -- $R_f = R$

bit changes `1110` $\to$ `1101` 
$b_1$ ($1 \to 0$) and bit $b_0$ ($0 \to 1$) -- net change of $1$ LSB step
in binary 01 $\to$ 10 -- in decimal 1 $\to$ 2
$$V_o = -V_{\text{REF}} \cdot R_f \left(\frac{b_3}{R} + \frac{b_2}{2R} + \frac{b_1}{4R} + \frac{b_0}{8R}\right)$$
when $R_f = R$, it get's cancelled out
$$V_o = -V_{\text{REF}} \left(b_3 + \frac{b_2}{2} + \frac{b_1}{4} + \frac{b_0}{8}\right)$$
& since $R_f = R$
$$\Delta V_o = \frac{V_{\text{REF}}}{8} = \frac{2\text{ V}}{8} = 0.25\text{ V} = \boxed {250\text{ mV}}$$
$$OR$$
At `1110` ($14_{10}$): $V_o = -2\left(1 + 0.5 + 0.25 + 0\right) = -3.50\text{ V}$
At `1101` ($13_{10}$): $V_o = -2\left(1 + 0.5 + 0 + 0.125\right) = -3.25\text{ V}$
    
Magnitude of change: $\vert{}\Delta V_o\vert{} = \vert{}-3.25 - (-3.50)\vert{} = 0.25\text{ V} = \boxed{\mathbf{250\text{ mV}}}$

> if $R_f = R/2 \implies \Delta V_o = \frac{V_{ref}}{16}$
---
