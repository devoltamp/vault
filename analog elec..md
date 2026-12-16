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
