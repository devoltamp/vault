#### $\boxed \wp$
---
- FM -- analog communication
	  - $f(t) \ = \ A_c\text{cos(....)}$
	  - instantaneous phase: $\phi(t)$
	  - instantaneous frequency: $$f_i(t) = \frac{1}{2\pi}\frac{d\phi(t)}{dt}$$
	  - peak freq. deviation:$$\Delta f = \max \vert{}f_i(t) - f_c\vert{}$$
	  - $\forall$ -- $\phi(t)$ remains as the whole $cos(\theta)$ & $f_C$ will remain as constant
	<hr style="margin: 20px 0;">
- shannon hartley theorem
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