#### $\boxed \wp$
---
~ FM -- analog communication
	  - $f(t) \ = \ A_c\text{cos(....)}$
	  - instantaneous phase: $\phi(t)$
	  - instantaneous frequency: $$f_i(t) = \frac{1}{2\pi}\frac{d\phi(t)}{dt}$$
	  - peak freq. deviation:$$\Delta f = \max \vert{}f_i(t) - f_c\vert{}$$
	  - $\forall$ -- $\phi(t)$ remains as the whole $cos(\theta)$ & $f_C$ will remain as constant
	<hr style="margin: 20px 0;">
~ shannon hartley theorem
	  - additive white gaussian noise AWGN
	  - bandwidth $W$
	  - noise power $\frac{N_0}2$
	  - capacity $C$ vs $W$
	  - cap.$$C = W \log_2\left(1 + \frac{P_{\text{av}}}{N_0 W}\right)$$
	  - As $W \to 0^+$: $C \approx \frac{P_{\text{av}}}{N_0 \ln 2}$ (finite upper limit!)
	  - more, differentiating on the both side is done -- but for this que. is not needed
	
```tikz
\begin{document}
  \begin{tikzpicture}[domain=0:4.1, samples=50]
    \draw[ultra thick, ->] (0,0) -- (0,3.5) node[left, yshift=-2mm] {$C$};
    \draw[ultra thick, ->] (0,0) -- (4.5,0) node[below right] {$W$};
    \node[below left] at (0,0) {$0$};
    \draw[thick] plot (\x, {2.8 * (1 - exp(-1.1*\x))});
  \end{tikzpicture}
\end{document}
```
<hr style="margin: 20px 0;">
~ envelope detection
	- AM
	- $f_{\text{AM}}(t) = A_c[1 + \mu m(t)]\cos(2\pi f_c t)$
	- $1 + \mu m(t) > 0$
	- $\mu m(t) > -1$ 
	- meaning $m(t) > 0$ -- for all $t$ is not strictly followed
	- &
	- double side band suppressed carrier
	- $f_{\text{DSB}}(t) = A_c m(t)\cos(2\pi f_c t)$
	- $m(t) > 0$ -- gotta be this
	- $\boxed{\text{for DSB-SC -- it's true}}$
<hr style="margin: 20px 0;">
linear block codes
a valid codeword is formed by taking linear combination of the rows of the generator matrix $G$ using *modulo-2 addition* -- XOR 

```tikz
\usepackage{circuitikz}
\usetikzlibrary{matrix, positioning}
\begin{document}

\begin{circuitikz}[scale=1.2, every node/.style={font=\sffamily\large}]
    % 1. XOR Gate
    \draw (0,0) node[xor port] (myxor) {};

    % 2. Input and Output Labels
    \node[left=0.4cm of myxor.in 1] (A) {$A$};
    \node[left=0.4cm of myxor.in 2] (B) {$B$};
    \node[right=0.5cm of myxor.out] (Y) {$Y = A \oplus B$};

    % Connect labels to pins
    \draw (A) -- (myxor.in 1);
    \draw (B) -- (myxor.in 2);
    \draw (myxor.out) -- (Y);

    % 3. Truth Table (TikZ Matrix)
    \matrix (table) [
        right=1.2cm of Y,
        matrix of math nodes,
        nodes in empty cells,
        nodes={
            minimum width=1.1cm, 
            minimum height=0.75cm, 
            anchor=center
        },
        column 3/.style={nodes={minimum width=1.8cm}},
        row 1/.style={nodes={font=\sffamily\bfseries}}
    ] {
        A & B & A \oplus B \\
        0 & 0 & 0 \\
        0 & 1 & 1 \\
        1 & 0 & 1 \\
        1 & 1 & 0 \\
    };

    % 4. Table Grid Lines
    \draw[thick] (table-1-1.south west) -- (table-1-3.south east);
    \draw (table-1-1.north east) -- (table-5-1.south east);
    \draw (table-1-2.north east) -- (table-5-2.south east);
    \draw[thick] (table-1-1.north west) rectangle (table-5-3.south east);
\end{circuitikz}

\end{document}

```

$m \to$ message $\to$ take the combinations
$r \to$ row combinations
codeword $\to c = mG$ 
hamming weight $\to$ total count of 1's

| message     | row<br>combinations         | $c = mG$             | hamming <br>weight<br>$w(c)$ |
| ----------- | --------------------------- | -------------------- | :--------------------------: |
| $[1, 0, 0]$ | $r_1$                       | $[1, 0, 0, 1, 0, 1]$ |            **3**             |
| $[0, 1, 0]$ | $r_2$                       | $[0, 1, 0, 0, 1, 1]$ |            **3**             |
| $[0, 0, 1]$ | $r_3$                       | $[0, 0, 1, 1, 1, 0]$ |            **3**             |
| $[1, 1, 0]$ | $r_1 \oplus r_2$            | $[1, 1, 0, 1, 1, 0]$ |            **4**             |
| $[1, 0, 1]$ | $r_1 \oplus r_3$            | $[1, 0, 1, 0, 1, 1]$ |            **4**             |
| $[0, 1, 1]$ | $r_2 \oplus r_3$            | $[0, 1, 1, 1, 0, 1]$ |            **4**             |
| $[1, 1, 1]$ | $r_1 \oplus r_2 \oplus r_3$ | $[1, 1, 1, 0, 0, 0]$ |            **3**             |
for $r_1 \oplus r_2$ --
$$\begin{aligned} r_1 &= [1, 0, 0, 1, 0, 1] \\ \oplus\ r_2 &= [0, 1, 0, 0, 1, 1] \\ \hline &= [1, 1, 0, 1, 1, 0] \quad (\text{four } 1\text{s} \implies w = 4) \end{aligned}$$

> last column $\boxed 3$ is the smallest no.
---
>nyquist condition

conditions for ISI
intersymbol interference

sample received signal $\to$ $t = mT$
$$z(mT) = \sum_{n} b[n] x\big((m-n)T\big)$$
$$= b[m]x(0) + \sum_{n \neq m} b[n] x\big((m-n)T\big)$$
sep. the first part
$x(0) = 1$
overall sys. responce must satisfy this
$$x(kT) = \begin{cases} 1, & k = 0 \\ 0, & k \neq 0 \end{cases}$$
$$x(kT) = \delta[k]$$

$\to$ sampling $x(t)$ using an impulse train
periodic impulse train with a period $T$
$$\sum_{k=-\infty}^{\infty} \delta(t - kT)$$
multiply $x(t)$
the sampling eq'n
$$x_s(t) = x(t) \sum_{k=-\infty}^{\infty} \delta(t - kT)$$
$$= \sum_{k=-\infty}^{\infty} x(kT)\,\delta(t - kT)$$
$x(t)$ is taken inside somehow
$\delta(t - kT)$
$t = kT$
$\delta(t - t)$
$\delta(0) = 1$
$$x(kT) = \delta[k]$$
that's why
$$x_s(t) = \delta(t)$$
$\Huge\textbf{?}$
main step
take fourier transform
$$x_s(t) = x(t) \sum_k \delta(t - kT)$$
$$X_s(f) = \frac{1}{T} \sum_{m=-\infty}^{\infty} X\left(f + \frac{m}{T}\right)$$
the Fourier transform of $\delta(t)$ is $1$

equating both the sides
$$\frac{1}{T} \sum_{m=-\infty}^{\infty} X\left(f + \frac{m}{T}\right) = 1$$
$$\sum_{m=-\infty}^{\infty} X\left(f + \frac{m}{T}\right) = \boxed{T}$$
<hr style="margin: 20px 0;">
