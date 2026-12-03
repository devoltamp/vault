### ref.
---
- https://ocw.mit.edu/courses/6-061-introduction-to-electric-power-systems-spring-2011/6_061_s11_textbook.pdf
- https://web.ecs.baylor.edu/faculty/lee/ELC4340/Lecture%20note/
- https://bvm-pyq-search.higgsfield.app/
### remaining topics
---
- ideal Y-Y xmer -- [452](https://web.ecs.baylor.edu/faculty/lee/ELC4340/Lecture%20note/Chapter8_GSO5.pdf)
- single line diagrams -- 453
- 3$\phi$, three winding xmer -- 456
- seq. ckt for the $\Delta$ connected load
- ex. 10.2, 3, 4 -- 437 (kothari)
- summary of faults -- [492](https://web.ecs.baylor.edu/faculty/lee/ELC4340/Lecture%20note/Chapter9_GSO5.pdf)
- ex. ~~18.4~~, 
- ~~one, two conductor fault -- 457k~~
- mid I -- [sums](https://share.gemini.google/hMslWpKtXCOi), mid II -- [sums](https://gemini.google.com/app/35f1a56ae9f44e52)
- underground cables -- ass. 3
### papers
---
[2025](https://bvmengineering.ac.in/Exam%20papers/WINTER%202025/3EE02.PDF), [2024](https://bvmengineering.ac.in/Exam%20papers/WINTER%202024/3EE02.PDF), [2023](https://bvmengineering.ac.in/Exam%20papers/AY2023-24/WINTER%202023/3EE02.pdf), [2022](https://bvmengineering.ac.in/Exam%20papers/AY2022-23/WINTER%202022/3EE02.pdf)
### imp. formulas
---
$$\cosh(x + iy) = \cosh(x)\cos(y) + i\sinh(x)\sin(y)$$
$$\sinh(x + iy) = \sinh(x)\cos(y) + i\cosh(x)\sin(y)$$
#### 18.1.1 — Need for Symmetrical Components (Unbalanced Three-Phase Systems)

Standard power-system analysis treats a three-phase circuit as a balanced system and solves a single-phase equivalent circuit, inferring the other two phases by $\pm 120^\circ$ phase shifts. However, real power systems frequently experience **unsymmetrical conditions**, such as:

- **Unsymmetrical shunt faults:** Single line-to-ground (L-G), line-to-line (L-L), and double line-to-ground (L-L-G) faults.
    
- **Unsymmetrical series faults:** One or two open conductors/phases.
    
- **Unbalanced loads:** Unequal single-phase or phase-to-phase loads connected across the three phases.
    

During these conditions, phase currents and voltages are unequal in magnitude and/or not displaced by $120^\circ$, so simple single-phase balanced phasor rules break down. Symmetrical components provide a systematic way to decompose an unbalanced three-phase set into balanced sets that can be analyzed independently using per-phase equivalent circuits.

#### 18.1.2 — Fortescue’s Theorem & Definition of Sequence Sets

**Fortescue’s theorem (1918)** states that an unbalanced system of $n$ related phasors can be resolved into $n$ systems of balanced phasors called the **symmetrical components** of the original phasors. For a standard three-phase system ($a, b, c$), an unbalanced set of three phasors (e.g., $V_a, V_b, V_c$ or $I_a, I_b, I_c$) is resolved into **three symmetrical sets**:

1. **Positive-Sequence Set ($1$):** Three phasors of **equal magnitude**, displaced by **$120^\circ$**, having the **same phase sequence ($a\text{-}b\text{-}c$)** as the original balanced system.
    
2. **Negative-Sequence Set ($2$):** Three phasors of **equal magnitude**, displaced by **$120^\circ$**, having the **opposite phase sequence ($a\text{-}c\text{-}b$)** to the original balanced system.
    
3. **Zero-Sequence Set ($0$):** Three phasors of **equal magnitude and identical phase angle** ($0^\circ$ displacement between them).
    

#### 18.1.3 — The Operator $a$ and Phasor Relationships

To write sequence equations cleanly, we define the complex unit rotation operator $a$:

$$a = 1\angle 120^\circ = -\frac{1}{2} + j\frac{\sqrt{3}}{2} = e^{j2\pi/3}$$

Key algebraic identities of $a$ that are used repeatedly in derivations and simplifications:

- $a^2 = 1\angle 240^\circ = 1\angle -120^\circ = -\frac{1}{2} - j\frac{\sqrt{3}}{2} = e^{-j2\pi/3}$
    
- $a^3 = 1\angle 360^\circ = 1\angle 0^\circ = 1$
    
- $1 + a + a^2 = 0$
    
- $1 - a = \sqrt{3}\angle -30^\circ$ and $1 - a^2 = \sqrt{3}\angle +30^\circ$
    

Taking phase $a$ as the reference for each sequence set (using voltages as an example):

- **Positive sequence:** $V_{a1}$, $V_{b1} = a^2 V_{a1}$, $V_{c1} = a V_{a1}$
    
- **Negative sequence:** $V_{a2}$, $V_{b2} = a V_{a2}$, $V_{c2} = a^2 V_{a2}$
    
- **Zero sequence:** $V_{a0}$, $V_{b0} = V_{a0}$, $V_{c0} = V_{a0}$
    

#### 18.1.4 — Synthesis and Analysis Transformations (Phase $\leftrightarrow$ Sequence)

- **Synthesis (Sequence to Phase):** Each original phase phasor is the sum of its three sequence components:
    
    $$V_a = V_{a0} + V_{a1} + V_{a2}$$
    
    $$V_b = V_{a0} + a^2 V_{a1} + a V_{a2}$$
    
    $$V_c = V_{a0} + a V_{a1} + a^2 V_{a2}$$
    
    In matrix form, letting $\mathbf{A} = \begin{bmatrix} 1 & 1 & 1 \\ 1 & a^2 & a \\ 1 & a & a^2 \end{bmatrix}$:
    
    $$\begin{bmatrix} V_a \\ V_b \\ V_c \end{bmatrix} = \mathbf{A} \begin{bmatrix} V_{a0} \\ V_{a1} \\ V_{a2} \end{bmatrix}$$
    
- **Analysis (Phase to Sequence):** Multiplying on the left by $\mathbf{A}^{-1} = \frac{1}{3} \begin{bmatrix} 1 & 1 & 1 \\ 1 & a & a^2 \\ 1 & a^2 & a \end{bmatrix}$ isolates the phase-$a$ sequence components:
    
    $$V_{a0} = \frac{1}{3}(V_a + V_b + V_c)$$
    
    $$V_{a1} = \frac{1}{3}(V_a + a V_b + a^2 V_c)$$
    
    $$V_{a2} = \frac{1}{3}(V_a + a^2 V_b + a V_c)$$
    

#### 18.1.5 — Power in Symmetrical Components & Physical Meaning of Zero Sequence

- **Three-Phase Complex Power:** Total complex power in a three-phase circuit is $S_{3\phi} = V_a I_a^* + V_b I_b^* + V_c I_c^*$. Substituting the symmetrical component transformations and applying $1 + a + a^2 = 0$ shows that cross-sequence power terms vanish:
    
    $$S_{3\phi} = 3 V_{a0} I_{a0}^* + 3 V_{a1} I_{a1}^* + 3 V_{a2} I_{a2}^*$$
    
    Thus, total active power $P_{3\phi} = 3(P_0 + P_1 + P_2)$ and total reactive power $Q_{3\phi} = 3(Q_0 + Q_1 + Q_2)$ equal three times the sum of the per-phase sequence powers.
    
- **Physical Meaning of Zero Sequence:** Because $I_{a0} = I_{b0} = I_{c0} = \frac{1}{3}(I_a + I_b + I_c)$, the neutral current in a four-wire system is $I_n = I_a + I_b + I_c = 3I_{a0}$. Zero-sequence current requires a complete return path through the neutral or earth; if the neutral is isolated or connected through an ungrounded delta, $I_n = 0 \implies I_{a0} = 0$.
    

### Part II: Sequence Impedances of Power System Elements (18.4.1 – 18.4.3)

When a balanced network element carries a pure sequence current ($I_{a1}$, $I_{a2}$, or $I_{a0}$), the resulting voltage drop of that same sequence on phase $a$ defines its **sequence impedance**: $Z_1 = V_{a1}/I_{a1}$, $Z_2 = V_{a2}/I_{a2}$, and $Z_0 = V_{a0}/I_{a0}$.

#### 18.4.1 — Sequence Impedances of Transmission Lines

- **Positive-Sequence Impedance ($Z_1$):** Determined by the normal per-phase series resistance and inductive reactance (plus shunt capacitance/conductance in medium/long lines) for balanced $a\text{-}b\text{-}c$ currents.
    
- **Negative-Sequence Impedance ($Z_2$):** A transmission line is a passive, static element with no internal rotating reference frame or generated EMF. Reversing phase rotation does not alter its conductor geometry, self/mutual inductances, or resistance. Therefore:
    
    $$Z_2 = Z_1$$
    
- **Zero-Sequence Impedance ($Z_0$):** Zero-sequence currents in phases $a, b,$ and $c$ are all in phase with one another. Their magnetic fluxes add constructively around the conductors and return via the **earth and/or overhead ground (shield) wires**. Because the return path has higher resistance and different flux linkage geometry than a balanced phase return, **$Z_0$ is substantially larger than $Z_1$** (commonly around $2\text{ to }3.5\times Z_1$ for overhead lines, depending on conductor spacing, ground resistivity, and presence/conductivity of shield wires).
    

#### 18.4.2 — Sequence Impedances of Synchronous Machines

Unlike static lines, a synchronous machine has a rotating magnetic field synchronized with its rotor, so its impedance depends strongly on the sequence:

- **Positive-Sequence Impedance ($Z_1$):** Positive-sequence armature currents produce a stator MMF rotating at synchronous speed in the **same direction** as the rotor. Depending on the time frame of the fault/disturbance study, machine reactance is taken as synchronous ($X_d$), transient ($X_d'$), or subtransient ($X_d''$).
    
- **Negative-Sequence Impedance ($Z_2$):** Negative-sequence armature currents produce a stator MMF rotating at synchronous speed in the **opposite direction** to the rotor. Relative to the rotor, this field sweeps past the poles at **twice synchronous speed ($2f$)**. Double-frequency currents induced in damper windings, rotor body, and field circuits alter the flux distribution, so **$Z_2 \neq Z_1$** (typically $Z_2 \approx X_d''$, slightly lower than $X_d''$ in many machines).
    
- **Zero-Sequence Impedance ($Z_0$):** Because $I_{a0} = I_{b0} = I_{c0}$ are co-phasal, the three-phase stator winding produces almost no net fundamental rotating MMF across the air gap. Zero-sequence impedance mainly reflects **armature leakage reactance** (and any neutral grounding impedance if included in the machine's representation) and is generally **smaller than $Z_1$ and $Z_2$** (often a fraction of $X_d''$).
    

#### 18.4.3 — Sequence Impedances of Transformers

- **Positive and Negative Sequence ($Z_1 = Z_2$):** A three-phase transformer is a static electromagnetic device with identical leakage flux paths for $a\text{-}b\text{-}c$ and $a\text{-}c\text{-}b$phase sequences, so its positive- and negative-sequence leakage impedances are equal:
    
    $$Z_1 = Z_2$$
    
- **Zero-Sequence Impedance ($Z_0$):** Zero-sequence behavior depends on **winding connections ($\text{Y}$ or $\Delta$)**, **neutral grounding**, and **core construction** (three-legged core vs. five-legged core or bank of three single-phase units):
    
    - For zero-sequence current to flow in a primary winding, ampere-turns must balance via zero-sequence current in the secondary winding or circulating zero-sequence current in a **closed $\Delta$ winding**.
        
    - If a star ($\text{Y}$) neutral is **ungrounded**, zero-sequence current cannot enter that star winding (open circuit to zero sequence).
        
    - If a star ($\text{Y}$) neutral is **grounded through an impedance $Z_n$**, the impedance reflected in the per-phase zero-sequence equivalent circuit is **$Z_0 + 3Z_n$** (because all three phases contribute $I_{a0}$ into the single neutral impedance, giving a voltage drop $3I_{a0}Z_n$ and an effective per-phase impedance of $3Z_n$).
        

### Part III: Sequence Networks & Transformer Phase Shifts (18.6.1 – 18.6.2)

#### 18.6.1 — Construction and Interconnection of Sequence Networks

For a balanced three-phase network, the positive-, negative-, and zero-sequence circuits are **decoupled** (independent) everywhere except at the point of an unsymmetrical fault or unbalance. Each sequence is represented by its own **per-phase sequence network** drawn from a common reference bus (the ground/neutral reference):

1. **Positive-Sequence Network:**
    
    - Contains internal generated EMFs of synchronous machines (represented as constant voltage sources behind their positive-sequence reactances) and all positive-sequence impedances ($Z_1$) of lines, transformers, and loads.
        
2. **Negative-Sequence Network:**
    
    - Contains **no internal voltage sources** (synchronous generators are designed to generate balanced positive-sequence EMFs). Consists solely of negative-sequence impedances ($Z_2$) connected to the reference bus.
        
3. **Zero-Sequence Network:**
    
    - Contains **no internal voltage sources**. Consists of zero-sequence impedances ($Z_0$) and switches/paths determined by winding connections and neutral earthing:
        
        - A grounded neutral connects the zero-sequence path to the reference bus (through $3Z_n$ if impedance-grounded, or directly if solidly grounded).
            
        - An ungrounded neutral leaves the zero-sequence path open to ground.
            
        - A delta ($\Delta$) connection provides a closed path for circulating zero-sequence currents internally, while blocking zero-sequence currents from exiting into connected line terminals.
            

At the **fault location**, the three sequence networks are **interconnected in series, parallel, or a combination thereof** according to the boundary conditions of the specific unsymmetrical fault (L-G, L-L, or L-L-G).

#### 18.6.2 — Phase Shift in $\text{Y}-\Delta$ and $\Delta-\text{Y}$ Transformers

In a three-phase $\text{Y}-\Delta$ or $\Delta-\text{Y}$ transformer bank, line-to-line (and/or phase) voltages and currents on the high-voltage (HV) and low-voltage (LV) sides are **phase-shifted** relative to one another—typically by **$30^\circ$** (or $-30^\circ$ / $150^\circ$, depending on the standard/vector group convention).

How this phase shift affects symmetrical components:

- **Positive-Sequence Shift ($+\theta$ or $-\theta$):** If phasors on one side lag/lead the other side by an angle $\theta$ (e.g., $30^\circ$), the **positive-sequence components** shift by that **same angle $\theta$** ($V_{a1,\text{HV}}$ vs. $V_{a1,\text{LV}}$ differ by $\theta$).
    
- **Negative-Sequence Shift ($-\theta$ or $+\theta$):** Because negative sequence has reverse phase rotation ($a\text{-}c\text{-}b$), a shift of $+\theta$ on the positive sequence corresponds to a shift of **$-\theta$** on the negative sequence.
    
- **Zero-Sequence Behavior:** Zero-sequence phasors in all three phases already share the same angle, so a uniform $30^\circ$ rotation shifts all three zero-sequence phasors together without changing their relative phase alignment; transfer of zero-sequence current across the transformer is governed by connection paths rather than phase displacement.
    

In per-unit fault and sequence network studies involving $\text{Y}-\Delta$ transformers, accounting for this $\pm 30^\circ$ shift ensures that sequence currents and voltages transformed back to physical phases ($a, b, c$) on both sides of the transformer have the right phase angles.

---
seq. n/w of 
- xmer
- syncronous machines
- transmission lines
#### 19.3 — Comparison of Single Line to Ground and 3-Phase Fault Current
The derivation assumes pure reactances ($X_1, X_2, X_0$) with zero fault impedance ($Z_f = 0$):

- **Three-phase fault current** (Eq. 19.6):
    
    $$I_a = \frac{E}{j X_1}$$
    
- **Single line-to-ground (L-G) fault current** (Eq. 19.7):
    
    $$I_a = \frac{3E}{j(X_1 + X_2 + X_0)}$$
    
    (Note: In an L-G fault, the positive-, negative-, and zero-sequence networks connect in series, so $I_{a1} = I_{a2} = I_{a0} = \frac{E}{j(X_1 + X_2 + X_0)}$ and total fault current is $I_f = 3I_{a0}$)
    

### Three Practical Cases

#### (a) Fault at Generator Terminals — Solidly Grounded Neutral

- For a generator, typically $X_0 \ll X_1$ and $X_1 \approx X_2$ (exact in subtransient analysis).
    
- Substituting these into Eqs. (19.6) and (19.7): if $X_1 = X_2$ and $X_0$ is small compared to $X_1$, the denominator $j(2X_1 + X_0)$ is less than $3 \cdot jX_1$, making the L-G current larger than the 3-phase fault current.
    
- **Takeaway:** At the terminals of a **solidly grounded** generator, an **L-G fault is more severe** than a 3-phase fault.
    

#### (b) Fault at Generator Terminals — Neutral Grounded Through Reactance $X_n$

- Neutral grounding does **not** change the 3-phase fault current (since balanced 3-phase currents have no zero-sequence component and no neutral current).
    
- For an L-G fault, neutral reactance $X_n$ adds **$3X_n$** to the zero-sequence path in the denominator (Eq. 19.8):
    
    $$I_a = \frac{3E}{j(X_1 + X_2 + X_0 + 3X_n)}$$
    
- **Severity threshold** (assuming $X_1 = X_2$): Equating $\frac{E}{jX_1} = \frac{3E}{j(2X_1 + X_0 + 3X_n)}$ gives $2X_1 + X_0 + 3X_n = 3X_1 \implies 3X_n = X_1 - X_0$:
    
    - If $X_n = \frac{1}{3}(X_1 - X_0)$: **L-G and 3-phase fault currents are equal**.
        
    - If $X_n < \frac{1}{3}(X_1 - X_0)$: **L-G fault is more severe** than a 3-phase fault.
        
    - If $X_n > \frac{1}{3}(X_1 - X_0)$: **3-phase fault is more severe** than an L-G fault.
        
- Because of the **$3X_n$** factor, even a modest grounding reactance $X_n$ quickly reduces L-G current below the 3-phase fault level.
    

#### (c) Fault on a Transmission Line (Away from Generator Terminals)

- For a transmission line, zero-sequence reactance is much larger than positive-sequence reactance ($X_0 \gg X_1$).
    
- That large $X_0$ makes the L-G fault denominator large and reduces the L-G fault current.
    
- **Takeaway:** For a fault on a transmission line sufficiently far from the generator terminals, the **3-phase fault current is greater** than the single line-to-ground fault current.

### ex. 18.4
| **Component**         | **MVA Rating** | **Voltage Rating** | **Positive (X1​)** | **Negative (X2​)** | **Zero (X0​)** |
| --------------------- | -------------- | ------------------ | ------------------ | ------------------ | -------------- |
| **Generator $G_1$**   | 100            | 11 kV              | $j0.25$            | $j0.25$            | $j0.05$        |
| **Generator $G_2$**   | 100            | 11 kV              | $j0.2$             | $j0.2$             | $j0.05$        |
| **Transformer $T_1$** | 100            | 11 / 220 kV        | $j0.06$            | $j0.06$            | $j0.06$        |
| **Transformer $T_2$** | 100            | 11 / 220 kV        | $j0.07$            | $j0.07$            | $j0.07$        |
| **Line 1**            | 100            | 220 kV             | $j0.1$             | $j0.1$             | $j0.3$         |
| **Line 2**            | 100            | 220 kV             | $j0.1$             | $j0.1$             | $j0.3$         |
- **Positive Sequence Network:**
	Includes all component positive sequence reactances ($X_1$) connected in series/parallel according to the single-line diagram, **with** internal EMF voltage sources ($E_{g1}$ and $E_{g2}$) connected to the reference bus.
    
- **Negative Sequence Network:** 
	Since $X_1 = X_2$ for every element in the table, the impedance layout is identical to the positive sequence network. The only difference is that **generated voltage sources are omitted** (shorted to the reference bus), because synchronous generators only produce balanced positive-sequence voltages.
	
- Zero Sequence Network Rules (The Tricky Part)

	Zero-sequence currents are in-phase across all three phases ($I_{a0} = I_{b0} = I_{c0}$), meaning they require a physical return path to ground and depend heavily on winding connections (shown in the small diagrams below the single-line diagram in **Fig. 18.14**):

	1. **Generator $G_1$ & Transformer $T_1$ (Left Side):**
	    
	    - **$G_1$** is **solidly grounded** ($\text{Y}_g$). Its zero-sequence reactance ($j0.05$) connects directly to the reference bus.
	        
	    - **$T_1$** is connected in **Delta ($\Delta$) on the LT side (Bus 1)** and **Solidly Grounded Star ($\text{Y}_g$) on the HT side (Bus 2)**.
	        
	    - **Rule:** A $\Delta$ winding blocks zero-sequence current from passing into the LT side (creating an open circuit between Bus 1 and $T_1$), while providing a circulating path that grounds the zero-sequence network on the HT ($\text{Y}_g$) side. So, $T_1$'s reactance ($j0.06$) connects from Bus 2 directly to the reference bus.
        
	2. **Transmission Lines (Line 1 & Line 2):**
	    
	    - Both lines connect Bus 2 and Bus 3 in parallel, each with $X_0 = j0.3\text{ pu}$.
        
	3. **Transformer $T_2$ & Generator $G_2$ (Right Side):**
	    
	    - **$T_2$** is **Solidly Grounded Star ($\text{Y}_g$) on both sides**. Because both neutrals are grounded, zero-sequence current can flow straight through $T_2$ ($j0.07$) between Bus 3 and Bus 4.
	        
	    - **$G_2$** is grounded through a **neutral reactance $X_n = j0.03\text{ pu}$**.
	        
	    - **Rule:** Because all three phase zero-sequence currents ($3I_{a0}$) flow together through the neutral impedance $X_n$, the voltage drop is $3I_{a0}X_n$. In the per-phase zero-sequence network, this appears as **$3X_n$**:
	        
	        $$3 \times j0.03 = j0.09\text{ pu}$$
	        
	    - Therefore, the total zero-sequence branch impedance for $G_2$ to the reference bus is:
	        
	        $$X_{g2,0} + 3X_n = j0.05 + j0.09 = j0.14\text{ pu}$$
### examples;
### (i) GMR of a 7-Strand Conductor

**Problem Statement:** A stranded conductor is having 7 identical strands of radius $r$. Find the geometric mean radius (GMR) and the ratio of GMR to overall conductor radius.

#### 1. Geometric Mean Radius ($\text{GMR}$ or $D_s$)

For a composite conductor with $N = 7$ identical strands, the self-GMD ($\text{GMR}$) is the $49^{\text{th}}$ root of the product of all $7 \times 7 = 49$ distances between strands:

$$D_s = \left[ \prod_{i=1}^{7} \prod_{j=1}^{7} D_{ij} \right]^{\frac{1}{49}}$$

Let the central strand be **1**, and the six surrounding outer strands be **2, 3, 4, 5, 6, 7**.

- **Self-distance of each strand ($D_{ii}$):**
    
    $$D_{11} = D_{22} = \dots = D_{77} = r' = r e^{-1/4} = 0.7788\,r$$
    
    _(There are 7 such terms)_
    
- **Distances from the center strand (1) to the 6 outer strands:**
    
    $$D_{12} = D_{13} = D_{14} = D_{15} = D_{16} = D_{17} = 2r$$
    
    _(There are 6 such terms)_
    
- **Distances from any outer strand (say, strand 2) to all other strands:**
    
    - To self ($D_{22}$): $r'$ (1 term)
        
    - To center strand ($D_{21}$): $2r$ (1 term)
        
    - To two adjacent outer strands ($D_{23}, D_{27}$): $2r$ (2 terms)
        
    - To two alternate outer strands ($D_{24}, D_{26}$): $2 \times (2r \cos 30^\circ) = 2\sqrt{3}\,r$ (2 terms)
        
    - To the diametrically opposite outer strand ($D_{25}$): $4r$ (1 term)
        
    
    Since all 6 outer strands are symmetrically placed, the product for each outer strand is identical.
    

**Combining all 49 terms:**

$$D_s = \left[ \underbrace{(r')}_{\text{center}} \times \underbrace{(2r)^6}_{\text{center to outer}} \times \left\{ \underbrace{r' \times (2r) \times (2r)^2 \times (2\sqrt{3}\,r)^2 \times (4r)}_{\text{for one outer strand}} \right\}^6 \right]^{\frac{1}{49}}$$

Substitute $r' = 0.7788\,r$:

$$D_s = \left[ (0.7788\,r)^7 \times (2r)^{24} \times (2\sqrt{3}\,r)^{12} \times (4r)^6 \right]^{\frac{1}{49}}$$

Simplify the constants:

- $(0.7788)^7 \approx 0.17378$
    
- $2^{24} = 16,777,216$
    
- $(2\sqrt{3})^{12} = 12^6 = 2,985,984$
    
- $4^6 = 4,096$
    

$$D_s = r \times \left[ 0.17378 \times 16,777,216 \times 2,985,984 \times 4,096 \right]^{\frac{1}{49}}$$

$$D_s = r \times \left[ 3.5656 \times 10^{16} \right]^{\frac{1}{49}} \approx 2.177\,r$$

#### 2. Ratio of GMR to Overall Conductor Radius ($R$)

The overall radius of a 7-strand conductor is:

$$R = 3r$$

Therefore, the required ratio is:

$$\frac{\text{GMR}}{R} = \frac{2.177\,r}{3r} = \mathbf{0.7257}$$
### (ii) Capacitance and Charging Current of a 3-Phase Overhead Line

**Given Data:**

- Line-to-line voltage, $V_L = 132\text{ kV} = 132 \times 10^3\text{ V}$
    
- Frequency, $f = 50\text{ Hz}$
    
- Effective diameter of conductor, $d = 39.8\text{ mm} \implies \text{Radius } r = \frac{39.8}{2} = 19.9\text{ mm} = 0.0199\text{ m}$
    
- Equilateral spacing, $D = 8\text{ m}$
    

_(Note: Equivalent copper area and resistivity are extraneous data not required for capacitance and charging current calculations)._

#### (i) Capacitance of the Line (Line-to-Neutral)

$$C_n = \frac{2\pi \varepsilon_0}{\ln\left(\frac{D}{r}\right)}\text{ F/m}$$

Where $\varepsilon_0 = 8.854 \times 10^{-12}\text{ F/m}$:

$$C_n = \frac{2\pi \times 8.854 \times 10^{-12}}{\ln\left(\frac{8}{0.0199}\right)} = \frac{5.563 \times 10^{-11}}{\ln(402.01)}$$

$$C_n = \frac{5.563 \times 10^{-11}}{5.9965} = 9.277 \times 10^{-12}\text{ F/m} = \mathbf{9.277 \times 10^{-3}\ \mu\text{F/km}}\text{ (or } \mathbf{9.277\text{ nF/km}}\text{)}$$

#### (ii) Line Charging Current and Charging MVA (per km)

- **Phase Voltage ($V_{ph}$):**
    
    $$V_{ph} = \frac{V_L}{\sqrt{3}} = \frac{132 \times 10^3}{\sqrt{3}} = 76,210.24\text{ V}$$
    
- **Capacitive Susceptance per km ($B_c$):**
    
    $$B_c = 2\pi f C_n = 2\pi (50) (9.277 \times 10^{-9}) = 2.9145 \times 10^{-6}\text{ S/km}$$
    
- **Line Charging Current per km ($I_c$):**
    
    $$I_c = V_{ph} \cdot B_c = 76,210.24 \times 2.9145 \times 10^{-6} = \mathbf{0.2221\text{ A/km}}$$
    
- **Three-Phase Charging MVA per km ($Q_c$):**
    
    $$Q_c = \sqrt{3} V_L I_c = \sqrt{3} \times (132 \times 10^3) \times 0.2221 = 50,780\text{ VAR/km} = \mathbf{0.0508\text{ MVA/km}}\text{ (or } \mathbf{50.78\text{ kVAR/km}}\text{)}$$
### (iii) Nominal-T Method for a Medium Transmission Line

**Given Data:**

- Length, $l = 200\text{ km}$
    
- Total series resistance, $R = 48.7\ \Omega/\text{ph}$
    
- Total inductive reactance, $X_L = 80.20\ \Omega/\text{ph}$
    
- Series impedance, $Z = 48.7 + j80.20\ \Omega/\text{ph} = 93.83 \angle 58.73^\circ\ \Omega$
    
- Shunt capacitance, $C = 8.42\text{ nF/km} \times 200\text{ km} = 1.684\ \mu\text{F/ph}$
    
- Assuming standard frequency $f = 50\text{ Hz}$:
    
    $$Y = j\omega C = j(2\pi \times 50 \times 1.684 \times 10^{-6}) = j5.2904 \times 10^{-4}\text{ S}$$
    
- Receiving-end load, $P_R = 13.5\text{ MW}$ at $\cos\phi_R = 0.9\text{ lagging}$ ($\phi_R = -25.84^\circ$)
    
- Receiving-end line voltage, $V_{RL} = 88\text{ kV}$
    

#### Step 1: Receiving-End Phase Quantities

- **Receiving-end phase voltage ($V_R$):**
    
    $$V_R = \frac{88 \times 10^3}{\sqrt{3}} = 50,806.8\text{ V} = 50.807 \angle 0^\circ\text{ kV}$$
    
- **Receiving-end current ($I_R$):**
    
    $$\vert{}I_R\vert{} = \frac{P_R}{\sqrt{3} V_{RL} \cos\phi_R} = \frac{13.5 \times 10^6}{\sqrt{3} \times 88 \times 10^3 \times 0.9} = 98.41\text{ A}$$
    
    $$I_R = 98.41 \angle -25.84^\circ\text{ A} = 88.57 - j42.90\text{ A}$$
    

#### Step 2: Nominal-T Circuit Calculations

In the Nominal-T model, the series impedance is split into two equal halves ($\frac{Z}{2}$) on either side of the shunt admittance ($Y$):

$$\frac{Z}{2} = 24.35 + j40.10\ \Omega$$

1. **Voltage across the shunt branch ($V_1$):**
    
    $$V_1 = V_R + I_R \left(\frac{Z}{2}\right)$$
    
    $$I_R \left(\frac{Z}{2}\right) = (88.57 - j42.90)(24.35 + j40.10) = (2156.68 + 1720.29) + j(3551.66 - 1044.62) = 3876.97 + j2507.04\text{ V}$$
    
    $$V_1 = 50,806.8 + (3876.97 + j2507.04) = 54,683.77 + j2507.04\text{ V} = 54,741.2 \angle 2.63^\circ\text{ V}$$
    
2. **Charging current through shunt admittance ($I_C$):**
    
    $$I_C = Y \cdot V_1 = (j5.2904 \times 10^{-4})(54,683.77 + j2507.04) = -1.33 + j28.93\text{ A}$$
    
3. **Sending-End Current ($I_S$):**
    
    $$I_S = I_R + I_C = (88.57 - j42.90) + (-1.33 + j28.93) = 87.24 - j13.97\text{ A}$$
    
    $$I_S = \mathbf{88.35 \angle -9.09^\circ\text{ A}}$$
    
4. **Sending-End Voltage ($V_S$):**
    
    $$V_S = V_1 + I_S \left(\frac{Z}{2}\right)$$
    
    $$I_S \left(\frac{Z}{2}\right) = (87.24 - j13.97)(24.35 + j40.10) = (2124.29 + 560.20) + j(3498.32 - 340.17) = 2684.49 + j3158.15\text{ V}$$
    
    $$V_S = (54,683.77 + j2507.04) + (2684.49 + j3158.15) = 57,368.26 + j5665.19\text{ V}$$
    
    $$V_S = \mathbf{57,647.3 \angle 5.64^\circ\text{ V}}\text{ (or } \mathbf{57.65\text{ kV/ph}}\text{)}$$
    
    - **Sending-End Line Voltage:**
        
        $$V_{SL} = \sqrt{3} \times 57.647\text{ kV} = \mathbf{99.85\text{ kV}}$$
        

#### Step 3: Voltage Regulation and Power Angle

- **No-Load Receiving-End Voltage ($V_{R0}$):**
    
    $$V_{R0} = \frac{V_S}{A}, \quad \text{where } A = 1 + \frac{YZ}{2} = 1 + (j5.2904 \times 10^{-4})(24.35 + j40.10) = 0.9788 + j0.0129 = 0.9789 \angle 0.75^\circ$$
    
    $$\vert{}V_{R0}\vert{} = \frac{57,647.3}{0.9789} = 58,889.9\text{ V}$$
    
- **Percentage Voltage Regulation:**
    
    $$\%\text{ Regulation} = \frac{\vert{}V_{R0}\vert{} - \vert{}V_R\vert{}}{\vert{}V_R\vert{}} \times 100 = \frac{58,889.9 - 50,806.8}{50,806.8} \times 100 = \mathbf{15.91\%}$$
    
- **Sending-End Power Factor Angle ($\phi_S$) and Torque/Power Angle ($\delta$):**
    
    - **Power factor angle at sending end ($\phi_S$):**
        
        $$\phi_S = \theta_{V_S} - \theta_{I_S} = 5.64^\circ - (-9.09^\circ) = \mathbf{14.73^\circ\text{ (lagging)}}$$
        
        _(Sending-end power factor $= \cos(14.73^\circ) = 0.967\text{ lagging}$)_
        
    - **Power/Torque angle ($\delta$):**
        
        $$\delta = \theta_{V_S} - \theta_{V_R} = 5.64^\circ - 0^\circ = \mathbf{5.64^\circ}$$
### (iii) OR — Long Transmission Line Parameters ($Z_c, \gamma, \alpha, A, B, C$)

**Given Data:**

- Length, $l = 200\text{ km}$
    
- Total series impedance, $Z = 14.1 + j51.48\ \Omega = 53.376 \angle 74.68^\circ\ \Omega$
    
- Total shunt admittance, $Y = 0 + j1.194 \times 10^{-3}\text{ S} = 1.194 \times 10^{-3} \angle 90^\circ\text{ S}$
    

#### 1. Characteristic Impedance ($Z_c$)

$$Z_c = \sqrt{\frac{Z}{Y}} = \sqrt{\frac{53.376 \angle 74.68^\circ}{1.194 \times 10^{-3} \angle 90^\circ}} = \sqrt{44,703.5 \angle -15.32^\circ}$$

$$Z_c = \mathbf{211.43 \angle -7.66^\circ\ \Omega}\text{ (or } \mathbf{209.54 - j28.18\ \Omega}\text{)}$$

#### 2. Propagation Constant ($\gamma$) and Attenuation Constant ($\alpha$)

First, calculate the total hyperbolic angle $\gamma l$:

$$\gamma l = \sqrt{Z \cdot Y} = \sqrt{(53.376 \angle 74.68^\circ)(1.194 \times 10^{-3} \angle 90^\circ)} = \sqrt{0.06373 \angle 164.68^\circ}$$

$$\gamma l = 0.25245 \angle 82.34^\circ = 0.03365 + j0.2502\text{ rad}$$

Divide by line length $l = 200\text{ km}$ to get the propagation constant per km:

$$\gamma = \frac{\gamma l}{200} = \frac{0.03365 + j0.2502}{200} = \mathbf{1.683 \times 10^{-4} + j1.251 \times 10^{-3}\text{ km}^{-1}}\text{ (or } \mathbf{1.262 \times 10^{-3} \angle 82.34^\circ\text{ km}^{-1}}\text{)}$$

- **Attenuation Constant ($\alpha$):** Real part of $\gamma$
    
    $$\alpha = \mathbf{1.683 \times 10^{-4}\text{ Np/km}}$$
    
- _(Phase Constant $\beta = 1.251 \times 10^{-3}\text{ rad/km}$)_
    

#### 3. Generalized ABCD Constants

Using the exact long-line equations with $\gamma l = 0.03365 + j0.2502$:

- **Constant $A$ ($A = \cosh(\gamma l)$):**
    
    $$\cosh(\alpha l + j\beta l) = \cosh(\alpha l)\cos(\beta l) + j\sinh(\alpha l)\sin(\beta l)$$
    
    - $\cosh(0.03365) \approx 1.00057$, $\quad \sinh(0.03365) \approx 0.03366$
        
    - $\cos(0.2502\text{ rad}) \approx 0.96886$, $\quad \sin(0.2502\text{ rad}) \approx 0.24760$
        
    
    $$A = (1.00057)(0.96886) + j(0.03366)(0.24760) = \mathbf{0.9694 + j0.00833} = \mathbf{0.9694 \angle 0.49^\circ}$$
    
- **Constant $B$ ($B = Z_c \sinh(\gamma l)$):**
    
    $$\sinh(\gamma l) = \sinh(\alpha l)\cos(\beta l) + j\cosh(\alpha l)\sin(\beta l)$$
    
    $$\sinh(\gamma l) = (0.03366)(0.96886) + j(1.00057)(0.24760) = 0.03261 + j0.24774 = 0.24988 \angle 82.50^\circ$$
    
    $$B = (211.43 \angle -7.66^\circ)(0.24988 \angle 82.50^\circ) = \mathbf{52.83 \angle 74.84^\circ\ \Omega}\text{ (or } \mathbf{13.81 + j50.99\ \Omega}\text{)}$$
    
- **Constant $C$ ($C = \frac{1}{Z_c} \sinh(\gamma l)$):**
    
    $$C = \frac{0.24988 \angle 82.50^\circ}{211.43 \angle -7.66^\circ} = \mathbf{1.182 \times 10^{-3} \angle 90.16^\circ\text{ S}}\text{ (or } \mathbf{-3.30 \times 10^{-6} + j1.182 \times 10^{-3}\text{ S}}\text{)}$$

### (i): Per-Unit (p.u.) Reactance Diagram

#### 1. Given Data & Base Selection

- **Chosen Base Power ($S_{B,\text{new}}$):** $100\text{ MVA}$
    
- **Generator ($G$):** $40\text{ MVA}$, $25\text{ kV}$, $X'' = 20\% = 0.20\text{ p.u.}$
    
- **Y-Y Transformer ($T_1$):** $40\text{ MVA}$, $33/220\text{ kV}$, $X = 15\% = 0.15\text{ p.u.}$
    
- **Transmission Line:** $220\text{ kV}$ line with impedance $Z_{\text{actual}} = j50\ \Omega$ _(Note: For a reactance diagram, the $50\ \Omega$ impedance is treated as inductive reactance $j50\ \Omega$)_
    
- **Y-$\Delta$ Transformer ($T_2$):** $30\text{ MVA}$, $11/220\text{ kV}$, $X = 15\% = 0.15\text{ p.u.}$ (Rated as $220\text{ kV}$ on the HV line side and $11\text{ kV}$ on the LV motor side)
    
- **Synchronous Motor ($M$):** $40\text{ MVA}$, $11\text{ kV}$, $X'' = 30\% = 0.30\text{ p.u.}$
    

#### 2. Base Voltage ($V_B$) Determination by Zone

The transformers divide the network into three voltage zones. We select the transmission line voltage as our reference base voltage:

- **Zone 2 (Transmission Line):**
    
    $$V_{B2} = 220\text{ kV}$$
    
- **Zone 1 (Generator Side):** Using the $33/220\text{ kV}$ transformer ratio:
    
    $$V_{B1} = 220 \times \left(\frac{33}{220}\right) = 33\text{ kV}$$
    
- **Zone 3 (Motor Side):** Using the $220/11\text{ kV}$ transformer ratio:
    
    $$V_{B3} = 220 \times \left(\frac{11}{220}\right) = 11\text{ kV}$$
    

#### 3. Per-Unit Reactance Calculations

Using the base-change formula:

$$X_{\text{p.u., new}} = X_{\text{p.u., old}} \times \left(\frac{S_{B,\text{new}}}{S_{B,\text{old}}}\right) \times \left(\frac{V_{B,\text{old}}}{V_{B,\text{new}}}\right)^2$$

1. **Generator ($G$):**
    
    $$X''_{G,\text{p.u.}} = 0.20 \times \left(\frac{100}{40}\right) \times \left(\frac{25}{33}\right)^2 = 0.20 \times 2.5 \times 0.5739 = j0.287\text{ p.u.}$$
    
2. **Y-Y Transformer ($T_1$):**
    
    $$X_{T1,\text{p.u.}} = 0.15 \times \left(\frac{100}{40}\right) \times \left(\frac{220}{220}\right)^2 = 0.15 \times 2.5 \times 1 = j0.375\text{ p.u.}$$
    
3. **Transmission Line:**
    
    $$Z_{B2} = \frac{(V_{B2})^2}{S_{B,\text{new}}} = \frac{220^2}{100} = 484\ \Omega$$
    
    $$X_{\text{line, p.u.}} = \frac{j50}{484} = j0.1033\text{ p.u.}$$
    
4. **Y-$\Delta$ Transformer ($T_2$):**
    
    $$X_{T2,\text{p.u.}} = 0.15 \times \left(\frac{100}{30}\right) \times \left(\frac{220}{220}\right)^2 = 0.15 \times 3.333 \times 1 = j0.50\text{ p.u.}$$
    
5. **Synchronous Motor ($M$):**
    
    $$X''_{M,\text{p.u.}} = 0.30 \times \left(\frac{100}{40}\right) \times \left(\frac{11}{11}\right)^2 = 0.30 \times 2.5 \times 1 = j0.75\text{ p.u.}$$
    

#### 4. Per-Unit Reactance Diagram

All reactances are connected in series between the internal EMF of the generator ($E''_g$) and the internal EMF of the motor ($E''_m$), tied to a common reference (ground) bus:

```c
j0.287       j0.375       j0.1033       j0.50        j0.75
   o------[ XG ]-------[ XT1 ]------[ Xline ]-----[ XT2 ]------[ XM ]------o
   |                                                                        |
  (Eg)                                                                     (Em)
   |                                                                        |
  === (Reference Bus / Ground) ============================================0
```
### (ii): Symmetrical Fault Analysis at Point P

#### 1. Given Data & Base Selection

- **Chosen Base Power ($S_B$):** $100\text{ MVA}$ (as written on the question paper)
    
- **Generator $G_1$:** $10\text{ MVA}$, $11\text{ kV}$, $X''_1 = 15\% = 0.15\text{ p.u.}$
    
- **Generator $G_2$:** $10\text{ MVA}$, $11\text{ kV}$, $X''_2 = 12.5\% = 0.125\text{ p.u.}$
    
- **Transformer $T_1$:** $10\text{ MVA}$, $11/33\text{ kV}$, $X_{T1} = 10\% = 0.10\text{ p.u.}$
    
- **Overhead Line:** Length $= 30\text{ km}$, $z = (0.27 + j0.36)\ \Omega/\text{km}$
    
- **Transformer $T_2$:** $2.5\text{ MVA}$, $33/6.6\text{ kV}$, $X_{T2} = 8\% = 0.08\text{ p.u.}$
    
- **Underground Cable:** Length $= 3\text{ km}$, $z = (0.135 + j0.08)\ \Omega/\text{km}$
    

(Note on text discrepancy: The text mentions "voltage at the 3.3 kV bus", whereas the single-line diagram explicitly labels the secondary side of $T_2$ as **6.6 kV**. We follow the diagram's **6.6 kV** rating for consistent voltage transformations).

#### 2. Base Voltages & Base Impedances by Zone

1. **Zone 1 (Generators $G_1, G_2$):**
    
    $$V_{B1} = 11\text{ kV}$$
    
2. **Zone 2 (Overhead Line):**
    
    $$V_{B2} = 33\text{ kV}, \quad Z_{B2} = \frac{33^2}{100} = 10.89\ \Omega$$
    
3. **Zone 3 (Cable & Fault Point P):**
    
    $$V_{B3} = 6.6\text{ kV}, \quad Z_{B3} = \frac{6.6^2}{100} = 0.4356\ \Omega$$
    

#### 3. Per-Unit Impedances of All Components

- **Generator $G_1$:**
    
    $$Z_{G1} = j0.15 \times \left(\frac{100}{10}\right) = j1.50\text{ p.u.}$$
    
- **Generator $G_2$:**
    
    $$Z_{G2} = j0.125 \times \left(\frac{100}{10}\right) = j1.25\text{ p.u.}$$
    
- **Transformer $T_1$:**
    
    $$Z_{T1} = j0.10 \times \left(\frac{100}{10}\right) = j1.00\text{ p.u.}$$
    
- **Overhead Line ($30\text{ km}$):**
    
    $$Z_{\text{line, actual}} = 30 \times (0.27 + j0.36) = (8.1 + j10.8)\ \Omega$$
    
    $$Z_{\text{line, p.u.}} = \frac{8.1 + j10.8}{10.89} = (0.7438 + j0.9917)\text{ p.u.}$$
    
- **Transformer $T_2$:**
    
    $$Z_{T2} = j0.08 \times \left(\frac{100}{2.5}\right) = j3.20\text{ p.u.}$$
    
- **Cable ($3\text{ km}$):**
    
    $$Z_{\text{cable, actual}} = 3 \times (0.135 + j0.08) = (0.405 + j0.24)\ \Omega$$
    
    $$Z_{\text{cable, p.u.}} = \frac{0.405 + j0.24}{0.4356} = (0.9298 + j0.5510)\text{ p.u.}$$
    

#### 4. Network Reduction & Total Fault Impedance ($Z_{\text{th}}$)

1. **Parallel Combination of $G_1$ and $G_2$:**
    
    $$Z_{G,\text{eq}} = \frac{Z_{G1} \times Z_{G2}}{Z_{G1} + Z_{G2}} = \frac{(j1.50)(j1.25)}{j1.50 + j1.25} = \frac{-1.875}{j2.75} = j0.6818\text{ p.u.}$$
    
2. **Total Series Impedance up to Fault Point P ($Z_{\text{th}}$):**
    
    $$Z_{\text{th}} = Z_{G,\text{eq}} + Z_{T1} + Z_{\text{line, p.u.}} + Z_{T2} + Z_{\text{cable, p.u.}}$$
    
    $$Z_{\text{th}} = j0.6818 + j1.00 + (0.7438 + j0.9917) + j3.20 + (0.9298 + j0.5510)$$
    
    $$Z_{\text{th}} = (0.7438 + 0.9298) + j(0.6818 + 1.00 + 0.9917 + 3.20 + 0.5510)$$
    
    $$Z_{\text{th}} = 1.6736 + j6.4245\text{ p.u.} = 6.6389 \angle 75.4^\circ\text{ p.u.}$$
    

#### 5. Fault Current & Generator Contributions

Assuming a pre-fault no-load voltage of $V_f = 1.0 \angle 0^\circ\text{ p.u.}$:

1. **Total Fault Current at P ($I_f$):**
    
    $$I_{f,\text{p.u.}} = \frac{V_f}{Z_{\text{th}}} = \frac{1.0 \angle 0^\circ}{6.6389 \angle 75.4^\circ} = 0.1506 \angle -75.4^\circ\text{ p.u.}$$
    
2. **Per-Unit Current Contribution from Each Generator (by Current Division):**
    
    - **From $G_1$:**
        
        $$I_{G1,\text{p.u.}} = I_{f,\text{p.u.}} \times \left(\frac{Z_{G2}}{Z_{G1} + Z_{G2}}\right) = (0.1506 \angle -75.4^\circ) \times \left(\frac{1.25}{1.50 + 1.25}\right)$$
        
        $$I_{G1,\text{p.u.}} = 0.1506 \times 0.4545 = 0.06845 \angle -75.4^\circ\text{ p.u.}$$
        
    - **From $G_2$:**
        
        $$I_{G2,\text{p.u.}} = I_{f,\text{p.u.}} \times \left(\frac{Z_{G1}}{Z_{G1} + Z_{G2}}\right) = (0.1506 \angle -75.4^\circ) \times \left(\frac{1.50}{1.50 + 1.25}\right)$$
        
        $$I_{G2,\text{p.u.}} = 0.1506 \times 0.5455 = 0.08215 \angle -75.4^\circ\text{ p.u.}$$
        
3. **Actual Fault Current Contributions in Amperes (at $11\text{ kV}$ Generator Bus):**
    
    $$I_{B1} = \frac{S_B}{\sqrt{3} \times V_{B1}} = \frac{100 \times 10^6}{\sqrt{3} \times 11 \times 10^3} = 5248.64\text{ A}$$
    
    - **Actual Current from $G_1$:**
        
        $$I_{G1} = 0.06845 \times 5248.64 = \mathbf{359.27\text{ A}}$$
        
    - **Actual Current from $G_2$:**
        
        $$I_{G2} = 0.08215 \times 5248.64 = \mathbf{431.18\text{ A}}$$
        

#### 6. Voltage at the $6.6\text{ kV}$ Bus (Secondary of $T_2$) During Fault

The voltage at the $6.6\text{ kV}$ bus is simply the voltage drop across the $3\text{ km}$ underground cable caused by the fault current flowing to the bolted fault at P:

$$V_{\text{bus, p.u.}} = I_{f,\text{p.u.}} \times Z_{\text{cable, p.u.}}$$

- Convert $Z_{\text{cable, p.u.}}$ to polar form:
    
    $$Z_{\text{cable, p.u.}} = 0.9298 + j0.5510 = 1.0808 \angle 30.65^\circ\text{ p.u.}$$
    
- Multiply by $I_{f,\text{p.u.}}$:
    
    $$V_{\text{bus, p.u.}} = (0.1506 \angle -75.4^\circ) \times (1.0808 \angle 30.65^\circ) = 0.1628 \angle -44.75^\circ\text{ p.u.}$$
    

**Actual Line-to-Line Voltage at the $6.6\text{ kV}$ Bus:**

$$V_{\text{bus}} = 0.1628 \times 6.6\text{ kV} = \mathbf{1.074\text{ kV}}\text{ (or } 1074.5\text{ V)}$$

(Note: If the problem strictly intended the nominal bus voltage to be $3.3\text{ kV}$ as written in the last line of text rather than $6.6\text{ kV}$, scaling by $3.3\text{ kV}$ yields $0.1628 \times 3.3\text{ kV} = \mathbf{0.537\text{ kV}}$)
### (iii): Sub-Transient Fault Current with Pre-Fault Load

#### 1. Base Selection & Per-Unit Reactances

Since every component in the network is already rated on a common $25\text{ MVA}$ base with matching voltage ratios ($11\text{ kV} / 66\text{ kV} / 11\text{ kV}$), we choose:

- **Base Power ($S_B$):** $25\text{ MVA}$
    
- **Base Voltage in Generator & Motor Zones ($V_{B1}, V_{B3}$):** $11\text{ kV}$
    
- **Base Voltage in Transmission Line Zone ($V_{B2}$):** $66\text{ kV}$
    

All per-unit reactances on this common base are directly equal to their given values:

- **Generator ($X''_g$):** $j0.15\text{ p.u.}$
    
- **Transformer $T_1$ ($X_{T1}$):** $j0.10\text{ p.u.}$
    
- **Transmission Line ($X_{\text{line}}$):** $j0.10\text{ p.u.}$
    
- **Transformer $T_2$ ($X_{T2}$):** $j0.10\text{ p.u.}$
    
- **Synchronous Motor ($X''_m$):** $j0.15\text{ p.u.}$
    

#### 2. Pre-Fault Voltage and Load Current at the Motor Terminals

Taking the pre-fault terminal voltage at the motor ($V_t$) as the reference phasor:

- **Terminal Voltage ($V_{t,\text{p.u.}}$):**
    
    $$V_{t,\text{p.u.}} = \frac{10.6\text{ kV}}{11\text{ kV}} \angle 0^\circ = 0.9636 \angle 0^\circ\text{ p.u.}$$
    
- **Pre-Fault Load Power ($P_{\text{p.u.}}$):**
    
    $$P_{\text{p.u.}} = \frac{15\text{ MW}}{25\text{ MVA}} = 0.60\text{ p.u.}$$
    
- **Pre-Fault Motor Current ($I_{L,\text{p.u.}}$):** The motor operates at $0.8\text{ p.f. leading}$ ($\theta = \cos^{-1}(0.8) = +36.87^\circ$):
    
    $$\vert{}I_{L,\text{p.u.}}\vert{} = \frac{P_{\text{p.u.}}}{\vert{}V_{t,\text{p.u.}}\vert{} \times \cos\theta} = \frac{0.60}{0.9636 \times 0.8} = 0.7783\text{ p.u.}$$
    
    $$I_{L,\text{p.u.}} = 0.7783 \angle +36.87^\circ = (0.6226 + j0.4670)\text{ p.u.}$$
    

#### 3. Sub-Transient Fault Current Calculation

We can solve for the fault current directly using **Thevenin's Theorem** at the motor terminals (or equivalently by finding the internal EMFs $E''_g$ and $E''_m$ and summing their individual fault contributions).

###### Method A: Using Thevenin's Theorem at the Motor Terminals

1. **Thevenin Voltage ($V_{\text{th}}$):**
    
    The pre-fault open-circuit voltage at the faulted motor terminal is simply $V_t$:
    
    $$V_{\text{th}} = V_{t,\text{p.u.}} = 0.9636 \angle 0^\circ\text{ p.u.}$$
    
2. **Thevenin Impedance ($Z_{\text{th}}$):**
    
    Looking into the network from the motor terminals with internal EMFs shorted:
    
    - **Generator Branch Impedance ($Z_{\text{gen-branch}}$):**
        
        $$Z_{\text{gen-branch}} = X''_g + X_{T1} + X_{\text{line}} + X_{T2} = j(0.15 + 0.10 + 0.10 + 0.10) = j0.45\text{ p.u.}$$
        
    - **Motor Branch Impedance ($Z_{\text{mot-branch}}$):**
        
        $$Z_{\text{mot-branch}} = X''_m = j0.15\text{ p.u.}$$
        
    - **Parallel Combination ($Z_{\text{th}}$):**
        
        $$Z_{\text{th}} = Z_{\text{gen-branch}} \parallel Z_{\text{mot-branch}} = \frac{(j0.45)(j0.15)}{j0.45 + j0.15} = \frac{-0.0675}{j0.60} = j0.1125\text{ p.u.}$$
        
3. **Sub-Transient Fault Current in Per-Unit ($I''_{f,\text{p.u.}}$):**
    
    $$I''_{f,\text{p.u.}} = \frac{V_{\text{th}}}{Z_{\text{th}}} = \frac{0.9636 \angle 0^\circ}{0.1125 \angle 90^\circ} = 8.5653 \angle -90^\circ\text{ p.u.}$$
1. Actual Sub-Transient Fault Current in Amperes:

- **Base Current at the $11\text{ kV}$ Motor Bus ($I_{B3}$):**
    
    $$I_{B3} = \frac{S_B}{\sqrt{3} \times V_{B3}} = \frac{25 \times 10^6}{\sqrt{3} \times 11 \times 10^3} = 1312.16\text{ A}$$
    
- **Total Sub-Transient Fault Current ($I''_f$):**
    
    $$I''_f = 8.5653 \times 1312.16 = \mathbf{11,239.04\text{ A}} \approx \mathbf{11.24\text{ kA}}$$
#### (b): Transmission Line Power Circle & Reactive Power Compensation

##### 1. Given Data

- **Line Constants:**
    
    - $A = D = 0.9 \angle 1^\circ$ ($\alpha = 1^\circ$)
        
    - $B = 140 \angle 84^\circ\ \Omega$ ($\beta = 84^\circ$)
        
- **Sending-End Line-to-Line Voltage ($V_S$):** $240\text{ kV}$
    
- **Receiving-End Line-to-Line Voltage ($V_R$):** $220\text{ kV}$
    
- **Load Active Power ($P_R$):** $80\text{ MW}$ at $0.8\text{ p.f. lagging}$
    

##### 2. Part (a): Maximum Power Receivable at the Receiving End ($P_{R,\max}$)

For a 3-phase transmission line, the receiving-end active power equation (using line-to-line voltages in $\text{kV}$ to obtain power directly in $\text{MW}$) is:

$$P_R = \frac{\vert{}V_S\vert{}\vert{}V_R\vert{}}{\vert{}B\vert{}} \cos(\beta - \delta) - \frac{\vert{}A\vert{}\vert{}V_R\vert{}^2}{\vert{}B\vert{}} \cos(\beta - \alpha)$$

Maximum power occurs when the torque angle $\delta = \beta = 84^\circ$, making $\cos(\beta - \delta) = \cos(0^\circ) = 1$:

$$P_{R,\max} = \frac{\vert{}V_S\vert{}\vert{}V_R\vert{}}{\vert{}B\vert{}} - \frac{\vert{}A\vert{}\vert{}V_R\vert{}^2}{\vert{}B\vert{}} \cos(\beta - \alpha)$$

Substitute the given values:

1. **First Term:**
    
    $$\frac{240 \times 220}{140} = \frac{52800}{140} = 377.143\text{ MW}$$
    
2. **Second Term:**
    
    $$\frac{0.9 \times 220^2}{140} \cos(84^\circ - 1^\circ) = \frac{0.9 \times 48400}{140} \cos(83^\circ)$$
    
    $$= 311.143 \times 0.12187 = 37.919\text{ MW}$$
    
3. **Maximum Receivable Power:**
    
    $$P_{R,\max} = 377.143 - 37.919 = \mathbf{339.22\text{ MW}}$$
    

##### 3. Part (b): Receiving-End Reactive Power & Compensation Rating

##### Step 1: Reactive Power Supplied by the Line ($Q_R$)

First, find the power angle $\delta$ required to deliver $P_R = 80\text{ MW}$:

$$80 = 377.143 \cos(84^\circ - \delta) - 37.919$$

$$\cos(84^\circ - \delta) = \frac{80 + 37.919}{377.143} = \frac{117.919}{377.143} = 0.31266$$

$$84^\circ - \delta = \cos^{-1}(0.31266) = 71.78^\circ \implies \delta = 12.22^\circ$$

Now, compute the reactive power delivered by the transmission line at the receiving end ($Q_R$):

$$Q_R = \frac{\vert{}V_S\vert{}\vert{}V_R\vert{}}{\vert{}B\vert{}} \sin(\beta - \delta) - \frac{\vert{}A\vert{}\vert{}V_R\vert{}^2}{\vert{}B\vert{}} \sin(\beta - \alpha)$$

$$Q_R = 377.143 \sin(71.78^\circ) - 311.143 \sin(83^\circ)$$

$$Q_R = (377.143 \times 0.9499) - (311.143 \times 0.99255)$$

$$Q_R = 358.25 - 308.82 = \mathbf{+49.43\text{ MVAR}}\text{ (delivered by the line)}$$

##### Step 2: Reactive Power Demanded by the Load ($Q_L$)

For a load of $P_L = 80\text{ MW}$ at $0.8\text{ p.f. lagging}$ ($\phi = \cos^{-1}(0.8) = 36.87^\circ$):

$$Q_L = P_L \tan\phi = 80 \times \tan(36.87^\circ) = 80 \times 0.75 = \mathbf{+60.00\text{ MVAR}}\text{ (inductive/lagging)}$$

##### Step 3: Suggestion & MVAR Rating of Compensating Equipment

- **Suggestion:** **Yes**, reactive power compensating equipment is required at the receiving end. The load demands $60.00\text{ MVAR}$ of lagging reactive power, whereas the transmission line can only supply $49.43\text{ MVAR}$ while maintaining $V_R = 220\text{ kV}$. Without compensation, the receiving-end voltage will drop below $220\text{ kV}$.
    
- **Required MVAR Rating ($Q_C$):**
    
    $$Q_C = Q_L - Q_R = 60.00 - 49.43 = \mathbf{10.57\text{ MVAR}}\text{ (leading / capacitive)}$$
    

A **shunt capacitor bank** (or synchronous condenser operating over-excited) rated at **$10.57\text{ MVAR}$** should be installed at the receiving end.
### (b): Nominal T Circuit Analysis of a Medium Transmission Line

#### 1. Given Data & Standard Assumptions

- Line length, $l = 200\text{ km}$
    
- Total series resistance, $R = 48.7\ \Omega$
    
- Total series reactance, $X = 80.2\ \Omega$
    
- Shunt capacitance per km (line-to-neutral), $C = 8.42\text{ nF/km} = 8.42 \times 10^{-9}\text{ F/km}$
    
- Receiving-end real power, $P_R = 13.5\text{ MW} = 13.5 \times 10^6\text{ W}$
    
- Receiving-end line-to-line voltage, $V_{L(R)} = 88\text{ kV}$
    
- Receiving-end power factor, $\cos\phi_R = 0.9\text{ lagging}$
    
- Standard power frequency assumed: $f = 50\text{ Hz}$
    

> **Note on given $r$ and $X$:** In standard textbook phrasing ("A $200\text{ km}$ 3-phase line has $r = 48.7\ \Omega$, $X = 80.2\ \Omega$ and $C\text{ (L-N)} = 8.42\text{ nF per km}$"), $r$ and $X$ represent the total line resistance and total line reactance over the $200\text{ km}$ span, whereas $C$ is explicitly given _per km_. All calculations below are carried out per phase (line-to-neutral) using the nominal T model.

#### 2. Per-Phase Line Parameters & Receiving-End Phasors

##### A. Series Impedance ($Z$) and Shunt Admittance ($Y$)

$$Z = R + jX = 48.7 + j80.2\ \Omega$$

In polar form:

$$\vert{}Z\vert{} = \sqrt{48.7^2 + 80.2^2} = \sqrt{2371.69 + 6432.04} = \sqrt{8803.73} \approx 93.828\ \Omega$$

$$\angle Z = \tan^{-1}\left(\frac{80.2}{48.7}\right) \approx \tan^{-1}(1.64682) \approx 58.73^\circ$$

$$Z = 93.828\angle 58.73^\circ\ \Omega$$

Total line-to-neutral capacitance over $200\text{ km}$:

$$C_{\text{total}} = 8.42 \times 10^{-9}\text{ F/km} \times 200\text{ km} = 1.684 \times 10^{-6}\text{ F} = 1.684\ \mu\text{F}$$

Shunt capacitive susceptance and admittance at $f = 50\text{ Hz}$:

$$Y = j\omega C_{\text{total}} = j(2\pi \times 50)(1.684 \times 10^{-6}) = j(314.1593 \times 1.684 \times 10^{-6}) \approx j5.2904 \times 10^{-4}\text{ S}$$

$$Y = 5.2904 \times 10^{-4}\angle 90^\circ\text{ S}$$

##### B. Receiving-End Phase Voltage ($\vec{V}_R$) and Receiving-End Current ($\vec{I}_R$)

Take the receiving-end phase voltage as the reference phasor ($\angle 0^\circ$):

$$V_R = \frac{V_{L(R)}}{\sqrt{3}} = \frac{88\text{ kV}}{\sqrt{3}} \approx 50.8068\text{ kV} = 50806.8\angle 0^\circ\text{ V}$$

For a lagging power factor $\cos\phi_R = 0.9$:

$$\phi_R = \cos^{-1}(0.9) \approx 25.84^\circ$$

Magnitude of receiving-end line/phase current:

$$I_R = \frac{P_R}{\sqrt{3}\, V_{L(R)} \cos\phi_R} = \frac{13.5 \times 10^6}{\sqrt{3} \times 88 \times 10^3 \times 0.9} = \frac{13.5 \times 10^6}{137178.93} \approx 98.4116\text{ A}$$

Since the load current lags $V_R$ by $\phi_R = 25.84^\circ$:

$$\vec{I}_R = 98.4116\angle -25.84^\circ\text{ A} = 98.4116\big(\cos(-25.84^\circ) + j\sin(-25.84^\circ)\big) \approx 88.5704 - j42.8965\text{ A}$$

#### 3. Nominal T Circuit Equations & Step-by-Step Calculation

In the **nominal T circuit**, half the series impedance is placed on each side of a central shunt admittance branch $Y$:

- Sending-end half impedance: $\frac{Z}{2} = 24.35 + j40.1\ \Omega$
    
- Receiving-end half impedance: $\frac{Z}{2} = 24.35 + j40.1\ \Omega$
    
- Central shunt admittance: $Y = j5.2904 \times 10^{-4}\text{ S}$
    

##### Step 1: Voltage Across the Shunt Branch ($\vec{V}_C$)

$$\vec{V}_C = \vec{V}_R + \vec{I}_R \left(\frac{Z}{2}\right)$$

Compute $\vec{I}_R \left(\frac{Z}{2}\right)$:

$$\left\vert{}\frac{Z}{2}\right\vert{} = \frac{93.828}{2} = 46.914\angle 58.73^\circ\ \Omega$$

$$\vec{I}_R \left(\frac{Z}{2}\right) = (98.4116\angle -25.84^\circ)(46.914\angle 58.73^\circ) = 4616.88\angle 32.89^\circ\text{ V}$$

$$\vec{I}_R \left(\frac{Z}{2}\right) = 4616.88\big(\cos 32.89^\circ + j\sin 32.89^\circ\big) \approx 3876.97 + j2506.95\text{ V}$$

Now add $\vec{V}_R$:

$$\vec{V}_C = (50806.8 + 3876.97) + j2506.95 = 54683.77 + j2506.95\text{ V}$$

In polar form:

$$\vert{}\vec{V}_C\vert{} = \sqrt{54683.77^2 + 2506.95^2} \approx 54741.2\text{ V}$$

$$\angle \vec{V}_C = \tan^{-1}\left(\frac{2506.95}{54683.77}\right) \approx 2.62^\circ$$

$$\vec{V}_C \approx 54741.2\angle 2.62^\circ\text{ V}$$

##### Step 2: Shunt Charging Current ($\vec{I}_C$) and Sending-End Current ($\vec{I}_S$)

$$\vec{I}_C = \vec{V}_C \cdot Y = (54741.2\angle 2.62^\circ)(5.2904 \times 10^{-4}\angle 90^\circ) \approx 28.9603\angle 92.62^\circ\text{ A}$$

$$\vec{I}_C \approx 28.9603\big(\cos 92.62^\circ + j\sin 92.62^\circ\big) \approx -1.3243 + j28.9300\text{ A}$$

Sending-end line current $\vec{I}_S$:

$$\vec{I}_S = \vec{I}_R + \vec{I}_C = (88.5704 - 1.3243) + j(-42.8965 + 28.9300) = 87.2461 - j13.9665\text{ A}$$

Convert $\vec{I}_S$ to polar form:

$$I_S = \vert{}\vec{I}_S\vert{} = \sqrt{87.2461^2 + (-13.9665)^2} = \sqrt{7611.88 + 195.06} = \sqrt{7806.94} \approx 88.36\text{ A}$$

$$\angle \vec{I}_S = \tan^{-1}\left(\frac{-13.9665}{87.2461}\right) \approx -9.10^\circ$$

$$\vec{I}_S \approx 88.36\angle -9.10^\circ\text{ A}$$

##### Step 3: Sending-End Phase & Line Voltage ($\vec{V}_S$, $V_{L(S)}$)

$$\vec{V}_S = \vec{V}_C + \vec{I}_S \left(\frac{Z}{2}\right)$$

Compute $\vec{I}_S \left(\frac{Z}{2}\right)$:

$$\vec{I}_S \left(\frac{Z}{2}\right) = (88.3568\angle -9.10^\circ)(46.914\angle 58.73^\circ) = 4145.17\angle 49.63^\circ\text{ V}$$

$$\vec{I}_S \left(\frac{Z}{2}\right) = 4145.17\big(\cos 49.63^\circ + j\sin 49.63^\circ\big) \approx 2685.46 + j3157.87\text{ V}$$

Now add $\vec{V}_C$:

$$\vec{V}_S = (54683.77 + 2685.46) + j(2506.95 + 3157.87) = 57369.23 + j5664.82\text{ V}$$

In polar form:

$$V_S = \vert{}\vec{V}_S\vert{} = \sqrt{57369.23^2 + 5664.82^2} = \sqrt{3.29123 \times 10^9 + 3.20902 \times 10^7} = \sqrt{3.32332 \times 10^9} \approx 57648.2\text{ V}$$

$$\delta = \angle \vec{V}_S = \tan^{-1}\left(\frac{5664.82}{57369.23}\right) \approx 5.64^\circ$$

$$\vec{V}_S \approx 57648.2\angle 5.64^\circ\text{ V} = 57.65\angle 5.64^\circ\text{ kV}$$

Line-to-line sending-end voltage:

$$V_{L(S)} = \sqrt{3}\, V_S = \sqrt{3} \times 57.6482\text{ kV} \approx 99.85\text{ kV}$$

##### Step 4: Voltage Regulation (% Reg)

Using the standard receiving-end voltage regulation formula with respect to $V_{L(R)}$ (or equivalently phase voltages $V_S$ and $V_R$):

$$\%\text{ Regulation} = \frac{V_{L(S)} - V_{L(R)}}{V_{L(R)}} \times 100\% = \frac{V_S - V_R}{V_R} \times 100\%$$

$$\%\text{ Regulation} = \frac{99.8495 - 88}{88} \times 100\% = \frac{11.8495}{88} \times 100\% \approx 13.47\%$$

##### Step 5: Power Angle ($\delta$) and Sending-End Power Factor Angle ($\phi_S$)

- **Power angle (load/torque angle $\delta$ between $\vec{V}_S$ and $\vec{V}_R$):**
    
    $$\delta = \angle \vec{V}_S - \angle \vec{V}_R = 5.64^\circ - 0^\circ \approx 5.64^\circ$$
    
- _(Note: If the problem uses "power angle" to mean the sending-end current phase angle relative to $\vec{V}_S$, i.e., $\phi_S = \angle \vec{V}_S - \angle \vec{I}_S$:)_
    
    $$\phi_S = 5.64^\circ - (-9.10^\circ) = 14.74^\circ\text{ lagging} \quad (\cos\phi_S \approx 0.967\text{ lagging})$$
### (c): Per-Unit (p.u.) Reactance Diagram

#### 1. Base Quantities & Network Zones

- **Common Base MVA:** $\text{MVA}_{\text{base}} = 20\text{ MVA}$
    
- **Transmission Line Base Voltage:** $V_{\text{base, line}} = 132\text{ kV}$
    

Using transformer turns ratios, the nominal base voltages in each section of the system are:

1. **Generator & Motor Zone (LV side of $\Delta/Y$ and $Y/\Delta$ transformers):**
    
    $$V_{\text{base, gen/motor}} = 132\text{ kV} \times \frac{12.5\text{ kV}}{132\text{ kV}} = 12.5\text{ kV}$$
    
    _(Note: Both the generator and motor have nominal voltage ratings of $11\text{ kV}$, whereas the transformer LV base derived from the $132\text{ kV}$ line base is $12.5\text{ kV}$; both conversion methods are shown explicitly below.)_
    
2. **Transmission Line Zone (HV side of $T_1$ and $T_2$):**
    
    $$V_{\text{base, line}} = 132\text{ kV}$$
    

#### 2. Per-Unit Conversion Formula

For any component with given per-unit reactance $X_{\text{given}}$ at rating $(\text{MVA}_{\text{given}}, V_{\text{given}})$:

$$X_{\text{p.u., new}} = X_{\text{given}} \times \left(\frac{\text{MVA}_{\text{base}}}{\text{MVA}_{\text{given}}}\right) \times \left(\frac{V_{\text{given}}}{V_{\text{base}}}\right)^2$$

#### 3. Component-by-Component p.u. Reactances

##### A. Synchronous Generator ($G$)

- Given rating: $20\text{ MVA}$, $11\text{ kV}$, $X_{\text{given}} = 0.15\text{ p.u.}$
    
- Using the transformer-referred LV base $V_{\text{base}} = 12.5\text{ kV}$:
    
    $$X_{G,\text{p.u.}} = 0.15 \times \left(\frac{20}{20}\right) \times \left(\frac{11}{12.5}\right)^2 = 0.15 \times 1 \times (0.88)^2 = 0.15 \times 0.7744 = j0.11616\text{ p.u.}$$
    

> _Alternative note:_ If the generator bus base is taken directly as its rated voltage $V_{\text{base}} = 11\text{ kV}$ (treating transformer off-nominal taps separately), $X_{G,\text{p.u.}} = 0.15 \times \left(\frac{20}{20}\right) \times \left(\frac{11}{11}\right)^2 = j0.15\text{ p.u.}$

##### B. Transformer $T_1$ ($12.5\text{ kV} / 132\text{ kV}$, $25\text{ MVA}$, $X = 0.1\text{ p.u.}$)

- On the HV side ($132\text{ kV}$): $V_{\text{given}} = 132\text{ kV} = V_{\text{base, line}}$.
    
- On the LV side ($12.5\text{ kV}$): $V_{\text{given}} = 12.5\text{ kV} = V_{\text{base, gen}}$.
    
    $$X_{T1,\text{p.u.}} = 0.1 \times \left(\frac{20}{25}\right) \times \left(\frac{132}{132}\right)^2 = 0.1 \times 0.8 \times 1 = j0.08\text{ p.u.}$$
    

##### C. Transmission Line ($Z_{\text{line}} = 200 + j500\ \Omega$)

- **Reactance diagram rule:** Resistances are omitted in a _reactance diagram_, keeping only the inductive reactance $X_{\text{line}} = 500\ \Omega$.
    
- Base impedance in the $132\text{ kV}$ transmission line zone:
    
    $$Z_{\text{base, line}} = \frac{(V_{\text{base, line}})^2}{\text{MVA}_{\text{base}}} = \frac{(132)^2}{20} = \frac{17424}{20} = 871.2\ \Omega$$
    
- Per-unit line reactance:
    
    $$X_{\text{line, p.u.}} = \frac{X_{\text{line}}}{Z_{\text{base, line}}} = \frac{500}{871.2} \approx j0.57392\text{ p.u.}$$
    

##### D. Transformer $T_2$ ($132\text{ kV} / 11\text{ kV}$, $20\text{ MVA}$, $X = 0.1\text{ p.u.}$)

- On the HV side ($132\text{ kV}$):
    
    $$X_{T2,\text{p.u.}} = 0.1 \times \left(\frac{20}{20}\right) \times \left(\frac{132}{132}\right)^2 = j0.10\text{ p.u.}$$
    
- _(Note: Because $T_2$ is rated $132\text{ kV}/11\text{ kV}$ while the LV base from $132\text{ kV}$ is $12.5\text{ kV}$, if referred through the $11\text{ kV}$ winding onto the $12.5\text{ kV}$ base, the ratio is $\left(\frac{11}{12.5}\right)^2 = 0.7744$, giving $j0.07744\text{ p.u.}$ In standard power system problems where $132\text{ kV}$ is matched to the HV side and $\text{MVA}_{\text{base}} = 20\text{ MVA}$, $X_{T2,\text{p.u.}} = j0.10\text{ p.u.}$)_
    

##### E. Synchronous Motor ($M$)

- Given rating: $15\text{ MVA}$, $11\text{ kV}$, $X_{\text{given}} = 0.15\text{ p.u.}$
    
- Using the $12.5\text{ kV}$ LV base and $20\text{ MVA}$ base:
    
    $$X_{M,\text{p.u.}} = 0.15 \times \left(\frac{20}{15}\right) \times \left(\frac{11}{12.5}\right)^2 = 0.15 \times 1.33333 \times 0.7744 = j0.15488\text{ p.u.}$$
    
- _(If evaluated at $V_{\text{base}} = 11\text{ kV}$: $X_{M,\text{p.u.}} = 0.15 \times \frac{20}{15} \times 1^2 = j0.20\text{ p.u.}$)_
    

##### F. Static Load ($5\text{ MVA}$, $11\text{ kV}$, $0.8\text{ p.f. lagging}$)

- A constant MVA/impedance load at $0.8\text{ p.f. lagging}$ has:
    
    $$\cos\phi = 0.8 \implies \sin\phi = \sqrt{1 - 0.8^2} = 0.6$$
    
- On a $20\text{ MVA}$ base, the apparent power magnitude is:
    
    $$\vert{}S_{\text{load, p.u.}}\vert{} = \frac{5}{20} = 0.25\text{ p.u.}$$
    
- For a constant-impedance representation at $V_{\text{load}} = 1\text{ p.u.}$ (using $11\text{ kV}$ as load base, or scaled by $\left(\frac{11}{12.5}\right)^2 = 0.7744$ on the $12.5\text{ kV}$ base):
    
    - At $V_{\text{base}} = 11\text{ kV}$:
        
        $$Z_{\text{load, p.u.}} = \frac{1^2}{0.25\angle 36.87^\circ} = 4\angle -36.87^\circ = 3.2 - j2.4\text{ p.u.}$$
        
        _(In a pure **reactance diagram**, resistance $3.2\text{ p.u.}$ is dropped, leaving only the shunt inductive reactance branch $X_{\text{load, p.u.}} = j2.4\text{ p.u.}$)_
        
    - Scaled to the $12.5\text{ kV}$ base ($0.7744$ factor):
        
        $$X_{\text{load, p.u.}} = \frac{2.4}{0.7744} \approx j3.099\text{ p.u.}$$
        

#### 4. Per-Unit Reactance Diagram,
```c
(G)               (T1)             (Line)             (T2)             (M)
  /   \            _||_  ||_                            _||_  ||_        /   \
 |  G  |---j0.116---|  )||  |---j0.57392---*---j0.10---|  )||  |---*---|  M  |---j0.1549---o
  \   /            ~||~  ||~               |            ~||~  ||~   |   \   /               |
   -+-                                     |                        |    -+-                |
    |                                      |                        +---[j2.4]--------------+
    |                                      |                        | (Shunt Load Reactance,  |
    |                                      |                        |  if modeled in p.u.)    |
    +--------------------------------------+------------------------+-------------------------+
                                  Reference (Neutral / Ground Bus)
```
## (a): Long Transmission Line ($ABCD$ Constants & Power Angle $\delta$)

### 1. Given Data

- Line length, $l = 500\text{ km}$ (since $l > 250\text{ km}$, use the rigorous **long transmission line** equations)
    
- Series impedance per km: $z = 0.105 + j0.3768\ \Omega/\text{km}$
    
- Shunt admittance per km: $y = 0 + j2.822 \times 10^{-6}\text{ S/km}$
    
- Receiving-end apparent power: $S_R = 40\text{ MVA}$
    
- Receiving-end power factor: $\cos\phi_R = 0.9\text{ lagging}$
    
- Receiving-end line-to-line voltage: $V_{L(R)} = 220\text{ kV}$
    

### 2. Propagation Constant ($\gamma$) and Characteristic Impedance ($Z_c$)

#### A. Convert $z$ and $y$ to Polar Form

$$\vert{}z\vert{} = \sqrt{0.105^2 + 0.3768^2} = \sqrt{0.011025 + 0.141978} = \sqrt{0.153003} \approx 0.39116\ \Omega/\text{km}$$

$$\theta_z = \tan^{-1}\left(\frac{0.3768}{0.105}\right) \approx \tan^{-1}(3.5886) \approx 74.43^\circ$$

$$z = 0.39116\angle 74.43^\circ\ \Omega/\text{km}$$

$$y = 2.822 \times 10^{-6}\angle 90^\circ\text{ S/km}$$

#### B. Characteristic Impedance ($Z_c$)

$$Z_c = \sqrt{\frac{z}{y}} = \sqrt{\frac{0.39116\angle 74.43^\circ}{2.822 \times 10^{-6}\angle 90^\circ}} = \sqrt{1.38611 \times 10^5\angle -15.57^\circ}$$

$$Z_c \approx 372.30\angle -7.785^\circ\ \Omega = 368.87 - j50.43\ \Omega$$

#### C. Propagation Constant ($\gamma$) and $\gamma l$

$$\gamma = \sqrt{z \cdot y} = \sqrt{(0.39116\angle 74.43^\circ)(2.822 \times 10^{-6}\angle 90^\circ)} = \sqrt{1.10385 \times 10^{-6}\angle 164.43^\circ}$$

$$\gamma \approx 1.05064 \times 10^{-3}\angle 82.215^\circ\text{ km}^{-1}$$

Multiply by line length $l = 500\text{ km}$:

$$\gamma l = (1.05064 \times 10^{-3} \times 500)\angle 82.215^\circ = 0.52532\angle 82.215^\circ$$

Express $\gamma l = \alpha l + j\beta l$ in rectangular form (with $\beta l$ in radians):

$$\alpha l = 0.52532 \cos(82.215^\circ) \approx 0.07115\text{ Np}$$

$$\beta l = 0.52532 \sin(82.215^\circ) \approx 0.52048\text{ rad} \quad (\text{or } 29.821^\circ)$$

### 3. Generalized Line Constants ($A, B, C, D$)

Using hyperbolic identities:

$$\cosh(\alpha l + j\beta l) = \cosh(\alpha l)\cos(\beta l) + j\sinh(\alpha l)\sin(\beta l)$$

$$\sinh(\alpha l + j\beta l) = \sinh(\alpha l)\cos(\beta l) + j\cosh(\alpha l)\sin(\beta l)$$

Evaluate hyperbolic and trigonometric terms for $\alpha l = 0.07115$ and $\beta l = 0.52048\text{ rad}$ ($29.821^\circ$):

- $\cosh(0.07115) \approx 1.00253$
    
- $\sinh(0.07115) \approx 0.07121$
    
- $\cos(29.821^\circ) \approx 0.86758$
    
- $\sin(29.821^\circ) \approx 0.49729$
    

#### A. Constants $A$ and $D$ ($A = D = \cosh(\gamma l)$)

$$A = D = (1.00253 \times 0.86758) + j(0.07121 \times 0.49729) = 0.86978 + j0.03541$$

In polar form:

$$\vert{}A\vert{} = \sqrt{0.86978^2 + 0.03541^2} \approx 0.8705$$

$$\angle A = \tan^{-1}\left(\frac{0.03541}{0.86978}\right) \approx 2.33^\circ$$

$$A = D = 0.8705\angle 2.33^\circ$$

#### B. Constant $B$ ($B = Z_c \sinh(\gamma l)$)

$$\sinh(\gamma l) = (0.07121 \times 0.86758) + j(1.00253 \times 0.49729) = 0.06178 + j0.49855$$

In polar form:

$$\vert{}\sinh(\gamma l)\vert{} = \sqrt{0.06178^2 + 0.49855^2} \approx 0.50236$$

$$\angle \sinh(\gamma l) = \tan^{-1}\left(\frac{0.49855}{0.06178}\right) \approx 82.94^\circ$$

$$\sinh(\gamma l) = 0.50236\angle 82.94^\circ$$

Now multiply by $Z_c$:

$$B = (372.30\angle -7.785^\circ)(0.50236\angle 82.94^\circ) = 187.03\angle 75.15^\circ\ \Omega = 47.92 + j180.79\ \Omega$$

#### C. Constant $C$ ($C = \frac{1}{Z_c}\sinh(\gamma l)$)

$$C = \frac{0.50236\angle 82.94^\circ}{372.30\angle -7.785^\circ} = 1.3493 \times 10^{-3}\angle 90.73^\circ\text{ S} = (-0.0171 + j1.3492) \times 10^{-3}\text{ S}$$

_(Verification check: $AD - BC = (0.8705\angle 2.33^\circ)^2 - (187.03\angle 75.15^\circ)(1.3493 \times 10^{-3}\angle 90.73^\circ) \approx 1.000\angle 0^\circ$.)_

### 4. Sending-End Voltage ($\vec{V}_S$) and Power Angle ($\delta$)

#### A. Receiving-End Phase Voltage and Current

Take $\vec{V}_R$ as the reference phasor:

$$V_R = \frac{220\text{ kV}}{\sqrt{3}} = 127.017\angle 0^\circ\text{ kV} = 127017\angle 0^\circ\text{ V}$$

Receiving-end line/phase current magnitude:

$$I_R = \frac{S_R}{\sqrt{3}\, V_{L(R)}} = \frac{40 \times 10^6}{\sqrt{3} \times 220 \times 10^3} = \frac{40000}{381.051} \approx 104.973\text{ A}$$

For $\cos\phi_R = 0.9\text{ lagging}$, $\phi_R = \cos^{-1}(0.9) \approx 25.84^\circ$:

$$\vec{I}_R = 104.973\angle -25.84^\circ\text{ A}$$

#### B. Sending-End Phase Voltage ($\vec{V}_S$)

$$\vec{V}_S = A\vec{V}_R + B\vec{I}_R$$

Compute each term:

$$A\vec{V}_R = (0.8705\angle 2.33^\circ)(127017\angle 0^\circ) = 110568.3\angle 2.33^\circ\text{ V} = 110476.8 + j4495.5\text{ V}$$

$$B\vec{I}_R = (187.03\angle 75.15^\circ)(104.973\angle -25.84^\circ) = 19633.1\angle 49.31^\circ\text{ V} = 12800.1 + j14887.1\text{ V}$$

Add them together:

$$\vec{V}_S = (110476.8 + 12800.1) + j(4495.5 + 14887.1) = 123276.9 + j19382.6\text{ V}$$

Convert $\vec{V}_S$ to polar form:

$$V_S = \sqrt{123276.9^2 + 19382.6^2} \approx 124791\text{ V} = 124.79\text{ kV (phase)} \implies V_{L(S)} = 216.14\text{ kV}$$

$$\delta = \angle \vec{V}_S = \tan^{-1}\left(\frac{19382.6}{123276.9}\right) \approx 8.94^\circ$$

### Summary of Results for Q-4 (a)

- **$A = D = 0.8705\angle 2.33^\circ$** ($0.8698 + j0.0354$)
    
- **$B = 187.03\angle 75.15^\circ\ \Omega$** ($47.92 + j180.79\ \Omega$)
    
- **$C = 1.3493 \times 10^{-3}\angle 90.73^\circ\text{ S}$**
    
- **Power angle ($\delta$) $= 8.94^\circ$**
## (b): Symmetrical Three-Phase Fault Analysis

### 1. System Data from the Diagram

> **Note on fault location:** Notice the text states _"when a symmetrical fault occurs at $11\text{ kV}$ bus"_, while the diagram also shows a fault arrow labeled **$F$** at the end of the $3\text{ km}$ cable on the $6.6\text{ kV}$ side. Both fault locations are solved cleanly below so your solution is complete under either interpretation.

- **Generator $G_1$:** $10\text{ MVA}$, $11\text{ kV}$, $X_{G1} = 15\% = j0.15\text{ p.u.}$
    
- **Generator $G_2$:** $10\text{ MVA}$, $11\text{ kV}$, $X_{G2} = 12.5\% = j0.125\text{ p.u.}$
    
- **Transformer $T_1$:** $10\text{ MVA}$, $11\text{ kV} / 33\text{ kV}$, $X_{T1} = 10\% = j0.10\text{ p.u.}$
    
- **Overhead Line:** $30\text{ km}$, $z = (0.27 + j0.36)\ \Omega/\text{km}$
    
- **Transformer $T_2$:** $5\text{ MVA}$, $33\text{ kV} / 6.6\text{ kV}$, $X_{T2} = 8\% = j0.08\text{ p.u.}$
    
- **Underground Cable:** $3\text{ km}$, $z = (0.135 + j0.08)\ \Omega/\text{km}$
    

### 2. Choose Base Values

- **Base MVA:** $\text{MVA}_{\text{base}} = 10\text{ MVA}$
    
- **Base Voltages by Section:**
    
    - Generator bus ($G_1, G_2$): $V_{\text{base},1} = 11\text{ kV}$
        
    - Overhead line section: $V_{\text{base},2} = 33\text{ kV}$
        
    - Cable section (LV of $T_2$): $V_{\text{base},3} = 6.6\text{ kV}$
        

### 3. Case 1: Symmetrical Fault at the $11\text{ kV}$ Bus (per problem text)

#### A. Per-Unit Impedances on $10\text{ MVA}, 11\text{ kV}$ Base

Since both generators and the $11\text{ kV}$ bus are already rated at $10\text{ MVA}$ and $11\text{ kV}$:

$$X_{G1,\text{p.u.}} = j0.15\text{ p.u.}$$

$$X_{G2,\text{p.u.}} = j0.125\text{ p.u.}$$

#### B. Equivalent Thévenin Impedance at the $11\text{ kV}$ Bus

Generators $G_1$ and $G_2$ operate in parallel feeding the $11\text{ kV}$ bus:

$$Z_{\text{th,p.u.}} = X_{G1,\text{p.u.}} \parallel X_{G2,\text{p.u.}} = \frac{(j0.15)(j0.125)}{j0.15 + j0.125} = \frac{-0.01875}{j0.275} = j0.06818\text{ p.u.}$$

#### C. Fault Current & Line Voltage at the $11\text{ kV}$ Bus

- **Base current at $11\text{ kV}$:**
    
    $$I_{\text{base},11\text{ kV}} = \frac{\text{MVA}_{\text{base}}}{\sqrt{3}\, V_{\text{base},1}} = \frac{10 \times 10^6}{\sqrt{3} \times 11 \times 10^3} = \frac{10000}{19.0526} \approx 524.86\text{ A}$$
    
- **Per-unit symmetrical fault current ($V_{\text{prefault}} = 1.0\angle 0^\circ\text{ p.u.}$):**
    
    $$I_{f,\text{p.u.}} = \frac{1.0\angle 0^\circ}{j0.06818} = -j14.667\text{ p.u.} = 14.667\angle -90^\circ\text{ p.u.}$$
    
- **Actual symmetrical fault current:**
    
    $$I_f = 14.667 \times 524.86\text{ A} \approx 7698.1\text{ A} = 7.70\text{ kA}$$
    
- **Line voltage at the $11\text{ kV}$ bus during the bolted 3-phase symmetrical fault:**
    
    $$V_{L,\text{fault}} = 0\text{ V}$$
    

### 4. Case 2: Symmetrical Fault at Point $F$ (End of $3\text{ km}$ Cable on $6.6\text{ kV}$ Side)

#### A. Per-Unit Impedances of All Series Elements ($10\text{ MVA}$ Base)

1. **Parallel Generators ($G_1 \parallel G_2$):**
    
    $$Z_{G,\text{p.u.}} = j0.06818\text{ p.u.}$$
    
2. **Transformer $T_1$ ($10\text{ MVA}$):**
    
    $$Z_{T1,\text{p.u.}} = j0.10 \times \left(\frac{10}{10}\right) = j0.10\text{ p.u.}$$
    
3. **Overhead Line ($30\text{ km}$ at $33\text{ kV}$ base):**
    
    $$Z_{\text{line},\Omega} = 30 \times (0.27 + j0.36) = 8.1 + j10.8\ \Omega$$
    
    $$Z_{\text{base},33\text{ kV}} = \frac{33^2}{10} = \frac{1089}{10} = 108.9\ \Omega$$
    
    $$Z_{\text{line,p.u.}} = \frac{8.1 + j10.8}{108.9} = 0.07438 + j0.09917\text{ p.u.}$$
    
4. **Transformer $T_2$ ($5\text{ MVA}$):**
    
    $$Z_{T2,\text{p.u.}} = j0.08 \times \left(\frac{10}{5}\right) = j0.16\text{ p.u.}$$
    
5. **Underground Cable ($3\text{ km}$ at $6.6\text{ kV}$ base):**
    
    $$Z_{\text{cable},\Omega} = 3 \times (0.135 + j0.08) = 0.405 + j0.24\ \Omega$$
    
    $$Z_{\text{base},6.6\text{ kV}} = \frac{6.6^2}{10} = \frac{43.56}{10} = 4.356\ \Omega$$
    
    $$Z_{\text{cable,p.u.}} = \frac{0.405 + j0.24}{4.356} = 0.09298 + j0.05510\text{ p.u.}$$
    

#### B. Total Impedance up to Fault $F$

$$Z_{\text{total,p.u.}} = Z_{G,\text{p.u.}} + Z_{T1,\text{p.u.}} + Z_{\text{line,p.u.}} + Z_{T2,\text{p.u.}} + Z_{\text{cable,p.u.}}$$

$$Z_{\text{total,p.u.}} = (0.07438 + 0.09298) + j(0.06818 + 0.10 + 0.09917 + 0.16 + 0.05510)$$

$$Z_{\text{total,p.u.}} = 0.16736 + j0.48245\text{ p.u.} = 0.51065\angle 70.87^\circ\text{ p.u.}$$

#### C. Fault Current at $F$ and Line Voltage at the $11\text{ kV}$ Bus

- **Per-unit fault current:**
    
    $$I_{f,\text{p.u.}} = \frac{1.0\angle 0^\circ}{0.51065\angle 70.87^\circ} = 1.9583\angle -70.87^\circ\text{ p.u.}$$
    
- **Actual fault current at $F$ ($6.6\text{ kV}$ side):**
    
    $$I_{\text{base},6.6\text{ kV}} = \frac{10 \times 10^6}{\sqrt{3} \times 6.6 \times 10^3} = 874.77\text{ A}$$
    
    $$I_f = 1.9583 \times 874.77\text{ A} \approx 1713.1\text{ A} = 1.71\text{ kA}$$
    
- **Line voltage at the $11\text{ kV}$ bus during fault at $F$:**
    
    $$\vec{V}_{11\text{ kV,p.u.}} = 1.0\angle 0^\circ - \vec{I}_{f,\text{p.u.}} Z_{G,\text{p.u.}} = 1.0 - (1.9583\angle -70.87^\circ)(0.06818\angle 90^\circ)$$
    
    $$\vec{V}_{11\text{ kV,p.u.}} = 1.0 - 0.13352\angle 19.13^\circ = 1.0 - (0.12615 + j0.04376) = 0.87385 - j0.04376\text{ p.u.}$$
    
    $$\vert{}\vec{V}_{11\text{ kV,p.u.}}\vert{} = \sqrt{0.87385^2 + (-0.04376)^2} \approx 0.8749\text{ p.u.}$$
## (c): Line-to-Line (L-L) Fault at Generator Terminals

### 1. Given Data

- Generator rating: $30\text{ MVA}$, $11\text{ kV}$
    
- Positive-sequence impedance: $Z_1 = j0.2\text{ p.u.}$
    
- Negative-sequence impedance: $Z_2 = j0.2\text{ p.u.}$
    
- Zero-sequence impedance: $Z_0 = j0.05\text{ p.u.}$
    
- Fault type: **Line-to-Line (L-L) fault** between phases $b$ and $c$ at the generator terminals
    
- Operating condition: No load, rated pre-fault voltage ($E_a = 1.0\angle 0^\circ\text{ p.u.}$)
    

### 2. Base Quantities

- $\text{MVA}_{\text{base}} = 30\text{ MVA}$
    
- $V_{\text{base (L-L)}} = 11\text{ kV}$
    
- **Base phase (L-N) voltage:**
    
    $$V_{\text{base (L-N)}} = \frac{11\text{ kV}}{\sqrt{3}} \approx 6.3509\text{ kV}$$
    
- **Base line current:**
    
    $$I_{\text{base}} = \frac{30 \times 10^6}{\sqrt{3} \times 11 \times 10^3} = \frac{30000}{19.0526} \approx 1574.59\text{ A}$$
    

### 3. Sequence Currents (p.u.)

For a line-to-line fault between phases $b$ and $c$, the zero-sequence network is isolated ($I_{a0} = 0$), and the positive- and negative-sequence networks are connected in opposition:

$$I_{a1} = \frac{E_a}{Z_1 + Z_2} = \frac{1.0\angle 0^\circ}{j0.2 + j0.2} = \frac{1.0}{j0.4} = -j2.5\text{ p.u.}$$

$$I_{a2} = -I_{a1} = +j2.5\text{ p.u.}$$

$$I_{a0} = 0\text{ p.u.}$$

### 4. Fault Line Currents ($I_a, I_b, I_c$)

Using the symmetrical component transformation matrix with operator $a = 1\angle 120^\circ = -0.5 + j0.86603$ and $a^2 = 1\angle 240^\circ = -0.5 - j0.86603$:

$$\begin{bmatrix} I_a \\ I_b \\ I_c \end{bmatrix} = \begin{bmatrix} 1 & 1 & 1 \\ 1 & a^2 & a \\ 1 & a & a^2 \end{bmatrix} \begin{bmatrix} I_{a0} \\ I_{a1} \\ I_{a2} \end{bmatrix}$$

- **Phase $a$ current:**
    
    $$I_a = I_{a0} + I_{a1} + I_{a2} = 0 - j2.5 + j2.5 = 0\text{ p.u.} = 0\text{ A}$$
    
- **Phase $b$ current:**
    
    $$I_b = I_{a0} + a^2 I_{a1} + a I_{a2} = 0 + (a^2 - a)I_{a1}$$
    
    Since $a^2 - a = (-0.5 - j0.86603) - (-0.5 + j0.86603) = -j\sqrt{3} = \sqrt{3}\angle -90^\circ$:
    
    $$I_b = (-j\sqrt{3})(-j2.5) = -2.5\sqrt{3} \approx -4.3301\text{ p.u.} = 4.3301\angle 180^\circ\text{ p.u.}$$
    
    In Amperes:
    
    $$I_b = 4.3301\angle 180^\circ \times 1574.59\text{ A} \approx 6818.2\angle 180^\circ\text{ A} \quad (6.82\text{ kA})$$
    
- **Phase $c$ current:**
    
    $$I_c = -I_b = +4.3301\text{ p.u.} = 4.3301\angle 0^\circ\text{ p.u.}$$
    
    In Amperes:
    
    $$I_c = 4.3301\angle 0^\circ \times 1574.59\text{ A} \approx 6818.2\angle 0^\circ\text{ A} \quad (6.82\text{ kA})$$
    

### 5. Line-to-Neutral (L-N) Voltages Under Faulted Conditions

#### A. Sequence Voltages at the Generator Terminals

$$V_{a0} = -I_{a0} Z_0 = 0\text{ p.u.}$$

$$V_{a1} = E_a - I_{a1} Z_1 = 1.0 - (-j2.5)(j0.2) = 1.0 - 0.5 = 0.5\text{ p.u.}$$

$$V_{a2} = -I_{a2} Z_2 = -(+j2.5)(j0.2) = +0.5\text{ p.u.}$$

#### B. Phase (L-N) Voltages ($V_a, V_b, V_c$)

- **Phase $a$ to neutral voltage:**
    
    $$V_a = V_{a0} + V_{a1} + V_{a2} = 0 + 0.5 + 0.5 = 1.0\angle 0^\circ\text{ p.u.}$$
    
    In kV:
    
    $$V_a = 1.0\angle 0^\circ \times 6.3509\text{ kV} = 6.35\angle 0^\circ\text{ kV}$$
    
- **Phase $b$ to neutral voltage:**
    
    $$V_b = V_{a0} + a^2 V_{a1} + a V_{a2} = 0 + (a^2 + a)(0.5)$$
    
    Since $a^2 + a = -1$:
    
    $$V_b = (-1)(0.5) = -0.5\text{ p.u.} = 0.5\angle 180^\circ\text{ p.u.}$$
    
    In kV:
    
    $$V_b = 0.5\angle 180^\circ \times 6.3509\text{ kV} = 3.18\angle 180^\circ\text{ kV}$$
    
- **Phase $c$ to neutral voltage:**
    
    $$V_c = V_{a0} + a V_{a1} + a^2 V_{a2} = 0 + (a + a^2)(0.5) = -0.5\text{ p.u.} = 0.5\angle 180^\circ\text{ p.u.}$$
    
    In kV:
    
    $$V_c = 0.5\angle 180^\circ \times 6.3509\text{ kV} = 3.18\angle 180^\circ\text{ kV}$$
    
    _(Check: $V_{bc} = V_b - V_c = -0.5 - (-0.5) = 0\text{ V}$, confirming a bolted L-L fault between phases $b$ and $c$.)_
    $$V_{L,11\text{ kV}} = 0.8749 \times 11\text{ kV} \approx 9.62\text{ kV}$$
##### Summary Table for Q-4 (c)

| **Quantity**           | **Per-Unit Value**                   | **Actual Value**                      |
| ---------------------- | ------------------------------------ | ------------------------------------- |
| **Line current $I_a$** | $0\text{ p.u.}$                      | **$0\text{ A}$**                      |
| **Line current $I_b$** | $4.3301\angle 180^\circ\text{ p.u.}$ | **$6818.2\angle 180^\circ\text{ A}$** |
| **Line current $I_c$** | $4.3301\angle 0^\circ\text{ p.u.}$   | **$6818.2\angle 0^\circ\text{ A}$**   |
| **L-N voltage $V_a$**  | $1.0\angle 0^\circ\text{ p.u.}$      | **$6.35\angle 0^\circ\text{ kV}$**    |
| **L-N voltage $V_b$**  | $0.5\angle 180^\circ\text{ p.u.}$    | **$3.18\angle 180^\circ\text{ kV}$**  |
| **L-N voltage $V_c$**  | $0.5\angle 180^\circ\text{ p.u.}$    | **$3.18\angle 180^\circ\text{ kV}$**  |
## (a): Medium Transmission Line Analysis (Nominal $\pi$ & Nominal $T$ Methods)

### 1. Given Data

- Line length, $l = 250\text{ km}$
    
- Frequency, $f = 50\text{ Hz}$
    
- Receiving-end apparent power, $S_R = 25\text{ MVA}$
    
- Receiving-end power factor, $\cos\phi_R = 0.8\text{ lagging} \implies \phi_R = \cos^{-1}(0.8) \approx 36.87^\circ$
    
- Receiving-end line-to-line voltage, $V_{L(R)} = 132\text{ kV}$
    
- Equilateral spacing between conductors, $D = 3\text{ m} = 300\text{ cm}$
    
- Resistance per km, $r = 0.11\ \Omega/\text{km}$
    
- Effective conductor diameter, $d = 1.6\text{ cm} \implies \text{radius } R_c = \frac{1.6}{2} = 0.8\text{ cm} = 0.008\text{ m}$
    

### 2. Line Parameters ($R, L, C, Z, Y$)

#### A. Total Resistance ($R$)

$$R = r \times l = 0.11\ \Omega/\text{km} \times 250\text{ km} = 27.5\ \Omega$$

#### B. Inductance ($L$) and Inductive Reactance ($X_L$)

For an equilateral 3-phase line, using actual radius $R_c = 0.8\text{ cm}$ (standard textbook convention when no strand GMR factor is specified):

$$L = 2 \times 10^{-7} \ln\left(\frac{D}{R_c}\right)\text{ H/m} = 0.2 \ln\left(\frac{300}{0.8}\right)\text{ mH/km}$$

$$L = 0.2 \ln(375) = 0.2 \times 5.92693 = 1.18539\text{ mH/km}$$

Total inductance over $250\text{ km}$:

$$L_{\text{total}} = 1.18539 \times 10^{-3}\text{ H/km} \times 250\text{ km} = 0.29635\text{ H}$$

Total inductive reactance at $f = 50\text{ Hz}$:

$$X_L = 2\pi f L_{\text{total}} = 2\pi \times 50 \times 0.29635 = 314.1593 \times 0.29635 \approx 93.10\ \Omega$$

Total series impedance ($Z$):

$$Z = R + jX_L = 27.5 + j93.10\ \Omega$$

In polar form:

$$\vert{}Z\vert{} = \sqrt{27.5^2 + 93.10^2} = \sqrt{756.25 + 8667.61} = \sqrt{9423.86} \approx 97.077\ \Omega$$

$$\theta_Z = \tan^{-1}\left(\frac{93.10}{27.5}\right) \approx 73.54^\circ \implies Z = 97.077\angle 73.54^\circ\ \Omega$$

#### C. Capacitance ($C$) and Shunt Admittance ($Y$)

Line-to-neutral capacitance per km:

$$C = \frac{2\pi \varepsilon_0}{\ln(D/R_c)} = \frac{10^{-9}}{18 \ln(375)}\text{ F/m} = \frac{1}{18 \times 5.92693}\ \mu\text{F/km}$$

$$C = \frac{1}{106.6847} \approx 9.3734 \times 10^{-3}\ \mu\text{F/km} = 9.3734\text{ nF/km}$$

Total line-to-neutral capacitance over $250\text{ km}$:

$$C_{\text{total}} = 9.3734 \times 10^{-9}\text{ F/km} \times 250\text{ km} = 2.34335 \times 10^{-6}\text{ F} = 2.3434\ \mu\text{F}$$

Total shunt capacitive admittance ($Y$):

$$Y = j\omega C_{\text{total}} = j(2\pi \times 50)(2.34335 \times 10^{-6}) = j7.3619 \times 10^{-4}\text{ S} = 7.3619 \times 10^{-4}\angle 90^\circ\text{ S}$$

### 3. Receiving-End Phase Voltage and Current

Take receiving-end phase voltage $\vec{V}_R$ as the reference phasor:

$$V_R = \frac{132\text{ kV}}{\sqrt{3}} = 76.2102\angle 0^\circ\text{ kV} = 76210.2\angle 0^\circ\text{ V}$$

Receiving-end line/phase current:

$$I_R = \frac{S_R}{\sqrt{3}\, V_{L(R)}} = \frac{25 \times 10^6}{\sqrt{3} \times 132 \times 10^3} = \frac{25000}{228.6307} \approx 109.347\text{ A}$$

$$\vec{I}_R = 109.347\angle -36.87^\circ\text{ A} = 109.347(0.8 - j0.6) = 87.4776 - j65.6082\text{ A}$$

### 4. Solution Using Nominal $\pi$ Method

In the **nominal $\pi$ circuit**, half the shunt admittance ($\frac{Y}{2}$) is placed at each end of the series impedance $Z$:

$$\frac{Y}{2} = j3.68095 \times 10^{-4}\text{ S}$$

#### Step 1: Receiving-End Shunt Charging Current ($\vec{I}_{C1}$)

$$\vec{I}_{C1} = \vec{V}_R \left(\frac{Y}{2}\right) = (76210.2\angle 0^\circ)(j3.68095 \times 10^{-4}) = j28.0526\text{ A}$$

#### Step 2: Series Line Current ($\vec{I}_L$)

$$\vec{I}_L = \vec{I}_R + \vec{I}_{C1} = (87.4776 - j65.6082) + j28.0526 = 87.4776 - j37.5556\text{ A}$$

In polar form:

$$\vert{}\vec{I}_L\vert{} = \sqrt{87.4776^2 + (-37.5556)^2} \approx 95.198\text{ A}, \quad \angle \vec{I}_L = \tan^{-1}\left(\frac{-37.5556}{87.4776}\right) \approx -23.23^\circ$$

#### Step 3: Sending-End Phase Voltage ($\vec{V}_S$)

$$\vec{V}_S = \vec{V}_R + \vec{I}_L Z$$

$$\vec{I}_L Z = (95.198\angle -23.23^\circ)(97.077\angle 73.54^\circ) = 9241.5\angle 50.31^\circ\text{ V} = 5902.1 + j7111.1\text{ V}$$

$$\vec{V}_S = 76210.2 + (5902.1 + j7111.1) = 82112.3 + j7111.1\text{ V}$$

In polar form:

$$V_S = \vert{}\vec{V}_S\vert{} = \sqrt{82112.3^2 + 7111.1^2} \approx 82419.6\text{ V} = 82.42\text{ kV}$$

$$\delta = \angle \vec{V}_S = \tan^{-1}\left(\frac{7111.1}{82112.3}\right) \approx 4.95^\circ$$

Line-to-line sending-end voltage:

$$V_{L(S)} = \sqrt{3} \times 82.4196\text{ kV} \approx 142.75\text{ kV}$$

#### Step 4: Voltage Regulation (% Reg)

Using the general $ABCD$ parameter $A = 1 + \frac{YZ}{2}$:

$$A = 1 + (j3.68095 \times 10^{-4})(27.5 + j93.10) = 1 - 0.03427 + j0.01012 = 0.96573 + j0.01012$$

$$\vert{}A\vert{} = \sqrt{0.96573^2 + 0.01012^2} \approx 0.96578$$

- **Standard no-load receiving-end regulation ($V_{R0} = V_S / \vert{}A\vert{}$):**
    
    $$\%\text{ Regulation} = \frac{\frac{V_{L(S)}}{\vert{}A\vert{}} - V_{L(R)}}{V_{L(R)}} \times 100\% = \frac{\frac{142.75}{0.96578} - 132}{132} \times 100\% = \frac{147.81 - 132}{132} \times 100\% \approx 11.98\%$$
    
- _(Note: If defined simply as $\frac{V_{L(S)} - V_{L(R)}}{V_{L(R)}} \times 100\%$, it equals $\frac{142.75 - 132}{132} \times 100\% \approx 8.14\%$.)_
    

### 5. Solution Using Nominal $T$ Method (Alternative)

Using $ABCD$ parameters for the nominal $T$ model:

- $A = 1 + \frac{YZ}{2} = 0.96578\angle 0.60^\circ$
    
- $B = Z\left(1 + \frac{YZ}{4}\right) = (97.077\angle 73.54^\circ)(0.98288\angle 0.295^\circ) = 95.415\angle 73.84^\circ\ \Omega$
    
- $\vec{V}_S = A\vec{V}_R + B\vec{I}_R = (73598.3 + j771.3) + (10433.3\angle 36.97^\circ)$
    
- $\vec{V}_S = (73598.3 + 8336.1) + j(771.3 + 6274.2) = 81934.4 + j7045.5\text{ V} = 82.24\angle 4.91^\circ\text{ kV}$
    
- **$V_{L(S)} = \sqrt{3} \times 82.24\text{ kV} \approx 142.44\text{ kV}$**, **$\%\text{ Reg} \approx 11.73\%$** (or $7.91\%$ without $\vert{}A\vert{}$).
    

## OR: Q-2 (a) — $275\text{ kV}$ Transmission Line Power & Compensation

### 1. Given Data

- Nominal line-to-line voltage at both ends: $V_{L(S)} = V_{L(R)} = 275\text{ kV}$
    
- Line constants:
    
    - $A = 0.85\angle 5^\circ \implies \vert{}A\vert{} = 0.85,\ \alpha = 5^\circ$
        
    - $B = 200\angle 75^\circ\ \Omega \implies \vert{}B\vert{} = 200\ \Omega,\ \beta = 75^\circ$
        

### 2. Receiving-End Power Circle Equations (3-Phase)

For a 3-phase transmission line expressed in line-to-line voltages ($V_{L(S)}, V_{L(R)}$ in $\text{kV}$) and $B$ in $\Omega$, the 3-phase receiving-end active power $P_R$ ($\text{MW}$) and reactive power $Q_R$ ($\text{MVAR}$, lagging positive) are:

$$P_R = \frac{V_{L(S)} V_{L(R)}}{\vert{}B\vert{}} \cos(\beta - \delta) - \frac{\vert{}A\vert{} V_{L(R)}^2}{\vert{}B\vert{}} \cos(\beta - \alpha)$$

$$Q_R = \frac{V_{L(S)} V_{L(R)}}{\vert{}B\vert{}} \sin(\beta - \delta) - \frac{\vert{}A\vert{} V_{L(R)}^2}{\vert{}B\vert{}} \sin(\beta - \alpha)$$

Compute the constant base power terms for $V_{L(S)} = V_{L(R)} = 275\text{ kV}$:

$$\frac{V_{L(S)} V_{L(R)}}{\vert{}B\vert{}} = \frac{275 \times 275}{200} = \frac{75625}{200} = 378.125\text{ MVA}$$

$$\frac{\vert{}A\vert{} V_{L(R)}^2}{\vert{}B\vert{}} = 0.85 \times 378.125 = 321.40625\text{ MVA}$$

$$\beta - \alpha = 75^\circ - 5^\circ = 70^\circ$$

Substitute these constants into $P_R$ and $Q_R$:

$$P_R = 378.125 \cos(75^\circ - \delta) - 321.40625 \cos(70^\circ)$$

$$P_R = 378.125 \cos(75^\circ - \delta) - 321.40625(0.34202) = 378.125 \cos(75^\circ - \delta) - 109.927\text{ MW}$$

$$Q_R = 378.125 \sin(75^\circ - \delta) - 321.40625 \sin(70^\circ)$$

$$Q_R = 378.125 \sin(75^\circ - \delta) - 321.40625(0.93969) = 378.125 \sin(75^\circ - \delta) - 302.023\text{ MVAR}$$

### Part (a): Power at Unity Power Factor for $V_{L(S)} = V_{L(R)} = 275\text{ kV}$

At unity power factor ($\cos\phi_R = 1$), the receiving-end reactive power is $Q_R = 0\text{ MVAR}$:

$$0 = 378.125 \sin(75^\circ - \delta) - 302.023$$

$$\sin(75^\circ - \delta) = \frac{302.023}{378.125} = 0.79874$$

$$75^\circ - \delta = \sin^{-1}(0.79874) \approx 53.01^\circ$$

$$\delta = 75^\circ - 53.01^\circ = 21.99^\circ$$

Now substitute $75^\circ - \delta = 53.01^\circ$ into the $P_R$ equation:

$$P_R = 378.125 \cos(53.01^\circ) - 109.927$$

$$P_R = 378.125(0.60168) - 109.927 = 227.51 - 109.93 = 117.58\text{ MW}$$

- **Answer (a):** The line can deliver **$117.58\text{ MW}$** at unity power factor (at load angle $\delta = 21.99^\circ$).
    

### Part (b): Type and Rating of Compensation Equipment for $P_R = 150\text{ MW}$ (u.p.f.)

To deliver $P_R = 150\text{ MW}$ while keeping $V_{L(S)} = V_{L(R)} = 275\text{ kV}$:

1. Find the required load angle $\delta$ from the $P_R$ equation:
    
    $$150 = 378.125 \cos(75^\circ - \delta) - 109.927$$
    
    $$378.125 \cos(75^\circ - \delta) = 150 + 109.927 = 259.927$$
    
    $$\cos(75^\circ - \delta) = \frac{259.927}{378.125} = 0.68741$$
    
    $$75^\circ - \delta = \cos^{-1}(0.68741) \approx 46.57^\circ \implies \delta = 28.43^\circ$$
    
2. Find the total receiving-end reactive power $Q_R$ required by the line at this operating point:
    
    $$Q_R = 378.125 \sin(46.57^\circ) - 302.023$$
    
    $$Q_R = 378.125(0.72627) - 302.023 = 274.62 - 302.02 = -27.40\text{ MVAR}$$
    
3. Determine the compensation rating ($Q_C$): Since the load is at unity power factor ($Q_L = 0\text{ MVAR}$) and $Q_R = Q_L + Q_C$:
    
    $$Q_C = Q_R - Q_L = -27.40 - 0 = -27.40\text{ MVAR}$$
    
    A negative reactive power ($-27.40\text{ MVAR}$) means the compensator must **supply leading reactive power** (absorb lagging VARS) to boost and support the receiving-end voltage.
    

- **Answer (b):** Install a **shunt capacitor bank** (or over-excited synchronous condenser) rated at **$27.40\text{ MVAR}$ (leading)** at the receiving end.
    

### Part (c): Receiving-End Voltage Without Compensation for $P_R = 150\text{ MW}$ at u.p.f.

When the compensating equipment is removed, $Q_R = Q_L = 0\text{ MVAR}$ and $P_R = 150\text{ MW}$, while $V_{L(S)} = 275\text{ kV}$. Let $V_{L(R)} = V_R$ (line-to-line in $\text{kV}$):

From the general equations with $Q_R = 0$:

$$0 = \frac{275\, V_R}{200} \sin(75^\circ - \delta) - \frac{0.85\, V_R^2}{200} \sin(70^\circ)$$

Divide through by $\frac{V_R}{200}$ ($V_R \neq 0$):

$$275 \sin(75^\circ - \delta) = 0.85\, V_R \sin(70^\circ) \quad \text{--- (Equation 1)}$$

From the active power equation with $P_R = 150\text{ MW}$:

$$150 = \frac{275\, V_R}{200} \cos(75^\circ - \delta) - \frac{0.85\, V_R^2}{200} \cos(70^\circ)$$

Multiply both sides by $200$:

$$30000 + 0.85\, V_R^2 \cos(70^\circ) = 275\, V_R \cos(75^\circ - \delta) \quad \text{--- (Equation 2)}$$

Square and add **Equation 1** and **Equation 2** using $\sin^2(75^\circ - \delta) + \cos^2(75^\circ - \delta) = 1$:

$$(275\, V_R)^2 = \big(0.85\, V_R \sin 70^\circ\big)^2 + \big(30000 + 0.85\, V_R^2 \cos 70^\circ\big)^2$$

Substitute numerical trigonometric values ($\sin 70^\circ = 0.93969$, $\cos 70^\circ = 0.34202$):

- $275^2 = 75625$
    
- $0.85 \sin 70^\circ = 0.79874 \implies (0.79874)^2 = 0.63798$
    
- $0.85 \cos 70^\circ = 0.29072 \implies (0.29072)^2 = 0.08452$
    

Expand the equation:

$$75625\, V_R^2 = 0.63798\, V_R^2 + 9 \times 10^8 + 2(30000)(0.29072)\, V_R^2 + 0.08452\, V_R^4$$

$$75625\, V_R^2 = 0.63798\, V_R^2 + 9 \times 10^8 + 17443.2\, V_R^2 + 0.08452\, V_R^4$$

Rearrange into a quadratic equation in $V_R^2$:

$$0.08452\, (V_R^2)^2 - (75625 - 17443.84)\, V_R^2 + 9 \times 10^8 = 0$$

$$0.08452\, (V_R^2)^2 - 58181.16\, V_R^2 + 9 \times 10^8 = 0$$

Solve for $V_R^2$ using the quadratic formula:

$$V_R^2 = \frac{58181.16 \pm \sqrt{(-58181.16)^2 - 4(0.08452)(9 \times 10^8)}}{2(0.08452)}$$

$$V_R^2 = \frac{58181.16 \pm \sqrt{3.38505 \times 10^9 - 0.30427 \times 10^9}}{0.16904} = \frac{58181.16 \pm \sqrt{3.08078 \times 10^9}}{0.16904}$$

$$V_R^2 = \frac{58181.16 \pm 55504.77}{0.16904}$$

Taking the higher-voltage (stable operating) root:

$$V_R^2 = \frac{58181.16 + 55504.77}{0.16904} = \frac{113685.93}{0.16904} \approx 672538.6\text{ kV}^2$$

$$V_{L(R)} = \sqrt{672538.6} \approx 259.33\text{ kV}$$

_(Note: In standard textbook problems where $\alpha$ in $A = 0.85\angle 5^\circ$ is occasionally simplified to $0^\circ$ during circle derivation, $V_{L(R)}$ evaluates to $\approx 257.4\text{ kV}$; the exact value including $\angle 5^\circ$ is **$259.33\text{ kV}$**.)_

- **Answer (c):** Without compensating equipment, the receiving-end line voltage drops from $275\text{ kV}$ to **$259.33\text{ kV}$**.
## (a): Positive, Negative, and Zero Sequence Diagrams (18.4)

### 1. System Data & Base Selection

- **Chosen Base Values:**
    
    - Base MVA: $S_B = 100\text{ MVA}$
        
    - Base Voltage (LV generator sides, Buses 1 & 4): $V_{B,\text{LV}} = 11\text{ kV}$
        
    - Base Voltage (HV transmission line side, Buses 2 & 3): $V_{B,\text{HV}} = 11\text{ kV} \times \frac{220}{11} = 220\text{ kV}$
        

Since every equipment item in the table is already rated at **$100\text{ MVA}$** and its corresponding zone voltage ($11\text{ kV}$ or $220\text{ kV}$), all given p.u. reactances remain unchanged on the chosen system base:

| Equipment          | Rating             | X1 (p.u.) | X2 (p.u.) | X0 (p.u.) | Winding / Grounding Configuration                       |
| :----------------- | :----------------- | :-------- | :-------- | :-------- | :------------------------------------------------------ |
| **Generator G1**   | 100 MVA, 11 kV     | j0.25     | j0.25     | j0.05     | Solidly grounded Y                                      |
| **Generator G2**   | 100 MVA, 11 kV     | j0.20     | j0.20     | j0.05     | Grounded Y through Xn = j0.03 p.u.                      |
| **Transformer T1** | 100 MVA, 11/220 kV | j0.06     | j0.06     | j0.06     | Delta (Bus 1) / Solidly grounded Y (Bus 2)              |
| **Transformer T2** | 100 MVA, 11/220 kV | j0.07     | j0.07     | j0.07     | Solidly grounded Y (Bus 3) / Solidly grounded Y (Bus 4) |
| **Line 1**         | 100 MVA, 220 kV    | j0.10     | j0.10     | j0.30     | Parallel transmission line between Bus 2 & Bus 3        |
| **Line 2**         | 100 MVA, 220 kV    | j0.10     | j0.10     | j0.30     | Parallel transmission line between Bus 2 & Bus 3        |
## OR: Single Line-to-Ground (L-G) Fault on Phase $b$ at Bus 2

### 1. Thévenin Equivalent Sequence Impedances at Bus 2

#### A. Positive-Sequence Impedance ($Z_1$) at Bus 2

Looking into Bus 2 from the positive-sequence diagram:

- **Left branch (through $G_1$ and $T_1$):**
    
    $$Z_{1,\text{left}} = X_{G1,1} + X_{T1,1} = j0.25 + j0.06 = j0.31\text{ p.u.}$$
    
- **Right branch (through Lines $1 \parallel 2$, $T_2$, and $G_2$):**
    
    $$X_{\text{lines},1} = j0.10 \parallel j0.10 = j0.05\text{ p.u.}$$
    
    $$Z_{1,\text{right}} = X_{\text{lines},1} + X_{T2,1} + X_{G2,1} = j0.05 + j0.07 + j0.20 = j0.32\text{ p.u.}$$
    
- **Total Thévenin $Z_1$ at Bus 2:**
    
    $$Z_1 = Z_{1,\text{left}} \parallel Z_{1,\text{right}} = \frac{(j0.31)(j0.32)}{j0.31 + j0.32} = \frac{-0.0992}{j0.63} = j0.15746\text{ p.u.}$$
    

#### B. Negative-Sequence Impedance ($Z_2$) at Bus 2

Since $X_1 = X_2$ for every component in the network:

$$Z_2 = Z_1 = j0.15746\text{ p.u.}$$

#### C. Zero-Sequence Impedance ($Z_0$) at Bus 2

Looking into Bus 2 from the zero-sequence diagram:

- **Left branch ($T_1$ grounded-$Y$ shunt path to reference):**
    
    $$Z_{0,\text{left}} = X_{T1,0} = j0.06\text{ p.u.}$$
    
- **Right branch (through Lines $1 \parallel 2$, $T_2$, $G_2$, and $3X_n$):**
    
    $$X_{\text{lines},0} = j0.30 \parallel j0.30 = j0.15\text{ p.u.}$$
    
    $$Z_{0,\text{right}} = X_{\text{lines},0} + X_{T2,0} + X_{G2,0} + 3X_n = j0.15 + j0.07 + j0.05 + j0.09 = j0.36\text{ p.u.}$$
    
- **Total Thévenin $Z_0$ at Bus 2:**
    
    $$Z_0 = Z_{0,\text{left}} \parallel Z_{0,\text{right}} = \frac{(j0.06)(j0.36)}{j0.06 + j0.36} = \frac{-0.0216}{j0.42} = j0.05143\text{ p.u.}$$
    

### 2. Sequence Currents for an L-G Fault on Phase $b$

For a single line-to-ground fault on **phase $b$** (with $I_a = 0$, $I_c = 0$, and $V_b = 0$), the symmetrical components of the fault current are equal with respect to **phase $b$** as the reference phase:

$$I_{b1} = I_{b2} = I_{b0} = \frac{E_b}{Z_1 + Z_2 + Z_0}$$

Assuming standard pre-fault voltage $E_a = 1.0\angle 0^\circ\text{ p.u.}$, the pre-fault phase $b$ voltage is $E_b = 1.0\angle -120^\circ\text{ p.u.}$:

$$Z_1 + Z_2 + Z_0 = j0.15746 + j0.15746 + j0.05143 = j0.36635\text{ p.u.}$$

$$I_{b1} = I_{b2} = I_{b0} = \frac{1.0\angle -120^\circ}{0.36635\angle 90^\circ} = 2.7296\angle -210^\circ\text{ p.u.} = 2.7296\angle 150^\circ\text{ p.u.}$$

_(Note: If phase $b$ is taken as the phase-angle reference so that $E_b = 1.0\angle 0^\circ\text{ p.u.}$, then $I_{b1} = I_{b2} = I_{b0} = 2.7296\angle -90^\circ = -j2.7296\text{ p.u.}$; magnitudes are identical either way.)_

### 3. Fault Current in Per-Unit and Actual Amperes

#### A. Per-Unit Fault Current ($I_{fb}$)

$$I_{fb,\text{p.u.}} = 3\, I_{b1} = 3 \times (2.7296\angle 150^\circ) = 8.1889\angle 150^\circ\text{ p.u.}$$

_(or $8.1889\angle -90^\circ\text{ p.u.}$ with phase $b$ as $0^\circ$ reference; magnitude $= \mathbf{8.189\text{ p.u.}}$)_

Healthy phase currents at the fault point:

$$I_{fa} = 0\text{ p.u.}, \qquad I_{fc} = 0\text{ p.u.}$$

#### B. Base Current at Bus 2 ($220\text{ kV}$ Side) & Actual Fault Current

$$I_{\text{base, Bus 2}} = \frac{S_B}{\sqrt{3}\, V_{B,\text{HV}}} = \frac{100 \times 10^6}{\sqrt{3} \times 220 \times 10^3} = \frac{100000}{381.0512} \approx 262.432\text{ A}$$

Actual fault current magnitude:

$$\vert{}I_{fb}\vert{} = 8.1889 \times 262.432\text{ A} \approx \mathbf{2149.03\text{ A}} = \mathbf{2.149\text{ kA}}$$

$$\vec{I}_{fb} = 2149.03\angle 150^\circ\text{ A}$$

### 4. Line-to-Neutral Voltages at the Fault Point (Bus 2)

#### A. Sequence Voltages with Respect to Phase $b$

$$V_{b0} = -I_{b0} Z_0 = -(2.7296\angle 150^\circ)(0.05143\angle 90^\circ) = -0.14038\angle 240^\circ = 0.14038\angle 60^\circ\text{ p.u.}$$

$$V_{b2} = -I_{b2} Z_2 = -(2.7296\angle 150^\circ)(0.15746\angle 90^\circ) = -0.42980\angle 240^\circ = 0.42980\angle 60^\circ\text{ p.u.}$$

$$V_{b1} = E_b - I_{b1} Z_1 = 1.0\angle -120^\circ - 0.42980\angle 240^\circ = (1.0 - 0.42980)\angle -120^\circ = 0.57020\angle -120^\circ\text{ p.u.}$$

#### B. Phase-to-Neutral Voltages ($V_a, V_b, V_c$) in p.u. and kV

Base line-to-neutral voltage at Bus 2 ($220\text{ kV}$):

$$V_{\text{base (L-N)}} = \frac{220\text{ kV}}{\sqrt{3}} \approx 127.017\text{ kV}$$

Using phase $b$ as the reference phase ($a = 1\angle 120^\circ$, $a^2 = 1\angle 240^\circ$):

1. **Faulted Phase $b$ to Neutral Voltage ($V_b$):**
    
    $$V_b = V_{b0} + V_{b1} + V_{b2} = 0.14038\angle 60^\circ + 0.57020\angle -120^\circ + 0.42980\angle 60^\circ = \mathbf{0\text{ p.u.}} = \mathbf{0\text{ kV}}$$
    
2. **Phase $c$ to Neutral Voltage ($V_c$, leading $b$ by $120^\circ$, i.e., $a^2$ position from $b$):**
    
    $$V_c = V_{b0} + a^2 V_{b1} + a V_{b2}$$
    
    - $V_{b0} = 0.14038\angle 60^\circ = 0.07019 + j0.12157$
        
    - $a^2 V_{b1} = (1\angle 240^\circ)(0.57020\angle -120^\circ) = 0.57020\angle 120^\circ = -0.28510 + j0.49381$
        
    - $a V_{b2} = (1\angle 120^\circ)(0.42980\angle 60^\circ) = 0.42980\angle 180^\circ = -0.42980 + j0$
        
    
    Sum in rectangular form:
    
    $$V_c = (0.07019 - 0.28510 - 0.42980) + j(0.12157 + 0.49381 + 0) = -0.64471 + j0.61538\text{ p.u.}$$
    
    In polar form:
    
    $$\vert{}V_c\vert{} = \sqrt{(-0.64471)^2 + (0.61538)^2} = \sqrt{0.41565 + 0.37869} = \sqrt{0.79434} \approx \mathbf{0.8913\text{ p.u.}}$$
    
    $$\angle V_c = \tan^{-1}\left(\frac{0.61538}{-0.64471}\right) \approx \mathbf{136.33^\circ}$$
    
    In actual kV:
    
    $$V_c = 0.8913\angle 136.33^\circ \times 127.017\text{ kV} = \mathbf{113.21\angle 136.33^\circ\text{ kV}}$$
    
3. **Phase $a$ to Neutral Voltage ($V_a$, leading $c$ by $120^\circ$, i.e., $a$ position from $b$):**
    
    $$V_a = V_{b0} + a V_{b1} + a^2 V_{b2}$$
    
    - $V_{b0} = 0.14038\angle 60^\circ = 0.07019 + j0.12157$
        
    - $a V_{b1} = (1\angle 120^\circ)(0.57020\angle -120^\circ) = 0.57020\angle 0^\circ = 0.57020 + j0$
        
    - $a^2 V_{b2} = (1\angle 240^\circ)(0.42980\angle 60^\circ) = 0.42980\angle 300^\circ = 0.21490 - j0.37222$
        
    
    Sum in rectangular form:
    
    $$V_a = (0.07019 + 0.57020 + 0.21490) + j(0.12157 + 0 - 0.37222) = 0.85529 - j0.25065\text{ p.u.}$$
    
    In polar form:
    
    $$\vert{}V_a\vert{} = \sqrt{(0.85529)^2 + (-0.25065)^2} = \sqrt{0.73152 + 0.06283} = \sqrt{0.79435} \approx \mathbf{0.8913\text{ p.u.}}$$
    
    $$\angle V_a = \tan^{-1}\left(\frac{-0.25065}{0.85529}\right) \approx \mathbf{-16.33^\circ}$$
    
    In actual kV:
    
    $$V_a = 0.8913\angle -16.33^\circ \times 127.017\text{ kV} = \mathbf{113.21\angle -16.33^\circ\text{ kV}}$$
    > 2023, 2022 -- papers remaining
