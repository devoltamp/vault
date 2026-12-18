#### $\boxed \wp$
---
~ ideal op-amp
	- $R_{\text{in}} \to \infty$
	- $R_{\text{out}} = 0$
	- infinite open-loop differential gain ($A_d \to \infty$)
	- zero common-mode gain ($A_{\text{cm}} = 0$)
	- $\text{CMRR} \to \infty$
<hr style="margin: 20px 0;">
~ mosfet single stage amplifier
	- common source (cs)
		- gate terminal is input $\implies R_{\text{in}} \to \infty$
		- inverting gain ($180^\circ$ phase shift)
	- common drain (cd)
		- gate terminal is input $\implies R_{\text{in}} \to \infty$
		- non inverting
	- common gate (cg)
		- source terminal is input $\implies R_{\text{in}} \approx \frac{1}{g_m}$ (finite, not infinite)
		- non inverting
	<hr style="margin: 20px 0;">
#dope
n - type from $Si$ -- phosphorus, arsenic, antimony -- "p as sb"
p - type from $Si$ -- boron, gallium -- "b ga"
<hr style="margin: 20px 0;">
bandpass filters
lower $-3\text{ dB}$ frequency $f_L = 1\text{ MHz}$
high-pass stage with -- $R, 10C$
low-pass stage with -- $2R, 0.1C$

```tikz
\usepackage{circuitikz}
\begin{document}

\begin{circuitikz}[american]
    % Op-amp
    \draw (0,0) node[op amp] (opamp) {};

    % Reference coordinates for feedback levels
    \coordinate (y1) at (0, 1.6);
    \coordinate (y2) at (0, 2.9);

    % Inverting input & input branch
    \draw (opamp.-) -- ++(-0.5, 0) coordinate (inv);
    \draw (inv) ++(-3.2, 0) node[left] {$v_s$} 
        to[R, l=$R$, o-] ++(1.6, 0) 
        to[C, l=$10C$, -*] (inv);

    % Non-inverting input & ground
    \draw (opamp.+) -- ++(-0.4, 0) -- ++(0, -0.7) node[ground] {};

    % Output branch
    \draw (opamp.out) -- ++(0.5, 0) coordinate (out) 
        to[short, *-o] ++(0.6, 0) node[right] {$v_o$};

    % Feedback loops (0.1C and 2R)
    \draw (inv) -- (inv |- y2) to[R, l=$2R$] (out |- y2) -- (out);
    \draw (inv |- y1) to[C, l=$0.1C$, *-*] (out |- y1);
\end{circuitikz}

\end{document}

```

- general formula$$f_H \ or \ f_L = \frac{1}{2\pi RC}$$
- ratio of time constants, upper freq. range $$\tau_L / \tau_H = \frac{10RC}{0.2RC} = 50 \implies \boxed {50\text{ MHz}}$$
---
>mosfet diff. amplifier

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, line width=1pt, scale=1, transform shape]
  % Transistors (M2 mirrored so its gate faces right)
  \node[nmos] (M1) at (0,0) {};
  \node[nmos, xscale=-1] (M2) at (4,0) {};
  \node at (1.0,0.3) {$M_1$};
  \node at (3.0,0.3) {$M_2$};

  % VDD rail
  \draw[line width=2pt] (-0.6,4.5) -- (4.6,4.5)
        node[midway, above] {$V_{DD}=5\,\mathrm{V}$};

  % Drain resistors
  \draw (0,4.5) to[R, l=$1\,\mathrm{k}\Omega$] (0,2.5) -- (M1.D);
  \draw (4,4.5) to[R, l_=$1\,\mathrm{k}\Omega$] (4,2.5) -- (M2.D);

  % Outputs V3, V4
  \draw (0,2.5) to[short, *-o] (-1.5,2.5) node[left] {$V_3$};
  \draw (4,2.5) to[short, *-o] (5.5,2.5) node[right] {$V_4$};

  % Gate inputs V1, V2
  \draw (M1.G) to[short, -o] ++(-1,0) node[left] {$V_1$};
  \draw (M2.G) to[short, -o] ++(1,0) node[right] {$V_2$};

  % Common source node and tail current source
  \draw (M1.S) |- (2,-1);
  \draw (M2.S) |- (2,-1);
  \draw (2,-1) to[isource, l=$2\,\mathrm{mA}$, *-] (2,-3.5) node[ground] {};
\end{circuitikz}
\end{document}
```

Ideal matched MOSFETs $M_1, M_2$ in saturation
$g_m = 5\text{ mS}$
tail current $I_{\text{SS}} = 2\text{ mA}$
$R_D = 1\text{ k}\Omega$ -- drain reg.
$V_{DD} = 5\text{ V}$.
$V_1 = 2.5 + 0.01\sin\omega t$
$V_2 = 2.5 - 0.01\sin\omega t$

the current will divide
$$I_{D1} = I_{D2} = \frac{2\text{ mA}}{2} = 1\text{ mA}$$
consider the left side only
$$V_{\text{DC}} = 5\text{ V} - (1\text{ mA})(1\text{ k}\Omega) = 4\text{ V}$$
main eq'n
$$\boxed{v_{out}(t) = V_{DC} + A_{d3} \cdot v_{in}(t)}$$
gain
$$A_{d3} = -\frac{g_m R_D}{2} = -\frac{(5\text{ mS})(1\text{ k}\Omega)}{2} = -2.5\text{ V/V}$$
differential input
$$v_{in}(t) = V_1 - V_2 = 0.02\sin\omega t$$
$$v_{ac}(t) = A_{d3} \cdot v_{in}(t) = (-2.5) \times (0.02\sin\omega t) = -0.05\sin(\omega t)\text{ V}$$
$$V_3(t) = V_{DC} + v_{ac}(t) = \boxed{4 - 0.05\sin(\omega t)\text{ V}}$$
<hr style="margin: 20px 0;">
>transistor & voltage regulation

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}[american, line width=1pt]
  \ctikzset{bipoles/length=1cm}

  % ---------- reference levels ----------
  \coordinate (yrail) at (0,6.16);
  \coordinate (yn1)   at (0,2.95);

  % ---------- transistors ----------
  \node[pnp] (Q2) at (-0.4,4.7) {};
  \node[pnp] (Q1) at (3.5,0)    {};

  \coordinate (n1) at (Q2.C |- yn1);
  \coordinate (n2) at (Q1.B -| n1);

  % ---------- 20 V rail ----------
  \draw[line width=2pt] (-0.3,6.16) -- (Q1.E |- yrail);
  \node at (1.8,6.55) {$20\,\mathrm{V}$};
  \draw (Q2.E) -- (Q2.E |- yrail);

  % ---------- Q2 (diode connected) ----------
  \draw (Q2.B) -| (-1.7,2.95) -- (n1);
  \draw (Q2.C) -- (n1);

  % ---------- zener ----------
  \draw (n2) -- ++(0,0.95) to[zD] ++(0,1.0) -- (n1);

  % ---------- R1 to ground ----------
  \draw (n2) -- ++(0,-1.6) to[R] ++(0,-1.0) -- ++(0,-1.24) node[ground] {};

  % ---------- base wire of Q1 ----------
  \draw (n2) -- (Q1.B);

  % ---------- R2 ----------
  \draw (Q1.E |- yrail) -- ++(0,-1.46) to[R] ++(0,-1.0) -- (Q1.E);

  % ---------- RL to ground ----------
  \draw (Q1.C) -- ++(0,-0.85) to[R] ++(0,-1.0) -- ++(0,-1.24) node[ground] {};

  % ---------- junction dots ----------
  \fill (n1) circle (2.2pt);
  \fill (n2) circle (2.2pt);

  % ---------- transistor labels ----------
  \node at (0.55,4.25) {$Q2$};
  \node at (4.3,0)     {$Q1$};

  % ---------- resistor labels ----------
  \node at (4.65,4.2)  {$R_2$};
  \node at (-0.8,-2.2) {$R_1$};
  \node at (4.7,-2.3)  {$R_L$};

  % ---------- V_EB2 ----------
  \node at (-1.35,5.45) {$V_{\mathrm{EB2}}$};
  \node at (-0.84,5.95) {$+$};
  \node at (-1.5,4.7)   {$-$};

  % ---------- V_Z ----------
  \node at (1.2,1.35) {$V_Z$};
  \node at (0.9,2.3)  {$+$};

  % ---------- V_EB1 ----------
  \node at (2.85,1.15) {$V_{\mathrm{EB1}}$};
  \node at (3.05,1.8)  {$+$};
  \node at (0.9,0.35)  {$-$};
  \node at (2.4,0.35)  {$-$};

  % ---------- current arrows ----------
  \draw[-latex] (-0.84,1.97) -- (-0.84,0.7);   \node at (-1.45,1.4)  {$I_Z$};
  \draw[-latex] (2.3,-0.47)  -- (0.8,-0.47);   \node at (1.56,-0.98) {$I_B$};
  \draw[-latex] (4.2,1.58)   -- (4.2,0.7);     \node at (4.8,1.67)   {$I_E$};
  \draw[-latex] (3.07,-1.98) -- (3.07,-2.9);   \node at (2.5,-2.37)  {$I_L$};

\end{circuitikz}
\end{document}
```

$\beta = 120$
$V_Z = 5\text{ V}$
$I_Z = 25\text{ mA}$
$I_L = 12\text{ mA}$
$V_{EB1} = V_{EB2} = 0.7\text{ V}$
*pnp* transistor $\to$ emitter, base, collector
$$V_{C2} = 20\text{ V} - V_{EB2} = 20 - 0.7 = 19.3\text{ V}$$
$1's$ base is connected with the $2's$ with a series zener
$$V_{B1} = V_{C2} - V_Z = 19.3 - 5 = 14.3\text{ V}$$
$$V_{E1} = V_{B1} + V_{EB1} = 14.3 + 0.7 = 15\text{ V}$$
$I_{C1} = I_L = 12\text{ mA}$ & $\beta = 120$
$I_B \to$
$$I_C = \beta \cdot I_B$$
$$I_B = \frac{I_{C1}}{\beta} = \frac{12\text{ mA}}{120} = 0.1\text{ mA}$$
$I_E \to$
$$I_E = I_{C1} + I_B = 12\text{ mA} + 0.1\text{ mA} = 12.1\text{ mA}$$
on the left side
$$I_{R1} = I_Z + I_B = 25\text{ mA} + 0.1\text{ mA} = 25.1\text{ mA}$$
$$R_1 = \frac{V_{B1}}{I_{R1}} = \frac{14.3\text{ V}}{25.1\text{ mA}} \approx 0.5697\text{ k}\Omega \approx \mathbf{0.6\text{ k}\Omega}$$
$$\boxed{R_1 \approx 0.6 \ k\Omega}$$
on the right side
the voltage across $R_2$ is $20\text{ V} - V_{E1} = 20\text{ V} - 15\text{ V} = 5\text{ V}$
& current is $I_E = 12.1 \ mA$ 
$$R_2 = \frac{20\text{ V} - V_{E1}}{I_E} = \frac{5\text{ V}}{12.1\text{ mA}} \approx 0.4132\text{ k}\Omega \approx \mathbf{0.4\text{ k}\Omega}$$
$$\boxed{R_2 \approx 0.4 \ k\Omega}$$
<hr style="margin: 20px 0;">
>ideal diode clipper

$V_I$ swept from $-M \to M$
