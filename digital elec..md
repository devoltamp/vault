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
<hr style="margin: 20px 0;">
>ML detection

#rem transmit -- $S \in \{-2, 0, 2\}$ equiprobable -- ($\frac{1}{3}$ each)
reciever  -- $Y = S + N$
- midpoint $\{-2, 0, 2\}$ is $-1$ & $1$
- $S = -2$: error occurs if $N > 1 \implies P(e \mid S=-2) = P(N > 1)$
- $S = +2$: error occurs if $N < -1 \implies P(e \mid S=+2) = P(N < -1)$
- $P(N < -1)= P(N > 1)$
- $S = 0$: error occurs if $|N| > 1 \implies P(e \mid S=0) = P(N > 1) + P(N < -1) = 2P(N > 1)$.
- total error probability$$\boxed{P_e = \frac{1}{3}\Big[P(N > 1) + 2P(N > 1) + P(N > 1)\Big] = \frac{4}{3}P(N > 1)}$$
- each component & where it occurs & at last total sum of all $*$ $\frac{1}{3}$
- ans -- $\boxed{\frac{1}{3}}$
<hr style="margin: 20px 0;">
>adc SNR & data rate

$N = 10\text{ bits}$
$f_s = 1\text{ MHz}$ -- sampling
$V_{\text{FS}} = 3.3\text{ V}$ -- full scale
sinusoid at $500\text{ kHz}$ -- input

$\to$ snr
$$\text{SNR}_{\max} = 6.02N + 1.76\text{ dB}$$
$$= 6.02(10) + 1.76 = \boxed{61.96\text{ dB}}$$
$\to$ data bit rate
$$\text{data rate} = N \times f_s = 10 \times 1\text{ Mbps} = 10\text{ Mbps}$$
note; the $f_s$ in the data bit is taken as $1$ not as $1\text{Mhz}$ 
<hr style="margin: 20px 0;">
>sequential ckt timing

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[line width=1pt, scale=0.8, transform shape]

  %% ---------- MUX 1 ----------
  \draw (0,2) -- (1,1.6) -- (1,0.4) -- (0,0) -- cycle;
  \node[right] at (0,1.5) {$1$};
  \node[right] at (0,0.5) {$0$};
  \draw (-0.8,1.5) -- (0,1.5) node[pos=0, left] {$S$};
  \draw (-0.8,0.5) -- (0,0.5) node[pos=0, left] {$P0$};
  \draw (0.5,0.2) -- (0.5,-0.6) node[below] {$SEL$};

  %% ---------- FF 1 ----------
  \draw[line width=1.6pt] (1.8,-0.6) rectangle (3.4,1.4);
  \draw (1,1) -- (1.8,1);
  \node[right] at (1.8,1) {$D$};
  \node[left]  at (3.4,1) {$Q$};
  \node[left]  at (3.4,-0.2) {$\overline{Q}$};
  \draw (2.45,-0.6) -- (2.6,-0.35) -- (2.75,-0.6);
  \draw (2.6,-0.6) -- (2.6,-1.4) node[below] {$CLK$};

  %% ---------- MUX 2 ----------
  \draw (4.4,2) -- (5.4,1.6) -- (5.4,0.4) -- (4.4,0) -- cycle;
  \node[right] at (4.4,1.5) {$1$};
  \node[right] at (4.4,0.5) {$0$};
  \draw (3.6,0.5) -- (4.4,0.5) node[pos=0, left] {$P1$};
  \draw (4.9,0.2) -- (4.9,-0.6) node[below] {$SEL$};
  % Q of FF1 into mux 2 input 1
  \draw (3.4,1) -- (3.9,1) -- (3.9,1.5) -- (4.4,1.5);

  %% ---------- FF 2 ----------
  \draw[line width=1.6pt] (6.2,-0.6) rectangle (7.8,1.4);
  \draw (5.4,1) -- (6.2,1);
  \node[right] at (6.2,1) {$D$};
  \node[left]  at (7.8,1) {$Q$};
  \node[left]  at (7.8,-0.2) {$\overline{Q}$};
  \draw (7.8,1) -- (8.2,1);
  \draw (6.85,-0.6) -- (7.0,-0.35) -- (7.15,-0.6);
  \draw (7.0,-0.6) -- (7.0,-1.4) node[below] {$CLK$};

  %% ---------- XOR ----------
  \node[xor port, scale=0.8] (X) at (9.6,-1.9) {};
  \draw (3.4,-0.2) -- (3.9,-0.2) |- (X.in 2);
  \draw (7.8,-0.2) -- (8.4,-0.2) |- (X.in 1);
  \draw (X.out) -- ++(0.5,0) node[right] {$Y$};

  %% ---------- TIMING DIAGRAM ----------
  \begin{scope}[shift={(2.5,-5)}, x=1.5cm, y=1cm]
    % CLK
    \draw (-0.5,0) -- (0,0) -- (0,0.6) -- (0.5,0.6) -- (0.5,0) -- (1,0)
          -- (1,0.6) -- (1.5,0.6) -- (1.5,0) -- (2,0) -- (2,0.6)
          -- (2.5,0.6) -- (2.5,0) -- (3,0) -- (3,0.6) -- (3.5,0.6)
          -- (3.5,0) -- (4,0);
    \node[left] at (-0.55,0.3) {$CLK$};

    % SEL
    \draw (-0.5,-1) -- (0.77,-1) -- (0.77,-0.4) -- (2.77,-0.4)
          -- (2.77,-1) -- (4,-1);
    \node[left] at (-0.55,-0.7) {$SEL$};

    % S
    \draw (-0.5,-2) -- (1.77,-2) -- (1.77,-1.4) -- (3.77,-1.4)
          -- (3.77,-2) -- (4,-2);
    \node[left] at (-0.55,-1.7) {$S$};

    % Dashed sampling lines and labels
    \foreach \x/\l in {0.5/0, 1.5/1, 2.5/2, 3.5/3} {
      \draw[dashed] (\x,0.9) -- (\x,-2.6);
      \node[below] at (\x,-2.6) {$T_{\l}$};
    }
  \end{scope}

\end{circuitikz}
\end{document}
```

mux 1 selects $P_0 = 0$ when $SEL = 0$, and $S$ when $SEL = 1$
mux 2 selects $P_1 = 1$ when $SEL = 0$, and $Q_1$ when $SEL = 1$
xor o/p -- $Y = Q_1 \oplus \overline{Q_2}$
$\boxed{0010}$

| $\Omega$ | $SEL$ | $S$ | $Q_1$ | $\bar{Q_1}$ | $Q_2$ | $\bar{Q_2}$ | $Y = Q_1 \oplus \overline{Q_2}$ |
| :------: | :---: | :-: | :---: | :---------: | :---: | :---------: | :-----------------------------: |
|  $T_0$   |  $0$  | $0$ |  $0$  |     $1$     |  $1$  |     $0$     |               $0$               |
|  $T_1$   |  $1$  | $0$ |  $0$  |     $1$     |  $1$  |     $0$     |               $0$               |
|  $T_2$   |  $1$  | $1$ |  $1$  |     $0$     |  $1$  |     $0$     |               $1$               |
|  $T_3$   |  $0$  | $1$ |  $0$  |     $1$     |  $1$  |     $0$     |               $0$               |
<hr style="margin: 20px 0;">
>max. clock freq.

```tikz
\usepackage{tikz}
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}[line width=1.2pt, >=Latex]

  % Flip-flop 1 (left)
  \draw[line width=1.8pt] (0,0) rectangle (1.6,2.2);
  \node[right] at (0.05,1.75) {D};
  \node[left]  at (1.55,1.75) {Q};
  \node[left]  at (1.55,0.45) {$\overline{\mathrm{Q}}$};
  % Clock triangle (FF1)
  \draw (0.65,0) -- (0.8,0.32) -- (0.95,0);

  % Flip-flop 2 (right)
  \draw[line width=1.8pt] (2.8,0) rectangle (4.4,2.2);
  \node[right] at (2.85,1.75) {D};
  \node[left]  at (4.35,1.75) {Q};
  \node[left]  at (4.35,0.45) {$\overline{\mathrm{Q}}$};
  % Clock triangle (FF2)
  \draw (3.45,0) -- (3.6,0.32) -- (3.75,0);

  % Q1 -> D2 connection
  \draw (1.6,1.75) -- (2.8,1.75);

  % AND gate (right)
  \draw[line width=1.8pt] (5.35,1.25) -- (5.35,2.05) -- (5.75,2.05)
    arc[start angle=90, end angle=-90, radius=0.4] -- (5.35,1.25);
  % Q2 -> AND top input
  \draw (4.4,1.75) -- (5.35,1.75);
  % X -> AND bottom input
  \draw (4.85,1.45) -- (5.35,1.45);
  \node[below left] at (5.05,1.45) {$X$};

  % Feedback loop: AND output -> top bus -> D1
  \draw (6.15,1.65) -- (6.55,1.65) -- (6.55,2.9) -- (-0.8,2.9) -- (-0.8,1.75) -- (0,1.75);

  % Clock bus & connections
  \draw (-0.8,-0.8) -- (3.6,-0.8) -- (3.6,0);
  \draw (0.8,-0.8) -- (0.8,0);
  \fill (0.8,-0.8) circle (2.5pt);
  \node[below] at (-0.35,-0.8) {$CLK$};

\end{tikzpicture}
\end{document}
```

propagation delay -- $t_{\text{pd, and}} = 1\text{ ns}$
flip flop
set up time -- $t_{\text{su}} = 2\text{ ns}$
$t_{\text{hold}} = 0\text{ ns}$
clock to $Q$ delay -- $t_{\text{cq}} = 2\text{ ns}$

time formula,
$$T_{\text{clk,min}} = t_{\text{cq}} + t_{\text{comb}} + t_{\text{su}} = 2 + 1 + 2 = 5\text{ ns}$$
$$f_{\max} = \frac{1}{T_{\text{clk,min}}} = \frac{1}{5\text{ ns}} = \boxed{200\text{ MHz}}$$
<hr style="margin: 20px 0;">
