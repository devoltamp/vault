### ref.
---
- https://ctms.engin.umich.edu/CTMS/index.php?example=Introduction&section=ControlRootLocus
- https://inc.kmutt.ac.th/~sudchai.boo/Teaching/inc341s/slide.html -- adv
- https://mechfamily-ju.com/storage/images/files/file_17314308026pQTy.pdf -- pn. 138
### remaining topics
---
- freq. responce anal.
- [bode plots](https://share.gemini.google/bAPwjIPNGIZv)
- polar plots
- ? nyquist plots -- 37 page pdf, all above topics
- state space -- SI, SM, MI, MO
- PID
### papers
---
[2026](https://bvmengineering.ac.in/Exam%20papers/SUMMER%202026/3EE09.PDF), [2025](https://bvmengineering.ac.in/Exam%20papers/SUMMER%202025/3EE09.PDF), [2024](https://bvmengineering.ac.in/Exam%20papers/AY2023-24/SUMMER%202024/3EE09.pdf), [2023](https://bvmengineering.ac.in/Exam%20papers/AY2022-23/SUMMER%202023/3EE09.pdf), [2022](https://bvmengineering.ac.in/Exam%20papers/AY2021-22/SUMMER%202022/3EE09.pdf)
### 1. Fundamentals of Thermal Systems (Page 1)

#### Core Heat Transfer Relationship

The notes start with the basic rate relation for heat transfer:

$$q = K\,\Delta\theta$$

- $q$: Heat flow rate (energy per unit time, e.g., $\text{kcal/s}$, $\text{J/s}$, or $\text{Btu/hr}$). (Note: in later pages, heat flow rate is also written as $h$).
    
- $\Delta\theta$: Temperature difference (written as $D\theta$ in the notes).
    
- $K$: Heat transfer coefficient / conductance-like factor.
    

#### Modes of Heat Transfer (Missing Details)

The notes list two expressions for $K$:

1. **Conduction:**
    
    $$K = \frac{kA}{\Delta x}$$
    
    - **Missing info:** $k$ is the **thermal conductivity** of the material, $A$ is the **cross-sectional area** perpendicular to heat flow, and $\Delta x$ is the **thickness/path length** in the direction of heat transfer.
        
2. **Convection:**
    
    $$K = h_{\text{conv}}A$$
    
    - **Missing info:** In the notes this is written as $HA$ (using capital $H$ for convective heat transfer coefficient—careful not to confuse it with heat flow rate $h$ used later!). $A$ is the surface area exposed to the fluid. _(Radiation is a third mode, often linearized for small $\Delta\theta$ as $K_{\text{rad}} = h_{\text{rad}}A$, though omitted here)._
        

#### Thermal Resistance ($R$) — Section `4.4.1`

Thermal resistance is defined as the ratio of a change in temperature difference to the change in heat flow rate:

$$R = \frac{d(\Delta\theta)}{dq}$$

For a linear/constant-coefficient approximation:

$$R \approx \frac{\Delta\theta}{q} = \frac{1}{K}$$

- **Missing info & units:** If $q$ is in $\text{kcal/s}$ and $\theta$ is in $^\circ\text{C}$ (or $\text{K}$), then $R$ has units of $\frac{^\circ\text{C}}{\text{kcal/s}}$ (or $\frac{^\circ\text{C}\cdot\text{s}}{\text{kcal}}$). Also clarify the arrow near $1/K = R$: thermal resistance is the **reciprocal** of the heat transfer coefficient $K$ (for a simple lumped/linearized element).
    

#### Thermal Capacitance ($C$)

Thermal capacitance measures how much heat is stored in a body per unit change in temperature:

$$C = \frac{\text{change in heat stored}}{\text{change in temperature}} = \frac{dq}{d\theta}$$

- **Missing info:** In the notes, the denominator on page 1 is slightly cut off/abbreviated as `// temp`. For a homogeneous body of mass $m$ and specific heat $c$ (or $C_p$), **heat stored** is $Q_{\text{stored}} = mc\theta$, so:
    
    $$C = mc$$
    
    (Units: e.g., $\text{kcal}/^\circ\text{C}$ or $\text{J/K}$).
    

### 2. Dynamic Heat Balance & Mathematical Model (Pages 2–3)

#### Connecting Capacitance to Rate of Change

Page 2 writes:

$$C = \frac{q}{\frac{d\theta}{dt}} \implies q = C\,\frac{d\theta}{dt}$$

- **Missing info (Crucial distinction):** Be careful with the symbol $q$ here! In $q = C\frac{d\theta}{dt}$, $q$ represents the **net rate of heat accumulation/storage** in the system ($\frac{dQ_{\text{stored}}}{dt}$), _not_ necessarily the inlet heat flow rate alone. Specifically:
    
    $$\text{Rate of heat accumulation} = (\text{Rate of heat in}) - (\text{Rate of heat out}) + (\text{Rate of heat generation})$$
    

#### Stirred Tank / Heater Example (Page 2 Sketch)

The diagram shows a tank/mixer with a heater, an inlet stream ("child" — likely a typo/misreading of **"cold"** or **"inlet"**), an outlet ("hot" / exit stream), and an insulated bottom ("no heat is exchanged" through the base).

Let's define the variables clearly (filling in the gaps from page 2–3):

- $\theta_i(t)$: Inlet fluid temperature.
    
- $\theta(t)$ (written $\theta_o$ in one line on page 2): Tank / mixed fluid temperature (also assumed equal to outlet temperature for a well-mixed tank).
    
- $m$: Mass of liquid in the tank (assumed constant).
    
- $c$: Specific heat of the liquid (assumed constant).
    
- $w$ (or $\dot{m}$): Mass flow rate through the tank — **missing in the notes**, though a coefficient $\alpha$ appears in $h_o = \alpha c \theta$!
    
    - Specifically, if mass flow rate is $w$ (mass/time), then heat carried out per unit time is $h_o = w c \theta$ (so $\alpha = w$ if $h_o = \alpha c \theta$).
        
- $h_i(t)$: Rate of heat input (e.g., from a heater or inlet enthalpy reference). Using deviation variables around steady state is standard in control theory.
    

#### Step-by-Step Derivation of the ODE & Transfer Function (Page 3)

The notes show:

1. **Energy balance:**
    
    $$C\frac{d\theta}{dt} = h_i - h_o$$
    
    (Note: on page 3, $h_o$ is written as $h_\theta$, meaning outlet heat rate as a function of $\theta$).
    
2. **Expressing $h_o$ using thermal resistance $R$ (Missing intermediate step):** Near steady state (or using linearized resistance $R = \frac{1}{\alpha c}$), the outlet heat flow rate relative to a reference/ambient temperature $\theta_{\text{ref}}$ is:
    
    $$h_o - \bar{h}_o = \frac{\theta - \bar{\theta}}{R}$$
    
    In **deviation variables** (let $H_i = h_i - \bar{h}_i$, $\Theta_i = \theta_i - \bar{\theta}_i$, and $\Theta = \theta - \bar{\theta}$):
    
    $$C\frac{d\Theta}{dt} = H_i - \frac{\Theta}{R}$$
    
    Multiplying through by $R$ gives the first-order linear ODE shown in the notes:
    
    $$RC\frac{d\Theta}{dt} + \Theta = R\,H_i$$
    
3. **Time constant ($\tau$):**
    
    $$\tau = RC = \frac{1}{\alpha c}(mc) = \frac{m}{\alpha}$$
    
    (The notes write this with a capital $T$; in process control, $\tau$ is standard so it isn't confused with temperature).
    
4. **Laplace Transform & Transfer Functions (Missing intermediate steps):** Taking the Laplace transform assuming zero initial deviation ($\Theta(0) = 0$):
    
    $$(RCs + 1)\Theta(s) = R\,H_i(s)$$
    
    - **Transfer function from heat input $H_i(s)$ to temperature $\Theta(s)$:**
        
        $$\frac{\Theta(s)}{H_i(s)} = \frac{R}{RCs + 1}$$
        
    - **Transfer function from inlet temperature $\Theta_i(s)$ to temperature $\Theta(s)$** (when heat enters via a stream of flow rate $w$ with specific heat $c$, so $H_i = wc\Theta_i$ and $R = \frac{1}{wc}$, meaning $wcR = 1$):
        
        $$\frac{\Theta(s)}{\Theta_i(s)} = \frac{1}{RCs + 1}$$
        
        (This explains why the notes transition from $\frac{R}{RCs+1}$ to $\frac{\Theta(s)}{\Theta_i(s)} = \frac{1}{RCs+1}$).
        

#### Block Diagram (Page 3)

The block diagram at the bottom of page 3 represents a first-order feedback loop around an integrator $\frac{1}{RCs}$:

- **Missing clarity:** In standard block diagram form, if the summing junction has $\Theta_i(s)$ entering with a `$+$` sign and the feedback path is $\Theta(s)$ (or $1$ in the feedback path feeding back $\Theta(s)$ into a `$-$` port), the closed-loop transfer function is:
    
    $$\frac{\frac{1}{RCs}}{1 + \frac{1}{RCs}} = \frac{1}{RCs + 1}$$
    
    Check the signs in your notebook sketch carefully: for negative feedback yielding $\frac{1}{RCs + 1}$, the loop around $\frac{1}{RCs}$ must subtract $\Theta(s)$ at the summing junction (or have gain $1$ in the feedback branch).
    

### 3. Examples `4.9` and `4.10` (Page 4)

#### Example `4.9`: Thermometer Dynamics

The notes show:

- $C\frac{d\theta}{dt} = h$ (where $h$ is net heat flow into the thermometer bulb).
    
- Thermal resistance between surroundings at temperature $\theta_i$ and thermometer at temperature $\theta$:
    
    $$R = \frac{\Delta\theta}{h} \implies h = \frac{\theta_i - \theta}{R}$$
    
- **Missing steps to reach the transfer function:**
    
    1. Substitute $h$ into the energy balance:
        
        $$C\frac{d\theta}{dt} = \frac{\theta_i - \theta}{R}$$
        
    2. Multiply by $R$ and write in deviation variables ($\Theta = \theta - \theta_s$, $\Theta_i = \theta_i - \theta_s$):
        
        $$RC\frac{d\Theta}{dt} + \Theta = \Theta_i$$
        
    3. Take the Laplace transform (with zero initial condition):
        
        $$\frac{\Theta(s)}{\Theta_i(s)} = \frac{1}{RCs + 1}$$
        
        (This is why the notes remark `"same shit"`—a thermometer is mathematically a first-order lag just like the stirred tank!).
        

#### Example `4.10`: Air Heating / Inlet-Outlet Deviation Variables

The notes begin decomposing total variables into **steady-state + deviation**:

- $\bar{\theta}_i + \theta_i$ (inlet temperature = steady-state inlet + deviation)
    
- $\bar{H} + h$ (heat rate = steady-state heat rate + deviation)
    
- $\bar{\theta}_o + \theta$ (outlet/system temperature = steady-state outlet + deviation)
    
- $\bar{\theta}_i, \bar{\theta}_o$ labeled as **steady state inlet & outlet**.
    
- **Missing continuation of Example `4.10`:**
    
    1. Write the unsteady energy balance using total variables:
        
        $$C\frac{d(\bar{\theta}_o + \theta)}{dt} = (\bar{H} + h_{\text{in}}) - h_{\text{out}}(\bar{\theta}_o + \theta)$$
        
    2. Since $\bar{\theta}_o$ is constant, $\frac{d\bar{\theta}_o}{dt} = 0$, so the left side simplifies to $C\frac{d\theta}{dt}$.
        
    3. Subtract the steady-state balance ($\bar{H}_{\text{in}} - \bar{h}_{\text{out}} = 0$) and linearize around steady state to obtain a first-order transfer function relating outlet temperature deviation $\Theta_o(s)$ to either heat input deviation $H(s)$ or inlet temperature deviation $\Theta_i(s)$.

### root locus
#### ex.
$$G(s) = \frac{k(s+3)}{(s+1)(s+2)}$$
where the two closed-loop poles move in the $s$-plane as gain $k$ increases from $0$ to $\infty$.
##### find poles, zeros & no. branches;
- **Open-Loop Poles ($k = 0$ points):** Set the denominator to zero: $(s+1)(s+2) = 0 \implies s = -1, -2$.
    
    - Count of poles: **$n = 2$**.
        
    - On the diagram, these are marked with blue **$\times$** symbols at $-1$ and $-2$. Both branches start here when $k = 0$.
        
- **Open-Loop Zeros ($k = \infty$ points):** Set the numerator to zero: $s + 3 = 0 \implies s = -3$.
    
    - Count of finite zeros: **$m = 1$**.
        
    - On the diagram, this is marked with a solid blue circle **$\bullet$** at $-3$.
        
- **Number of Branches:** Equal to $n = 2$. Because there is only $m = 1$ finite zero, **1 branch will end at $s = -3$** and the remaining **$n - m = 1$ branch will travel to $-\infty$** as $k \to \infty$.
##### asymptotes and centroid;
Asymptotes tell us the straight-line direction that branches take when heading to infinity ($s \to \infty$):

- **Number of Asymptotes:** $n - m = 2 - 1 = 1$.
    
- **Angle of Asymptote ($\theta$):**
    
    $$\theta = \frac{(2q + 1)\pi}{n - m} = \frac{(2(0) + 1)\pi}{1} = \pi \text{ radians } (180^\circ)$$
    
    An angle of $180^\circ$ simply points straight left along the negative real axis toward $-\infty$.
    
- **Centroid ($\sigma$):**
    
    $$\sigma = \frac{\sum \text{poles} - \sum \text{zeros}}{n - m} = \frac{(-1 + (-2)) - (-3)}{2 - 1} = \frac{-3 + 3}{1} = 0$$
    
    (Note: Since there is only 1 asymptote and it lies directly on the negative real axis, the centroid $\sigma = 0$ doesn't create an off-axis line—it just confirms the single infinite branch goes straight along the real axis to $-\infty$.)
##### root locus on the real axis;
Walk along the real axis from right ($+\infty$) to left ($-\infty$) and count how many poles + zeros lie **to the right** of your test point. If the count is **odd**, that segment is part of the root locus:

- **Right of $-1$ (from $-1$ to $+\infty$):** $0$ singularities to the right (Even) $\rightarrow$ **Not** on locus.
    
- **Between $-1$ and $-2$:** $1$ pole ($-1$) to the right (**Odd**) $\rightarrow$ **On the root locus**.
    
- **Between $-2$ and $-3$:** $2$ poles ($-1, -2$) to the right (Even) $\rightarrow$ **Not** on locus.
    
- **Left of $-3$ (from $-3$ to $-\infty$):** $2$ poles + $1$ zero = $3$ singularities to the right (**Odd**) $\rightarrow$ **On the root locus**.
##### imaginary-axis crossing ($j\omega$-Axis)
First, find the closed-loop characteristic equation $1 + G(s)H(s) = 0$:

$$1 + \frac{k(s+3)}{(s+1)(s+2)} = 0 \implies (s+1)(s+2) + k(s+3) = 0$$

$$s^2 + 3s + 2 + ks + 3k = 0 \implies s^2 + (k + 3)s + (2 + 3k) = 0$$

Building the Routh table for this quadratic:

| **Row**   | **Col 1** | **Col 2** |
| --------- | --------- | --------- |
| **$s^2$** | $1$       | $2 + 3k$  |
| **$s^1$** | $k + 3$   | $0$       |
| **$s^0$** | $2 + 3k$  | $0$       |
For stability, all first-column terms must be $> 0$:

- $k + 3 > 0 \implies k > -3$
    
- $2 + 3k > 0 \implies k > -\frac{2}{3} \approx -0.66$
    

Because our root locus is drawn for **$k \ge 0$**, and $k$ is always greater than $-0.66$, the $s^1$ row ($k+3$) never becomes zero for any $k \ge 0$. Thus, **the root locus never crosses the imaginary axis**—the system is stable for all $k > 0$.
##### break-away and break-In points
On the real axis, we have two branches starting at $-1$ and $-2$ moving toward each other. They must collide and leave the real axis (**break-away**), swing around the complex plane, and re-enter the real axis to the left of $-3$ (**break-in**).

1. Express $k$ as a function of $s$ from the characteristic equation:
    
    $$k = -\frac{s^2 + 3s + 2}{s + 3}$$
    
2. Differentiate using the quotient rule and set $\frac{dk}{ds} = 0$:
    
    $$\frac{dk}{ds} = -\frac{(2s + 3)(s + 3) - (s^2 + 3s + 2)(1)}{(s + 3)^2} = 0$$
    
    $$(2s^2 + 9s + 9) - (s^2 + 3s + 2) = 0$$
    
    $$s^2 + 6s + 7 = 0$$
    
3. Solve using the quadratic formula:
    
    $$s = \frac{-6 \pm \sqrt{36 - 28}}{2} = -3 \pm \sqrt{2} \approx -3 \pm 1.414$$
    
    - $s_1 = -3 + 1.414 = -1.586 \approx \mathbf{-1.59}$ (lies between $-1$ and $-2$ $\rightarrow$ **valid break-away point**)
        
    - $s_2 = -3 - 1.414 = -4.414 \approx \mathbf{-4.41}$ (lies between $-3$ and $-\infty$ $\rightarrow$ **valid break-in point**)
        
4. Plugging these back into $k = -\frac{s^2 + 3s + 2}{s + 3}$ gives positive gains $k = 0.17$ at $s = -1.59$ and $k = 5.83$ at $s = -4.41$, confirming both are valid.
##### symmetry & complex angles;
- **Symmetry:** The upper half and lower half of the plot are mirror images across the $\sigma$ (real) axis.
    
- **Angles of Departure/Arrival:** Both open-loop poles ($-1, -2$) and the zero ($-3$) lie purely on the real axis—there are no complex poles or zeros, so no departure/arrival angle calculations are needed.
    > whenever a system has **two real poles and one real zero** (and the zero is not between the two poles), the complex portion of the root locus is always an exact circle -- just take it as it is
    
![[Figure_1.png]]

## sol'n of old papers
### Q.2 (b) Mathematical Modeling and Block Diagram of a Thermal System

#### 1. Basic Thermal Definitions & Quantities

To model a thermal system analogous to an electrical or fluid system, we define:

- **Thermal Capacitance ($C$):** The ability of a body/medium to store thermal energy. For a change in temperature $\Delta T$, the stored heat is:
    
    $$Q_s = C \cdot \Delta T$$
    
    where $C = m \cdot c_p$ ($m$ = mass, $c_p$ = specific heat capacity), typically in $\text{J}/^\circ\text{C}$ (or $\text{kcal}/^\circ\text{C}$).
    
- **Thermal Resistance ($R$):** The opposition to heat flow across a medium or boundary between two temperatures $T_1$ and $T_2$. By Fourier's/Newton's heat transfer analogy (ignoring radiation nonlinearity around an operating point):
    
    $$q = \frac{T_1 - T_2}{R}$$
    
    where $q$ is the rate of heat flow ($\text{J/s}$ or $\text{W}$), and $R$ has units of $^\circ\text{C}/\text{W}$ (or $^\circ\text{C}\cdot\text{s}/\text{J}$).
    
- **Thermal Heat Source ($q_i$):** Rate of heat input into the system (e.g., from a heater, combustion, or inflow).
    

#### 2. Governing Differential Equation (Single-Capacity System)

Consider a single-capacity thermal system (such as a stirred tank or a body of uniform temperature $T$) with:

- $q_i(t)$ = rate of heat supplied to the system
    
- $q_o(t)$ = rate of heat lost/transferred out to the surroundings at ambient temperature $T_a$
    
- $T(t)$ = temperature of the system above a reference datum (often taken as deviation $\theta(t) = T(t) - T_a$)
    

By conservation of energy, the net rate of heat accumulation equals heat input minus heat output:

$$\text{Rate of heat stored} = q_i(t) - q_o(t)$$

Since stored heat is $Q_s(t) = C \cdot \theta(t)$, differentiating with respect to time gives:

$$C \frac{d\theta(t)}{dt} = q_i(t) - q_o(t)$$

If heat loss to the ambient medium (at reference temperature $0$ in deviation variables) occurs through thermal resistance $R$:

$$q_o(t) = \frac{\theta(t)}{R}$$

Substituting $q_o(t)$ into the energy balance yields the first-order linear differential equation:

$$C \frac{d\theta(t)}{dt} + \frac{1}{R}\theta(t) = q_i(t)$$

Multiplying through by $R$:

$$R C \frac{d\theta(t)}{dt} + \theta(t) = R \, q_i(t)$$

Define the **thermal time constant** $\tau = R C$. Thus:

$$\tau \frac{d\theta(t)}{dt} + \theta(t) = R \, q_i(t)$$

#### 3. Transfer Function in the Laplace Domain

Assuming zero initial conditions ($\theta(0^-) = 0$), take the Laplace transform of both sides:

$$\tau s \, \Theta(s) + \Theta(s) = R \, Q_i(s)$$

$$\Theta(s)(\tau s + 1) = R \, Q_i(s)$$

The transfer function relating heat input $Q_i(s)$ to temperature deviation $\Theta(s)$ is:

$$G(s) = \frac{\Theta(s)}{Q_i(s)} = \frac{R}{\tau s + 1} = \frac{R}{R C s + 1}$$

#### 4. Block Diagram Representation

From the relation:

$$\Theta(s) = \frac{1}{C s}\Big[Q_i(s) - Q_o(s)\Big] \quad \text{and} \quad Q_o(s) = \frac{1}{R}\Theta(s)$$

We can draw the functional block diagram as a negative feedback loop (internal thermal feedback):
```c
Q_i(s)                    Q_s(s) = Q_i(s) - Q_o(s)          Θ(s)
  Input ────────► ( + ) ───────────────────────────────────► [  1 / (Cs)  ] ──────► Output
                    ▲                                                 │
                    │ (-)                                             │
                    │                                                 ▼
                    └─────────────────────── [   1 / R    ] ◄─────────┘
                                                  Q_o(s)
```
or
```c
Q_i(s) ────────► [   R / (τs + 1)   ] ────────► Θ(s)
```

### Q.2 (c)

#### Part (i): Thermometer Time Constant and Ramp Steady-State Error

##### Step 1: Find the Time Constant ($\tau$)

For a first-order system subjected to a unit step input, the normalized response is:

$$y(t) = 1 - e^{-t/\tau}$$

We are given:

- At $t = 1\text{ minute}$, the response reaches $98\%$ of the step input: $y(1) = 0.98$.
    

Substitute into the equation:

$$0.98 = 1 - e^{-1/\tau}$$

$$e^{-1/\tau} = 1 - 0.98 = 0.02$$

Take the natural logarithm on both sides:

$$-\frac{1}{\tau} = \ln(0.02) \approx -3.912023$$

$$\tau = \frac{1}{3.912023} \approx \mathbf{0.2556\text{ minutes}} \quad (\text{or } \approx \mathbf{15.34\text{ seconds}})$$

##### Step 2: Steady-State Error for a Ramp Input

The water temperature changes gradually at a constant rate (a **ramp input**):

- Slope / rate of change: $A = 10^\circ\text{C/min}$ (written as $10^0$ per minute in the problem statement).
    

For a first-order system with transfer function:

$$G(s) = \frac{1}{\tau s + 1}$$

The error transfer function for a unity-feedback representation (or comparison between true input temperature $r(t) = A t$ and measured output temperature $y(t)$) is:

$$E(s) = R(s) - Y(s) = \left[1 - G(s)\right] R(s)$$

For a ramp input $r(t) = A t$, its Laplace transform is:

$$R(s) = \frac{A}{s^2}$$

Therefore:

$$E(s) = \left(1 - \frac{1}{\tau s + 1}\right)\frac{A}{s^2} = \left(\frac{\tau s}{\tau s + 1}\right)\frac{A}{s^2} = \frac{A \tau}{s(\tau s + 1)}$$

Apply the **Final Value Theorem**:

$$e_{ss} = \lim_{s \to 0} s \, E(s) = \lim_{s \to 0} s \cdot \frac{A \tau}{s(\tau s + 1)} = \frac{A \tau}{0 + 1} = A \tau$$

Substitute $A = 10^\circ\text{C/min}$ and $\tau \approx 0.2556\text{ min}$:

$$e_{ss} = 10 \times 0.2556 \approx \mathbf{2.556^\circ\text{C}} \quad (\text{or } \approx \mathbf{2.56^\circ\text{C}})$$

_(Physically, because the thermometer lags behind a steadily rising temperature, it reads about $2.56^\circ\text{C}$ lower than the actual water temperature in steady state.)_

#### Part (ii): Steady-State Error in a Unity Feedback System

Consider a standard **unity feedback control system**:
```c
R(s)          E(s)                       Y(s)
  ───► ( + ) ─────────► [   G(s)   ] ─────────► ───► Output
         ▲                                    │
         │ (-)                                │
         └────────────────────────────────────┘
```
Here:

- $R(s)$ = Reference input
    
- $Y(s)$ = Controlled output
    
- $H(s) = 1$ (unity feedback path)
    
- $E(s) = R(s) - Y(s)$ = Actuating / tracking error
    

##### 1. Error Transfer Function

Since $Y(s) = G(s) E(s)$ and $E(s) = R(s) - G(s) E(s)$:

$$E(s)\big[1 + G(s)\big] = R(s) \implies E(s) = \frac{R(s)}{1 + G(s)}$$

By the **Final Value Theorem**, assuming $s E(s)$ has no poles in the right half-plane or on the imaginary axis (except possibly at the origin when evaluating limits properly, i.e., the closed-loop system is stable):

$$e_{ss} = \lim_{t \to \infty} e(t) = \lim_{s \to 0} s \, E(s) = \lim_{s \to 0} \frac{s R(s)}{1 + G(s)}$$

##### 2. System Type and Static Error Constants

Let the open-loop transfer function be written in pole-zero form:

$$G(s) = \frac{K \prod_{m=1}^{M}(s + z_m)}{s^N \prod_{n=1}^{P}(s + p_n)}$$

where **$N$ is the "Type" of the system** (number of pure integrators / poles at the origin, $s = 0$).

We define three **static error constants**:

1. **Position error constant ($K_p$):**
    
    $$K_p = \lim_{s \to 0} G(s)$$
    
2. **Velocity error constant ($K_v$):**
    
    $$K_v = \lim_{s \to 0} s \, G(s)$$
    
3. **Acceleration error constant ($K_a$):**
    
    $$K_a = \lim_{s \to 0} s^2 G(s)$$
##### 3. Steady-State Error for Standard Test Inputs

| **Input Type** | **Time Function r(t)**          | **Laplace Transform R(s)** | **Steady-State Error Formula ess​** | **Type 0**           | **Type 1**       | **Type 2**       |
| -------------- | ------------------------------- | -------------------------- | ----------------------------------- | -------------------- | ---------------- | ---------------- |
| **Step**       | $A \cdot u(t)$                  | $\dfrac{A}{s}$             | $\dfrac{A}{1 + K_p}$                | $\dfrac{A}{1 + K_p}$ | $0$              | $0$              |
| **Ramp**       | $A \cdot t \cdot u(t)$          | $\dfrac{A}{s^2}$           | $\dfrac{A}{K_v}$                    | $\infty$             | $\dfrac{A}{K_v}$ | $0$              |
| **Parabolic**  | $\dfrac{1}{2} A t^2 \cdot u(t)$ | $\dfrac{A}{s^3}$           | $\dfrac{A}{K_a}$                    | $\infty$             | $\infty$         | $\dfrac{A}{K_a}$ |
**Key Takeaways:**

- Increasing the **system type** ($N$) reduces steady-state error for higher-order inputs, though adding poles at the origin tends to reduce relative stability/phase margin.
    
- Increasing the **loop gain** ($K$) reduces finite steady-state error ($e_{ss}$ decreases), subject to stability limits.
### Q.2 (d) Stability Range for $K$ Using Routh-Hurwitz Criterion

Given the characteristic equation:

$$s^4 + K s^3 + s^2 + s + 1 = 0$$

#### Step 1: Construct the Routh Array

The degree of the polynomial is $n = 4$. The rows for $s^4$ and $s^3$ are populated directly from alternating coefficients:

| **Row**   | **Col 1** | **Col 2** | **Col 3** |
| --------- | --------- | --------- | --------- |
| **$s^4$** | $1$       | $1$       | $1$       |
| **$s^3$** | $K$       | $1$       | $0$       |
| **$s^2$** | $b_1$     | $b_2$     | $0$       |
| **$s^1$** | $c_1$     | $0$       | $0$       |
| **$s^0$** | $d_1$     | $0$       | $0$       |
#### Step 2: Calculate the Remaining Row Entries

##### Row $s^2$:

$$b_1 = \frac{(K)(1) - (1)(1)}{K} = \frac{K - 1}{K}$$

$$b_2 = \frac{(K)(1) - (1)(0)}{K} = 1$$
##### Row $s^1$:

$$c_1 = \frac{b_1(1) - K(b_2)}{b_1} = \frac{\left(\frac{K - 1}{K}\right)(1) - K(1)}{\frac{K - 1}{K}}$$

Simplify the numerator:

$$\frac{K - 1}{K} - K = \frac{K - 1 - K^2}{K} = \frac{-(K^2 - K + 1)}{K}$$

Divide by $b_1 = \frac{K - 1}{K}$:

$$c_1 = \frac{-(K^2 - K + 1) / K}{(K - 1) / K} = -\frac{K^2 - K + 1}{K - 1} = \frac{K^2 - K + 1}{1 - K}$$

##### Row $s^0$:

$$d_1 = \frac{c_1(b_2) - b_1(0)}{c_1} = b_2 = 1$$
#### Step 3: Apply the Routh-Hurwitz Stability Condition

For a system to be **strictly stable** (all roots in the open left half-plane, $\text{Re}(s) < 0$), **all elements in the first column of the Routh array must have the same sign** (all positive, since the $s^4$ entry is $+1$ and the $s^0$ entry is $+1$):

1. From $s^3$:
    
    $$K > 0$$
    
2. From $s^2$:
    
    $$b_1 = \frac{K - 1}{K} > 0$$
    
    Since $K > 0$, the numerator must be positive:
    
    $$K - 1 > 0 \implies K > 1$$
    
3. From $s^1$:
    
    $$c_1 = \frac{K^2 - K + 1}{1 - K} > 0$$
    
    Examine the numerator $K^2 - K + 1$: Its discriminant is $\Delta = (-1)^2 - 4(1)(1) = 1 - 4 = -3 < 0$, and the leading coefficient is $+1 > 0$. Therefore, **$K^2 - K + 1 > 0$ for all real $K$**.
    
    For $c_1 > 0$, the denominator must also be strictly positive:
    
    $$1 - K > 0 \implies K < 1$$
    #### Step 4: Check for Intersection (Range of Stability)

Combining the inequalities required for all first-column entries to be positive:

- $K > 0$
    
- $K > 1$
    
- $K < 1$
    

There is **no real value of $K$** that satisfies both $K > 1$ and $K < 1$ simultaneously!

- **Range for strict stability (all roots in LHP):** **No real values of $K$** (the system cannot be made strictly stable for any real $K$).
    
- **Boundary / Marginal stability ($c_1 = 0$, i.e., $K \to 1$):** At $K = 1$, $b_1 = 0$, creating a zero in the first column that indicates roots on the imaginary axis ($j\omega$-axis). Let's check $K = 1$ directly in the characteristic equation:
    
    $$s^4 + s^3 + s^2 + s + 1 = 0$$
    
    Notice $(s - 1)(s^4 + s^3 + s^2 + s + 1) = s^5 - 1 = 0$, so its roots are the fifth roots of unity excluding $s = 1$:
    
    $$s = e^{\pm j 2\pi / 5} = \cos(72^\circ) \pm j\sin(72^\circ) \approx 0.309 \pm j0.951 \quad (\text{RHP})$$
    
    $$s = e^{\pm j 4\pi / 5} = \cos(144^\circ) \pm j\sin(144^\circ) \approx -0.809 \pm j0.588 \quad (\text{LHP})$$
    

Thus, for every real $K$, there is at least one root with positive real part, meaning the system is **unstable for all real values of $K$**.
### Q.3 (a) Root Locus for $G(s)H(s) = \frac{s+1}{s^3}$

With a non-negative open-loop gain parameter $K \ge 0$, the characteristic equation is:

$$1 + K G(s)H(s) = 1 + K \frac{s+1}{s^3} = 0 \implies s^3 + Ks + K = 0$$

#### Step 1: Open-Loop Poles and Zeros

- **Number of open-loop poles ($P$):** $3$ poles at the origin: $p_1 = p_2 = p_3 = 0$.
    
- **Number of open-loop zeros ($Z$):** $1$ zero at $z_1 = -1$.
    
- **Number of root locus branches:** $\max(P, Z) = 3$ branches starting at $K = 0$ (from the three poles at $s = 0$) and terminating at $K \to \infty$ ($1$ branch terminates at $z_1 = -1$, and $2$ branches go to $\infty$ along asymptotes).
    

#### Step 2: Root Locus on the Real Axis

A point on the real axis belongs to the root locus (for $K > 0$) if the total number of open-loop poles and zeros to its **right** is **odd**:

- For $s > 0$: $0$ poles/zeros to the right (even) $\rightarrow$ **Not on locus**.
    
- For $-1 < s < 0$: $3$ poles at $0$ to the right ($3$ is odd) $\rightarrow$ **On locus**.
    
- For $s < -1$: $3$ poles at $0$ and $1$ zero at $-1$ to the right ($4$ is even) $\rightarrow$ **Not on locus**.
    

Thus, the entire segment **$(-1, 0)$** on the negative real axis lies on the root locus.

#### Step 3: Asymptotes (Angles and Centroid)

Since $P - Z = 3 - 1 = 2$, there are **$2$ asymptotes**:

- **Angles of asymptotes ($\phi_A$):**
    
    $$\phi_A = \frac{(2q + 1) \times 180^\circ}{P - Z}, \quad q = 0, 1$$
    
    - For $q = 0$: $\phi_{A1} = \frac{180^\circ}{2} = \mathbf{90^\circ}$
        
    - For $q = 1$: $\phi_{A2} = \frac{540^\circ}{2} = \mathbf{270^\circ}\text{ (or } \mathbf{-90^\circ}\text{)}$
        
- **Centroid ($\sigma_A$):**
    
    $$\sigma_A = \frac{\sum \text{Poles} - \sum \text{Zeros}}{P - Z} = \frac{(0 + 0 + 0) - (-1)}{3 - 1} = \frac{1}{2} = \mathbf{+0.5}$$
    

#### Step 4: Breakaway / Break-in Points on the Real Axis

Since the segment $(-1, 0)$ is on the real axis and connects poles at $0$ to a zero at $-1$, there is a **break-in point** on $(-1, 0)$ where two complex branches meet on the real axis, one heading to the zero at $-1$ and the other going to $\infty$ along the real axis (Wait: for $s < -1$, the real axis isn't on the locus—so the two complex branches meet at a **break-in point** in $(-1, 0)$, and one branch goes toward $-1$ while the other moves left toward $-\infty$? No! Let's check!).

From the characteristic equation:

$$K = -\frac{s^3}{s + 1}$$

Differentiate $K$ with respect to $s$ and set $\frac{dK}{ds} = 0$:

$$\frac{dK}{ds} = -\frac{3s^2(s + 1) - s^3(1)}{(s + 1)^2} = -\frac{2s^3 + 3s^2}{(s + 1)^2} = -\frac{s^2(2s + 3)}{(s + 1)^2} = 0$$

Setting the numerator to zero gives:

- $s^2 = 0 \implies s = 0$ (triple pole at origin)
    
- $2s + 3 = 0 \implies s = -1.5$
    

Check $K$ at $s = -1.5$:

$$K\big\vert{}_{s=-1.5} = -\frac{(-1.5)^3}{-1.5 + 1} = -\frac{-3.375}{-0.5} = -6.75 < 0$$

Since $K < 0$ at $s = -1.5$, it is a break-in point for **complementary (negative $K$) root locus**, not for $K > 0$! Because the entire real segment $(-1, 0)$ has $K > 0$ (as $s \to 0^-$, $K \to 0^+$; as $s \to -1^+$, $K \to +\infty$), **no breakaway or break-in point exists for $K > 0$**—the two complex branches originate from $s = 0$ at angles $\pm 90^\circ$ (since departure angle from triple pole at $0$ is $\frac{180^\circ + k \cdot 360^\circ}{3}$: for $k=0 \implies 60^\circ$, $k=1 \implies 180^\circ$, $k=2 \implies 300^\circ$? Wait—let's compute the exact angle of departure from the triple pole at $s=0$!).

#### Step 5: Angle of Departure from the Triple Pole at $s = 0$

For a pole of multiplicity $m = 3$ at $s_0 = 0$, let $s = \epsilon e^{j\theta}$ with $\epsilon \to 0^+$:

$$\angle G(s)H(s) = \angle(s + 1) - 3\angle s = 0^\circ - 3\theta = (2q + 1)180^\circ$$

$$3\theta = -(2q + 1)180^\circ \implies \theta = -(2q + 1)60^\circ$$

- For $q = 0$: $\theta = -60^\circ$
    
- For $q = 1$: $\theta = -180^\circ = 180^\circ$ (along negative real axis into $(-1, 0)$)
    
- For $q = 2$: $\theta = -300^\circ = +60^\circ$
    

Notice that the branch leaving at $180^\circ$ travels along $(-1, 0)$ directly into the zero at $s = -1$, while the two complex conjugate branches leave at $+60^\circ$ and $-60^\circ$, curve into the right half-plane, and asymptotically approach $\pm 90^\circ$ around centroid $+0.5$!

#### Step 6: Imaginary Axis Crossings

Substitute $s = j\omega$ into $s^3 + Ks + K = 0$:

$$(j\omega)^3 + K(j\omega) + K = (K - j\omega^3 + jK\omega) = K + j\omega(K - \omega^2) = 0$$

Equating real and imaginary parts to zero:

1. Real part: $K = 0$ (which is just the origin $\omega = 0$).
    
2. Imaginary part: $\omega(K - \omega^2) = 0 \implies \omega = 0$ or $\omega^2 = K \implies \omega = \pm\sqrt{K}$ (for $K > 0$).
    

Thus, for any $K > 0$, the complex conjugate branches cross the imaginary axis at $\omega = \pm\sqrt{K}$ and lie in the **right half-plane**, meaning the system is **unstable for all $K > 0$**.
```c
jω
           ▲
           │        Asymptote (+90°)
           │            ▲
           │           /  \  (Complex branch from +60° toward +90°)
           │          /    \
  ─────────┼────●────●──────┼───────► σ (Re)
          -1   -0.5  0    +0.5
           │          \    /  (Complex branch from -60° toward -90°)
           │           \  /
           │            ▼
           │        Asymptote (-90°)
```
### Q.3 (b) Frequency Response Analysis

#### 1. Definition

**Frequency response analysis** is the study of a linear time-invariant (LTI) system's steady-state behavior when subjected to a sinusoidal input $r(t) = A\sin(\omega t)$ (or $A\cos(\omega t)$) across a range of frequencies $\omega \in [0, \infty)$. In steady state, the output of a stable LTI system is also a sinusoid of the **same frequency $\omega$**, but with a changed **amplitude** $\vert{}G(j\omega)\vert{} \cdot A$ and a **phase shift** $\angle G(j\omega)$.

#### 2. Methods Used in Frequency Response Analysis

- **Bode Plots (Log-Magnitude and Phase Plots):** Two semi-log graphs—magnitude in $\text{dB}$ ($20\log_{10}\vert{}G(j\omega)\vert{}$) vs. $\log_{10}\omega$, and phase angle in degrees ($\angle G(j\omega)$) vs. $\log_{10}\omega$.
    
- **Polar Plots (Nyquist Path / Polar Locus):** A plot of $\vert{}G(j\omega)\vert{}$ at angle $\angle G(j\omega)$ in the complex plane as $\omega$ varies from $0$ to $\infty$.
    
- **Nyquist Stability Criterion & Nyquist Plots:** Extends polar plots to negative frequencies and closed contours enclosing the right half-plane to determine closed-loop stability and count encirclements of $(-1 + j0)$.
    
- **Nichols Charts:** Plots open-loop gain in $\text{dB}$ vs. phase angle with $\omega$ as a parameter, overlaid with constant closed-loop magnitude ($M$-circles) and phase ($N$-circles) contours.
    
- **Experimental Frequency Testing (Sine-Sweep / Transfer Function Analyzer):** Applying physical sinusoidal excitation at discrete frequencies and measuring output amplitude ratio and phase lag directly on hardware.
    

#### 3. Comparison: Time Response vs. Frequency Response Analysis
| **Feature / Aspect**        | **Time Response Analysis**                                                                      | **Frequency Response Analysis**                                                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Test Signals**            | Step, ramp, impulse, or parabolic inputs in the time domain                                     | Sinusoidal signals over a continuous frequency range ($\omega$)                                                   |
| **Key Performance Metrics** | Rise time ($t_r$), peak overshoot ($M_p$), settling time ($t_s$), steady-state error ($e_{ss}$) | Resonant peak ($M_r$), resonant frequency ($\omega_r$), bandwidth ($BW$), gain margin ($GM$), phase margin ($PM$) |
| **Experimental Testing**    | Difficult for fast/high-order systems; requires step/impulse generators and fast capture        | Straightforward using variable-frequency signal generators and phase/amplitude meters                             |
| **Model Requirement**       | Typically requires an explicit transfer function or state-space model                           | Can be performed directly from experimental input-output frequency data even without an exact analytical model    |
| **Noise & Nonlinearity**    | Sensitive to high-frequency measurement noise during differentiation/step transients            | Allows selective frequency testing and filtering of out-of-band noise; useful for describing-function analysis    |
| **System Order**            | Analytical closed-form solutions become tedious for systems above 2nd order                     | Handles higher-order systems systematically (especially via Bode and Nyquist plots)                               |
### Q.4 (a) Frequency Response Specifications and Calculation for $T(s) = \frac{64}{s^2 + 5s + 64}$

#### 1. Definitions and Equations (Standard Second-Order Closed-Loop System)

Consider the standard second-order closed-loop transfer function:

$$T(s) = \frac{\omega_n^2}{s^2 + 2\xi\omega_n s + \omega_n^2}$$

The frequency-domain magnitude is:

$$\vert{}T(j\omega)\vert{} = \frac{\omega_n^2}{\sqrt{(\omega_n^2 - \omega^2)^2 + (2\xi\omega_n\omega)^2}} = \frac{1}{\sqrt{\left(1 - u^2\right)^2 + (2\xi u)^2}}, \quad u = \frac{\omega}{\omega_n}$$

Key specifications are:

1. **Resonant Peak ($M_r$):** The maximum value of the closed-loop frequency response magnitude $\vert{}T(j\omega)\vert{}$. It occurs only when $0 \le \xi < \frac{1}{\sqrt{2}} \approx 0.707$:
    
    $$M_r = \frac{1}{2\xi\sqrt{1 - \xi^2}} \quad \text{for } \xi < 0.707 \qquad (\text{and } M_r = 1 \text{ for } \xi \ge 0.707)$$
    
2. **Resonant Frequency ($\omega_r$):** The frequency at which the magnitude reaches its resonant peak $M_r$:
    
    $$\omega_r = \omega_n \sqrt{1 - 2\xi^2} \quad \text{for } \xi < \frac{1}{\sqrt{2}}$$
    
3. **Bandwidth ($BW$ or $\omega_{BW}$):** The frequency range $[0, \omega_{BW}]$ over which the closed-loop magnitude does not drop more than $3\text{ dB}$ below its zero-frequency (DC) value $\vert{}T(j0)\vert{}$ (i.e., $\vert{}T(j\omega_{BW})\vert{} = \frac{1}{\sqrt{2}}\vert{}T(j0)\vert{}$ for DC gain normalized to $1$):
    
    $$\omega_{BW} = \omega_n \sqrt{\left(1 - 2\xi^2\right) + \sqrt{4\xi^4 - 4\xi^2 + 2}}$$
    
4. **Cutoff Frequency ($\omega_c$):** Often used interchangeably with bandwidth in control systems as the frequency where magnitude drops by $3\text{ dB}$ ($0.707$ of DC magnitude).
    

#### 2. Calculations for $T(s) = \frac{64}{s^2 + 5s + 64}$

Comparing with $T(s) = \frac{\omega_n^2}{s^2 + 2\xi\omega_n s + \omega_n^2}$:

- $\omega_n^2 = 64 \implies \omega_n = \mathbf{8\text{ rad/s}}$
    
- $2\xi\omega_n = 5 \implies \xi = \frac{5}{2 \times 8} = \frac{5}{16} = \mathbf{0.3125}$
    

Since $\xi = 0.3125 < \frac{1}{\sqrt{2}} \approx 0.7071$, a distinct resonant peak exists:

1. **Resonant Frequency ($\omega_r$):**
    
    $$\omega_r = 8\sqrt{1 - 2(0.3125)^2} = 8\sqrt{1 - 2(0.097656)} = 8\sqrt{0.804688} \approx 8 \times 0.89704 = \mathbf{7.176\text{ rad/s}}$$
    
2. **Resonant Peak ($M_r$):**
    
    $$M_r = \frac{1}{2(0.3125)\sqrt{1 - (0.3125)^2}} = \frac{1}{0.625 \times \sqrt{0.902344}} = \frac{1}{0.625 \times 0.949918} \approx \frac{1}{0.593699} \approx \mathbf{1.684} \quad (\text{or } 20\log_{10}(1.684) \approx \mathbf{+4.53\text{ dB}})$$
    
3. **Bandwidth ($\omega_{BW}$):**
    
    $$1 - 2\xi^2 = 0.804688$$
    
    $$\sqrt{4\xi^4 - 4\xi^2 + 2} = \sqrt{4(0.009537) - 4(0.097656) + 2} = \sqrt{0.038147 - 0.390625 + 2} = \sqrt{1.647522} \approx 1.28356$$
    
    $$\omega_{BW} = 8\sqrt{0.804688 + 1.28356} = 8\sqrt{2.088248} \approx 8 \times 1.445077 = \mathbf{11.561\text{ rad/s}}$$
## Q.4 (b) Gain Margin, Phase Margin, and Gain Calculation

### 1. Definitions

- **Gain Margin ($GM$):** The factor (or $\text{dB}$ amount) by which the open-loop gain can be increased before the closed-loop system reaches the verge of instability ($\angle G(j\omega_{pc})H(j\omega_{pc}) = -180^\circ$). Let $\omega_{pc}$ be the **phase crossover frequency** where $\angle G(j\omega_{pc})H(j\omega_{pc}) = -180^\circ$:
    
    $$GM = \frac{1}{\vert{}G(j\omega_{pc})H(j\omega_{pc})\vert{}} \quad \text{or} \quad GM_{\text{dB}} = -20\log_{10}\vert{}G(j\omega_{pc})H(j\omega_{pc})\vert{}$$
    
- **Phase Margin ($PM$):** The additional phase lag at the **gain crossover frequency** $\omega_{gc}$ (where $\vert{}G(j\omega_{gc})H(j\omega_{gc})\vert{} = 1$, i.e., $0\text{ dB}$) required to bring the system to the verge of instability ($-180^\circ$):
    
    $$PM = 180^\circ + \angle G(j\omega_{gc})H(j\omega_{gc})$$
    

### 2. Gain Calculation for $G(s)H(s) = \frac{\omega_n^2}{s(s + 2\xi\omega_n)}$

- **Case A: As written with unity numerator coefficient ($\omega_n^2$)** For $s = j\omega$:
    
    $$G(j\omega)H(j\omega) = \frac{\omega_n^2}{j\omega(j\omega + 2\xi\omega_n)} = \frac{\omega_n^2}{-\omega^2 + j(2\xi\omega_n\omega)}$$
    
    The phase angle is:
    
    $$\angle G(j\omega)H(j\omega) = -90^\circ - \tan^{-1}\!\left(\frac{\omega}{2\xi\omega_n}\right)$$
    
    Notice that for any $\xi > 0$ and finite $\omega > 0$, $\tan^{-1}\!\left(\frac{\omega}{2\xi\omega_n}\right) < 90^\circ$, so the phase approaches $-180^\circ$ only as $\omega \to \infty$ ($\omega_{pc} \to \infty$), where $\vert{}G(j\omega)H(j\omega)\vert{} \to 0$, giving $GM \to \infty$.
    
- **Case B: In terms of a tunable loop gain $K$ (or for a specified Gain/Phase Margin)** In control design problems with a gain parameter $K$, if $G(s)H(s) = \frac{K\omega_n^2}{s(s + 2\xi\omega_n)}$:
    
    - For a **desired Phase Margin ($PM$)** at gain crossover $\omega_{gc}$:
        
        $$\angle G(j\omega_{gc})H(j\omega_{gc}) = PM - 180^\circ \implies \tan^{-1}\!\left(\frac{\omega_{gc}}{2\xi\omega_n}\right) = 90^\circ - PM$$
        
        $$\omega_{gc} = 2\xi\omega_n \cot(PM)$$
        
        Setting $\vert{}G(j\omega_{gc})H(j\omega_{gc})\vert{} = 1$ yields the required gain $K$:
        
        $$K = \frac{\omega_{gc}\sqrt{\omega_{gc}^2 + 4\xi^2\omega_n^2}}{\omega_n^2}$$
        

### Q.4 (c) Servomechanism Time-Response Parameters

Given the differential equation:

$$\frac{d^2\theta(t)}{dt^2} + 10\frac{d\theta(t)}{dt} = 150 e(t), \quad e(t) = r(t) - \theta(t)$$

#### Step 1: Obtain the Closed-Loop Transfer Function

Take the Laplace transform (with zero initial conditions):

$$s^2\Theta(s) + 10s\Theta(s) = 150\big[R(s) - \Theta(s)\big]$$

$$\big(s^2 + 10s + 150\big)\Theta(s) = 150 R(s)$$

$$T(s) = \frac{\Theta(s)}{R(s)} = \frac{150}{s^2 + 10s + 150}$$

#### Step 2: Compare with Standard Second-Order Form

Match $s^2 + 10s + 150$ with $s^2 + 2\xi\omega_n s + \omega_n^2$:

1. **Undamped natural frequency ($\omega_n$):**
    
    $$\omega_n^2 = 150 \implies \omega_n = \sqrt{150} = 5\sqrt{6} \approx \mathbf{12.247\text{ rad/s}}$$
    
2. **Damping ratio ($\xi$):**
    
    $$2\xi\omega_n = 10 \implies \xi = \frac{10}{2\omega_n} = \frac{5}{\sqrt{150}} = \sqrt{\frac{25}{150}} = \sqrt{\frac{1}{6}} \approx \mathbf{0.4082}$$
    
3. **Damped natural frequency of oscillation ($\omega_d$):**
    
    $$\omega_d = \omega_n \sqrt{1 - \xi^2} = \sqrt{150 \left(1 - \frac{1}{6}\right)} = \sqrt{150 \times \frac{5}{6}} = \sqrt{125} = 5\sqrt{5} \approx \mathbf{11.180\text{ rad/s}}$$
### Q.4 (d) Advantages of Bode Plots and Magnitude Plot for $G(s) = \frac{160}{(s+2)(s+20)}$

#### 1. Advantages of Bode Plots

- **Converts Multiplication to Addition:** Because magnitude is plotted in decibels ($\text{dB}$) and phase in degrees, products and quotients of transfer function factors become simple sums and differences.
    
- **Straight-Line Asymptotic Approximations:** Allows rapid sketching of piecewise-linear magnitude and phase curves using corner frequencies before applying exact corrections.
    
- **Wide Frequency Range Coverage:** Using a logarithmic frequency axis displays low-, mid-, and high-frequency behavior clearly on a single plot.
    
- **Direct Stability & Relative Stability Margins:** Gain margin ($GM$) and phase margin ($PM$) can be read directly from the magnitude and phase plots.
    
- **Intuitive Compensator Design:** Clearly shows how lag, lead, or PID networks reshape gain and phase around crossover frequencies.
    

### 1. Convert to Bode (Time-Constant) Form

Factor out the constants from each pole term so they are written in the standard form $(1 + s\tau)$:

$$G(s) = \frac{160}{2\left(1 + \frac{s}{2}\right) \cdot 20\left(1 + \frac{s}{20}\right)}$$

$$G(s) = \frac{160}{40 \left(1 + \frac{s}{2}\right)\left(1 + \frac{s}{20}\right)} = \frac{4}{\left(1 + \frac{s}{2}\right)\left(1 + \frac{s}{20}\right)}$$

Substitute $s = j\omega$ to get the frequency response:

$$G(j\omega) = \frac{4}{\left(1 + j\frac{\omega}{2}\right)\left(1 + j\frac{\omega}{20}\right)}$$

### 2. Identify Corner Frequencies and DC Gain

- **DC Gain ($K$):** $K = 4$
    
    - In decibels: $20 \log_{10}(4) \approx 20 \times 0.602 = \mathbf{12.04\text{ dB}}$
        
- **System Type:** Type 0 (no poles or zeros at the origin, $s = 0$), so the initial magnitude slope is **$0\text{ dB/decade}$** and the initial phase is **$0^\circ$**.
    
- **First Corner Frequency ($\omega_{c1}$):** $\omega_{c1} = \mathbf{2\text{ rad/s}}$ (Simple pole, contributes $-20\text{ dB/decade}$ slope and $-90^\circ$ total phase shift).
    
- **Second Corner Frequency ($\omega_{c2}$):** $\omega_{c2} = \mathbf{20\text{ rad/s}}$ (Simple pole, contributes an additional $-20\text{ dB/decade}$ slope and $-90^\circ$ total phase shift).
    

### 3. Magnitude Plot Calculations (Asymptotic & Exact)

The total magnitude in decibels is:

$$\vert{}G(j\omega)\vert{}_{\text{dB}} = 20\log_{10}(4) - 20\log_{10}\sqrt{1 + \left(\frac{\omega}{2}\right)^2} - 20\log_{10}\sqrt{1 + \left(\frac{\omega}{20}\right)^2}$$

**Piecewise-Linear Asymptotes:**

- **For $\omega < 2\text{ rad/s}$:** Constant horizontal line at **$12.04\text{ dB}$** (slope = $0\text{ dB/decade}$).
    
- **For $2 < \omega < 20\text{ rad/s}$:** Slope changes to **$-20\text{ dB/decade}$**. Since $\omega_{c2} = 20\text{ rad/s}$ is exactly one decade above $\omega_{c1} = 2\text{ rad/s}$, the magnitude drops by $20\text{ dB}$:
    
    $$\text{Magnitude at } 20\text{ rad/s} = 12.04\text{ dB} - 20\text{ dB} = \mathbf{-7.96\text{ dB}}$$
    
- **For $\omega > 20\text{ rad/s}$:** The second pole adds another $-20\text{ dB/decade}$, making the net slope **$-40\text{ dB/decade}$**.
    
    - At $\omega = 200\text{ rad/s}$ (one decade higher): $-7.96 - 40 = \mathbf{-47.96\text{ dB}}$.
        
    - At $\omega = 1000\text{ rad/s}$: $-7.96 - 40\log_{10}(1000/20) = -7.96 - 40(1.699) \approx \mathbf{-75.9\text{ dB}}$.
        

**Exact Curve Corrections:**

Because $\omega_{c1}$ and $\omega_{c2}$ are separated by a full decade, the exact curve sits approximately **$-3\text{ dB}$** below the asymptotic corner at each break frequency:

- At $\omega = 2\text{ rad/s}$: $12.04 - 3.01 \approx \mathbf{9.0\text{ dB}}$
    
- At $\omega = 20\text{ rad/s}$: $-7.96 - 3.01 \approx \mathbf{-11.0\text{ dB}}$ (note: the earlier generated image placed the label slightly lower along the curve, whereas the true $-3\text{ dB}$ corrected point sits at $-11\text{ dB}$).
    

### 4. Phase Plot Calculations

The exact phase angle equation is:

$$\angle G(j\omega) = -\tan^{-1}\left(\frac{\omega}{2}\right) - \tan^{-1}\left(\frac{\omega}{20}\right)$$

Evaluate this formula across key frequencies:

|**Frequency ω (rad/s)**|**−tan−1(ω/2)**|**−tan−1(ω/20)**|**Total Phase ∠G(jω)**|
|---|---|---|---|
|**$0.1$**|$-2.86^\circ$|$-0.29^\circ$|**$-3.15^\circ$**|
|**$0.2$** ($0.1\,\omega_{c1}$)|$-5.71^\circ$|$-0.57^\circ$|**$-6.28^\circ$**|
|**$1.0$**|$-26.57^\circ$|$-2.86^\circ$|**$-29.43^\circ$**|
|**$2.0$** ($\omega_{c1}$)|$-45.00^\circ$|$-5.71^\circ$|**$-50.71^\circ$**|
|**$6.32$** ($\sqrt{2 \times 20}$)|$-72.45^\circ$|$-17.55^\circ$|**$-90.00^\circ$**|
|**$20.0$** ($\omega_{c2}$)|$-84.29^\circ$|$-45.00^\circ$|**$-129.29^\circ$**|
|**$100$**|$-88.85^\circ$|$-78.69^\circ$|**$-167.54^\circ$**|
|**$200$** ($10\,\omega_{c2}$)|$-89.43^\circ$|$-84.29^\circ$|**$-173.72^\circ$**|
|**$1000$**|$-89.89^\circ$|$-88.85^\circ$|**$-178.74^\circ$**|
_(Note: In a linear phase approximation, each pole contributes a $-45^\circ/\text{decade}$ slope starting one decade before its corner frequency and ending one decade after it, giving $-45^\circ$ at $\omega = 2\text{ rad/s}$ and $-135^\circ$ at $\omega = 20\text{ rad/s}$, whereas the exact arctangent values are $-50.7^\circ$ and $-129.3^\circ$ due to overlap between the two poles.)_

### 5. Gain Margin & Phase Margin

- **Phase Crossover Frequency ($\omega_{pc}$):** The phase approaches $-180^\circ$ asymptotically as $\omega \to \infty$, never crossing it at a finite frequency. Therefore, **Gain Margin $= \infty$**.
    
- **Gain Crossover Frequency ($\omega_{gc}$, where $\vert{}G(j\omega)\vert{} = 0\text{ dB}$):**
    
    $$\frac{4}{\sqrt{1 + (\omega/2)^2}\sqrt{1 + (\omega/20)^2}} = 1 \implies \left(1 + \frac{\omega^2}{4}\right)\left(1 + \frac{\omega^2}{400}\right) = 16$$
    
    Solving gives $\omega_{gc} \approx \mathbf{7.32\text{ rad/s}}$.
    
- **Phase Margin ($\text{PM}$):**
    
    $$\text{PM} = 180^\circ + \angle G(j7.32) = 180^\circ - \tan^{-1}(3.66) - \tan^{-1}(0.366) = 180^\circ - 74.7^\circ - 20.1^\circ = \mathbf{+85.2^\circ}$$
ref. -- https://share.gemini.google/sLMgfIFeHSFJ

---
**2025**
### Question 1(c) — Steady State Error Coefficients & Gain $K$

#### Problem Statement

A unity feedback control system has the open-loop transfer function:

$$G(s) = \frac{K}{s^2(s + 20)(s + 30)}$$

1. Determine the steady-state error coefficients ($K_p$, $K_v$, $K_a$).
    
2. Determine the value of $K$ to limit the steady-state error to $10$ units when the input is $r(t) = 1 + 10t + 20t^2$.
    

#### Part (i): Static Error Coefficients

For a unity feedback system ($H(s) = 1$), the system **Type** is determined by the number of poles at the origin ($s = 0$) in $G(s)$. Here, $G(s)$ has an $s^2$ term in the denominator, so this is a **Type 2** system.

##### 1. Position Error Constant ($K_p$)

$$K_p = \lim_{s \to 0} G(s) = \lim_{s \to 0} \frac{K}{s^2(s + 20)(s + 30)} = \frac{K}{0 \cdot 20 \cdot 30} = \infty$$

##### 2. Velocity Error Constant ($K_v$)

$$K_v = \lim_{s \to 0} sG(s) = \lim_{s \to 0} s \cdot \frac{K}{s^2(s + 20)(s + 30)} = \lim_{s \to 0} \frac{K}{s(s + 20)(s + 30)} = \frac{K}{0 \cdot 20 \cdot 30} = \infty$$

##### 3. Acceleration Error Constant ($K_a$)

$$K_a = \lim_{s \to 0} s^2G(s) = \lim_{s \to 0} s^2 \cdot \frac{K}{s^2(s + 20)(s + 30)} = \lim_{s \to 0} \frac{K}{(s + 20)(s + 30)} = \frac{K}{20 \times 30} = \frac{K}{600}$$

- **Summary of Static Error Coefficients:**
    
    - $K_p = \infty$
        
    - $K_v = \infty$
        
    - $K_a = \frac{K}{600}$
        

#### Part (ii): Finding $K$ for $e_{ss} \le 10$ with $r(t) = 1 + 10t + 20t^2$

By the principle of superposition for linear time-invariant (LTI) systems, the input $r(t) = 1 + 10t + 20t^2$ is a combination of:

- A unit step input: $r_1(t) = 1 \implies R_1(s) = \frac{1}{s}$
    
- A ramp input of magnitude $10$: $r_2(t) = 10t \implies R_2(s) = \frac{10}{s^2}$
    
- A parabolic input of magnitude $20$: $r_3(t) = 20t^2 \implies R_3(s) = \frac{40}{s^3}$ (since $\mathcal{L}\{t^2\} = \frac{2!}{s^3} = \frac{2}{s^3}$, multiplying by $20$ gives $\frac{40}{s^3}$, corresponding to a standard parabolic amplitude $A = 20$ where $r_{\text{para}}(t) = A\frac{t^2}{2}$ or $c t^2$ with $e_{ss,\text{para}} = \frac{2c}{K_a}$).
    

Let's evaluate the steady-state error contribution from each component carefully using the Final Value Theorem:

$$E(s) = \frac{R(s)}{1 + G(s)H(s)}$$

1. **Step component ($r_1(t) = 1$):**
    
    $$e_{ss,1} = \frac{1}{1 + K_p} = \frac{1}{1 + \infty} = 0$$
    
2. **Ramp component ($r_2(t) = 10t$):**
    
    $$e_{ss,2} = \frac{10}{K_v} = \frac{10}{\infty} = 0$$
    
3. **Parabolic component ($r_3(t) = 20t^2$):** Taking the Laplace transform: $R_3(s) = \frac{40}{s^3}$.
    
    $$e_{ss,3} = \lim_{s \to 0} s \cdot \frac{\frac{40}{s^3}}{1 + \frac{K}{s^2(s+20)(s+30)}} = \lim_{s \to 0} \frac{40}{s^2 + \frac{K}{(s+20)(s+30)}} = \frac{40}{\frac{K}{600}} = \frac{40 \times 600}{K} = \frac{24000}{K}$$
    
    _(Note: If a textbook defines standard parabolic input as $r(t) = A\frac{t^2}{2}$ with $A = 20$, then $r(t) = 10t^2$, giving $e_{ss,3} = \frac{10}{K_a} = \frac{6000}{K}$. For $r(t) = ct^2$ with $c = 20$, $e_{ss,3} = \frac{20}{K_a}$ is only valid when $K_a$ is defined as $\lim_{s\to 0} s^2 G(s)$ and $r(t) = \frac{a}{2}t^2$; because $\mathcal{L}\{20t^2\} = \frac{40}{s^3}$, the numerator is $40$.)_
    

Total steady-state error:

$$e_{ss} = e_{ss,1} + e_{ss,2} + e_{ss,3} = 0 + 0 + \frac{24000}{K} = \frac{24000}{K}$$

To limit the steady-state error to at most $10$ units:

$$\frac{24000}{K} \le 10 \implies K \ge \frac{24000}{10} = 2400$$

Thus, the minimum value of gain required is **$K = 2400$** (or $K \ge 2400$).
### Question 1(d) — Routh-Hurwitz (R-H) Stability Criterion

#### Problem Statement

Determine the stability of the system represented by the characteristic equation:

$$s^6 + 2s^5 + 8s^4 + 12s^3 + 20s^2 + 16s + 16 = 0$$

#### Step 1: Necessary Condition Check

All coefficients of the polynomial are present and strictly positive ($+1, +2, +8, +12, +20, +16, +16$), so there are no missing powers or obvious sign changes. We must build the Routh array to check for sign changes in the first column.

#### Step 2: Constructing the Routh Array

- **$s^6$ row:** $1$, $\quad 8$, $\quad 20$, $\quad 16$
    
- **$s^5$ row:** $2$, $\quad 12$, $\quad 16$, $\quad 0$
    

##### $s^4$ row:

- $b_1 = \frac{(2)(8) - (1)(12)}{2} = \frac{16 - 12}{2} = 2$
    
- $b_2 = \frac{(2)(20) - (1)(16)}{2} = \frac{40 - 16}{2} = 12$
    
- $b_3 = \frac{(2)(16) - (1)(0)}{2} = 16$
    

##### $s^3$ row:

- $c_1 = \frac{(2)(12) - (2)(2)}{2} = \frac{24 - 4}{2} = 10$
    
- $c_2 = \frac{(2)(16) - (2)(12)}{2} = \frac{32 - 24}{2} = 4$
    
- $c_3 = 0$
    

##### $s^2$ row:

- $d_1 = \frac{(10)(12) - (2)(4)}{10} = \frac{120 - 8}{10} = \frac{112}{10} = 11.2$
    
- $d_2 = \frac{(10)(16) - (2)(0)}{10} = 16$
    
- $d_3 = 0$
    

##### $s^1$ row:

- $e_1 = \frac{(11.2)(4) - (10)(16)}{11.2} = \frac{44.8 - 160}{11.2} = \frac{-115.2}{11.2} \approx -10.286$
    
- $e_2 = 0$
    

##### $s^0$ row:

- $f_1 = \frac{(-10.286)(16) - (11.2)(0)}{-10.286} = 16$
    

#### Routh Array Table,
| **Row**   | **Col 1** | **Col 2** | **Col 3** | **Col 4** |
| --------- | --------- | --------- | --------- | --------- |
| **$s^6$** | $1$       | $8$       | $20$      | $16$      |
| **$s^5$** | $2$       | $12$      | $16$      | $0$       |
| **$s^4$** | $2$       | $12$      | $16$      | $0$       |
| **$s^3$** | $10$      | $4$       | $0$       | $0$       |
| **$s^2$** | $11.2$    | $16$      | $0$       | $0$       |
| **$s^1$** | $-10.286$ | $0$       | $0$       | $0$       |
| **$s^0$** | $16$      | $0$       | $0$       | $0$       |
#### Step 3: Stability Conclusion

Inspecting the first column of the Routh array:

$$1 \to 2 \to 2 \to 10 \to 11.2 \to -10.286 \to 16$$

- From $+11.2$ ($s^2$) to $-10.286$ ($s^1$): **1 sign change** ($+$ to $-$).
    
- From $-10.286$ ($s^1$) to $+16$ ($s^0$): **1 sign change** ($-$ to $+$).
    

Total sign changes in the first column = **$2$**.

By the Routh-Hurwitz criterion, the number of poles of the closed-loop system in the open right-half of the $s$-plane (RHP) equals the number of sign changes in the first column. Therefore, there are **$2$ poles in the right-half $s$-plane**, and the system is **unstable**.
### Question 3(a) — Root Locus Plot for $G(s) = \frac{K}{s(s+2)}$

#### Problem Statement

Obtain the root locus plot for a unity feedback system with open-loop transfer function:

$$G(s) = \frac{K}{s(s+2)}, \quad K \ge 0$$

#### Step-by-Step Root Locus Construction

##### 1. Open-Loop Poles and Zeros

- Open-loop poles ($n = 2$): $p_1 = 0$ and $p_2 = -2$.
    
- Open-loop zeros ($m = 0$): None.
    

##### 2. Number of Root Locus Branches

$$\text{Number of branches} = \max(n, m) = \max(2, 0) = 2$$

##### 3. Root Locus on the Real Axis

A point on the real axis lies on the root locus if the total number of open-loop poles and zeros to its right is **odd**.

- For $s > 0$: $0$ poles to the right (even) $\implies$ Not on locus.
    
- For $-2 < s < 0$: $1$ pole ($s=0$) to the right (odd) $\implies$ **On locus**.
    
- For $s < -2$: $2$ poles ($s=0, -2$) to the right (even) $\implies$ Not on locus.
    

Thus, the entire segment along the real axis between **$s = -2$ and $s = 0$** belongs to the root locus.

##### 4. Asymptotes (Angles and Centroid)

Since $n - m = 2 - 0 = 2$ branches go to infinity:

- **Centroid ($\sigma_a$):**
    
    $$\sigma_a = \frac{\sum \text{poles} - \sum \text{zeros}}{n - m} = \frac{(0 + (-2)) - 0}{2} = -1$$
    
- **Angles of Asymptotes ($\phi_A$):**
    
    $$\phi_A = \frac{(2q + 1) \cdot 180^\circ}{n - m}, \quad q = 0, 1$$
    
    - For $q = 0$: $\phi_{A1} = \frac{180^\circ}{2} = 90^\circ$
        
    - For $q = 1$: $\phi_{A2} = \frac{540^\circ}{2} = 270^\circ \equiv -90^\circ$
        

##### 5. Breakaway / Break-in Points on the Real Axis

Characteristic equation:

$$1 + G(s)H(s) = 1 + \frac{K}{s(s+2)} = 0 \implies K = -s(s+2) = -s^2 - 2s$$

Differentiating $K$ with respect to $s$ and setting $\frac{dK}{ds} = 0$:

$$\frac{dK}{ds} = -2s - 2 = 0 \implies s = -1$$

Since $s = -1$ lies on the real-axis locus segment $(-2, 0)$, it is a **breakaway point**. At $s = -1$, the gain is:

$$K_{\text{break}} = -(-1)(-1 + 2) = 1$$

##### 6. Intersection with Imaginary Axis ($j\omega$-axis)

Substitute $s = j\omega$ into the characteristic equation $s^2 + 2s + K = 0$:

$$(j\omega)^2 + 2(j\omega) + K = 0 \implies (K - \omega^2) + j(2\omega) = 0$$

Equating real and imaginary parts to zero:

- Imaginary part: $2\omega = 0 \implies \omega = 0$.
    
- Real part: $K - 0 = 0 \implies K = 0$.
    

The locus does not cross the $j\omega$-axis for any $K > 0$; it meets the origin only at $K = 0$.

##### 7. Exact Analytical Locus Shape (Circle!)

Notice that for any $K \ge 1$, the characteristic equation is:

$$s^2 + 2s + K = 0 \implies (s + 1)^2 + (K - 1) = 0$$

Letting $s = \sigma + j\omega$:

$$(\sigma + 1)^2 - \omega^2 + K - 1 + j 2(\sigma + 1)\omega = 0$$

For $K > 1$, $\sigma = -1$ and $(\sigma + 1)^2 + \omega^2 = 1$, which is a **circle centered at $(-1, 0)$ with radius $1$**!

#### Sketch of the Root Locus,
```c
			jω
            ^
            |
            |        * (s = -1 + j1, K = 2)
            |      /   \
            |     /     \
  <---------+----*-------+---------> σ (Real axis)
           -2   -1   0   1
            |     \     /
            |      \   /
            |        * (s = -1 - j1, K = 2)
            v
```
#### Summary of System Behavior vs. Gain $K$

- **$0 < K < 1$:** Two distinct real poles on $(-2, 0)$ (overdamped).
    
- **$K = 1$:** Two repeated real poles at $s = -1$ (critically damped).
    
- **$K > 1$:** Complex conjugate poles along the vertical line $\text{Re}(s) = -1$ (underdamped; real part stays at $-1$, so damping ratio $\zeta = \frac{1}{\sqrt{1 + \omega^2}}$ decreases as $K$ increases, while natural frequency $\omega_n = \sqrt{K}$ increases).
### Question 3(b) — Frequency Response Analysis Techniques, Advantages & Disadvantages

#### 1. Various Frequency Response Analysis Techniques

Frequency response analysis studies how a system responds to sinusoidal inputs $u(t) = A\sin(\omega t)$ as frequency $\omega$ varies from $0$ to $\infty$ (by replacing $s \to j\omega$ in the transfer function $G(j\omega)H(j\omega)$). Main techniques include:

1. **Bode Plots (Log-Magnitude and Phase Plots):**
    
    - Two separate plots against a logarithmic frequency axis ($\log_{10}\omega$): magnitude in decibels ($20\log_{10}\vert{}G(j\omega)H(j\omega)\vert{}$ in dB) and phase angle ($\angle G(j\omega)H(j\omega)$ in degrees).
        
    - Allows piecewise-linear asymptotic approximations and easy reading of gain margin (GM) and phase margin (PM).
        
2. **Polar Plots (Nyquist Plot in Polar Coordinates):**
    
    - Plots magnitude $\vert{}G(j\omega)H(j\omega)\vert{}$ as radius and phase $\angle G(j\omega)H(j\omega)$ as angle as $\omega$ varies from $0$ to $\infty$ on a single complex plane.
        
3. **Nyquist Stability Criterion & Nyquist Plot:**
    
    - Maps a closed contour (Nyquist contour) enclosing the entire right-half $s$-plane through $G(s)H(s)$ to determine closed-loop stability, number of unstable poles, and relative stability margins without solving the closed-loop characteristic equation explicitly.
        
4. **Nichols Chart:**
    
    - Plots open-loop gain in dB vs. open-loop phase in degrees parameterized by $\omega$, overlaid with constant closed-loop magnitude ($M$-circles) and phase ($N$-circles) contours to directly read closed-loop resonance peak $M_r$, resonant frequency $\omega_r$, and bandwidth.
        
5. **M and N Circles ($M$-circles and $N$-circles):**
    
    - Graphical loci on the complex $G(j\omega)$ plane for unity feedback systems representing constant closed-loop magnitude $\left\vert{}\frac{G(j\omega)}{1+G(j\omega)}\right\vert{} = M$ and constant closed-loop phase angle.
        

#### 2. Advantages of Frequency Response Analysis (Compared to Time Response Analysis)

- **Experimental Determination Without Mathematical Models:** Frequency response can be measured directly on physical hardware using a signal generator and oscilloscope/spectrum analyzer, even when exact transfer functions or nonlinearities make analytical modeling difficult.
    
- **Straightforward Graphical Design & Shaping:** Bode plots and Nichols charts allow direct loop shaping (lag, lead, lag-lead compensation) and intuitive reading of relative stability (Gain Margin and Phase Margin).
    
- **Handling of Transport Delays (Dead Time):** Pure time delays $e^{-j\omega T_d}$ have unity magnitude and linear phase shift $-\omega T_d$, which are handled naturally in frequency domain whereas time-domain analytical solutions become cumbersome.
    
- **Insight into Noise and Disturbance Filtering:** Clearly shows how a system attenuates high-frequency sensor noise or rejects low-frequency disturbances, and directly yields system **bandwidth**.
    
- **Extension to Certain Nonlinearities:** Can be extended via Describing Functions to analyze limit cycles and stability in nonlinear control systems.
    

#### 3. Disadvantages of Frequency Response Analysis (Compared to Time Response Analysis)

- **Indirect Correlation with Transient Time-Domain Specs:** Transient performance metrics like peak overshoot ($M_p$), rise time ($t_r$), and settling time ($t_s$) are only _approximately_ related to frequency-domain metrics (such as phase margin and bandwidth), primarily via second-order approximations.
    
- **Tedious Manual Plotting for Higher-Order Systems:** Exact plots (especially polar and Nyquist plots for complex higher-order systems) can be tedious without software tools.
    
- **Limited Accuracy for Non-Minimum Phase or Higher-Order Systems:** Standard rules of thumb linking phase margin to overshoot can be misleading when dominant poles are not strictly a clean second-order pair or when zeros/delays exist.
    
- **Not Directly Suited for Arbitrary Initial Conditions / Non-Sinusoidal Transient Inputs:** Time-domain state-space and Laplace methods naturally handle arbitrary initial states and specific transient waveforms directly.
### Question 4(a) — Root Locus: Definition, Usefulness & Plotting Steps

#### 1. What is Root Locus?

The **root locus** is a graphical plot in the complex $s$-plane showing the trajectories of all possible **closed-loop poles** of a feedback control system as a single real parameter—most commonly the open-loop gain $K$—varies from $0$ to $+\infty$.

For a standard feedback loop with characteristic equation:

$$1 + K G'(s)H(s) = 0 \iff K G'(s)H(s) = -1$$

any point $s$ on the root locus must satisfy two conditions:

- **Angle condition:** $\angle \big(G'(s)H(s)\big) = (2k + 1)180^\circ$, $k = 0, \pm 1, \pm 2, \dots$
    
- **Magnitude condition:** $K \big\vert{}G'(s)H(s)\big\vert{} = 1 \implies K = \frac{1}{\big\vert{}G'(s)H(s)\big\vert{}}$
    

#### 2. How Root Locus is Useful in Control System Design and Analysis

- **Visualizing Stability and Pole Migration:** Immediately shows whether increasing gain $K$ pulls closed-loop poles toward the unstable right-half plane (RHP) or keeps them in the stable left-half plane (LHP), and identifies the critical gain where the locus crosses the imaginary axis.
    
- **Predicting Transient Response:** Because closed-loop pole locations govern damping ratio $\zeta$, undamped natural frequency $\omega_n$, settling time ($t_s \approx \frac{4}{\zeta\omega_n}$), and overshoot, the root locus helps select $K$ to meet transient specifications.
    
- **Controller / Compensator Design:** Shows how adding poles or zeros (such as lead, lag, or PID compensators) reshapes the root locus to pull poles into a desired region of the $s$-plane.
    

#### 3. Standard Steps to Plot a Root Locus

1. **Write the Characteristic Equation in Standard Form:** Express $1 + K \frac{N(s)}{D(s)} = 0$ where $N(s)$ and $D(s)$ are monic polynomials. Identify open-loop zeros (roots of $N(s) = 0$, count $= m$) and open-loop poles (roots of $D(s) = 0$, count $= n$).
    
2. **Determine Number of Branches:** There are $N_{\text{branches}} = \max(n, m)$ branches starting at open-loop poles ($K = 0$) and terminating at open-loop zeros ($K \to \infty$), with $(n - m)$ branches going to infinity if $n > m$.
    
3. **Locate Root Locus Segments on the Real Axis:** A point on the real axis belongs to the locus if the total number of real open-loop poles and zeros to its **right** is **odd**.
    
4. **Find Asymptotes (Angles and Centroid):** When $n > m$, $(n - m)$ branches approach asymptotes with:
    
    - Centroid on the real axis: $\sigma_a = \frac{\sum \text{poles} - \sum \text{zeros}}{n - m}$
        
    - Angles: $\phi_A = \frac{(2q + 1)180^\circ}{n - m}$ for $q = 0, 1, \dots, (n - m - 1)$
        
5. **Find Breakaway and Break-in Points:** Solve $\frac{dK}{ds} = 0$ (or equivalently $\sum \frac{1}{s - z_i} = \sum \frac{1}{s - p_j}$); valid points lie on the real-axis segments of the root locus.
    
6. **Find Angles of Departure and Arrival:** For complex open-loop poles/zeros, compute departure/arrival angles using the angle condition evaluated near that pole/zero.
    
7. **Find Imaginary Axis ($j\omega$) Crossings:** Substitute $s = j\omega$ into the characteristic equation (or apply the Routh-Hurwitz criterion) to find the gain $K$ and crossing frequency $\omega$ where branches cross the $j\omega$-axis.
    
8. **Connect Branches Smoothly & Compute Gain:** Sketch symmetric branches about the real axis following angles and asymptotes, and use $K = \frac{1}{\vert{}G'(s)H(s)\vert{}}$ for specific points of interest.
### Question 4(b) — PID Controllers & Applications of PI, PD, and PID

#### 1. Note on PID Controllers

A **PID (Proportional-Integral-Derivative) controller** computes a control signal $u(t)$ based on the present, past (accumulated), and predicted future (rate-of-change) values of the tracking error $e(t) = r(t) - y(t)$:

$$u(t) = K_p e(t) + K_i \int_0^t e(\tau)\,d\tau + K_d \frac{de(t)}{dt}$$

In the Laplace domain (ideal parallel form):

$$G_c(s) = \frac{U(s)}{E(s)} = K_p + \frac{K_i}{s} + K_d s = K_p \left(1 + \frac{1}{T_i s} + T_d s\right)$$

where:

- $K_p$: Proportional gain (scales current error; reduces rise time and steady-state error, but high $K_p$ increases overshoot and can reduce stability).
    
- $K_i = \frac{K_p}{T_i}$: Integral gain (integrates error over time; eliminates steady-state error for step inputs, but adds a pole at origin/phase lag that can increase overshoot and slow response if too large).
    
- $K_d = K_p T_d$: Derivative gain (responds to rate of error change; adds phase lead/damping to reduce overshoot and improve transient stability, but amplifies high-frequency measurement noise).
    

#### 2. Applications of PI, PD, and PID Controllers

- **PI (Proportional-Integral) Controller:**
    
    - _Why used:_ Eliminates steady-state error without differentiating noisy signals.
        
    - _Applications:_ Process control loops such as **flow control**, **liquid level control**, **pressure control**, **battery/DC bus voltage regulation**, and **speed loops in motor drives** where zero steady-state offset is critical and high-frequency noise is present.
        
- **PD (Proportional-Derivative) Controller:**
    
    - _Why used:_ Improves damping, speeds up transient response, and reduces overshoot (acts similarly to a lead compensator).
        
    - _Applications:_ **Position control systems**, **robotic arm joint/servo tracking**, **antenna tracking**, and **autonomous vehicle steering/attitude stabilization** where fast transient response and damping matter, while integral windup/lag is undesirable (often paired with outer/inner loops or low-pass filtering on the derivative term).
        
- **PID (Proportional-Integral-Derivative) Controller:**
    
    - _Why used:_ Combines zero steady-state error (from I) with fast response and strong damping/reduced overshoot (from P and D).
        
    - _Applications:_ **Industrial temperature control (furnaces, ovens, HVAC)**, **CNC/motion control axes**, **chemical reactor loops**, **drone/quadrotor stabilization**, and **precision actuators** requiring both accuracy and crisp transient performance.
### Question 4(c) — State Space Analysis & Comparison with Transfer Function Analysis

#### 1. What is State Space Analysis?

**State space analysis** is a modern time-domain control representation that models an $n\text{th}$-order differential system using a set of $n$ **first-order differential equations** written in matrix form using **state variables** $x_1(t), x_2(t), \dots, x_n(t)$.

For a linear time-invariant (LTI) system:

$$\dot{\mathbf{x}}(t) = \mathbf{A}\mathbf{x}(t) + \mathbf{B}\mathbf{u}(t) \quad (\text{State Equation})$$

$$\mathbf{y}(t) = \mathbf{C}\mathbf{x}(t) + \mathbf{D}\mathbf{u}(t) \quad (\text{Output Equation})$$

where:

- $\mathbf{x}(t) \in \mathbb{R}^n$: State vector (minimum set of variables whose values at $t = t_0$, together with future inputs $\mathbf{u}(t)$ for $t \ge t_0$, completely determine future states and outputs).
    
- $\mathbf{u}(t) \in \mathbb{R}^p$: Input vector.
    
- $\mathbf{y}(t) \in \mathbb{R}^q$: Output vector.
    
- $\mathbf{A}$: System (state) matrix; $\mathbf{B}$: Input matrix; $\mathbf{C}$: Output matrix; $\mathbf{D}$: Feedthrough/direct transmission matrix.
    

#### 2. Comparison Between Transfer Function and State Space Analysis
| Feature            | Transfer Function Analysis                                                                    | State Space Analysis                                                                   |
| ------------------ | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Domain             | Frequency / complex ($s$- or $z$-) domain.                                                    | Time domain (first-order matrix differential/difference equations).                    |
| Inputs & Outputs   | Primarily single-input single-output (SISO).                                                  | Naturally handles MIMO (multi-input multi-output) systems.                             |
| Initial Conditions | Assumes zero initial conditions by definition.                                                | Explicitly incorporates non-zero initial states $\mathbf{x}(t_0)$.                     |
| System Type        | Restricted to Linear Time-Invariant (LTI) systems.                                            | Extends naturally to time-varying and nonlinear systems.                               |
| Internal States    | Relates input to output only; internal state dynamics may be hidden (pole-zero cancellation). | Exposes internal state variables, allowing controllability and observability analysis. |
| Design Approach    | Classical methods (Root locus, Bode, Nyquist, PID).                                           | Modern methods (Pole placement, LQR, Kalman filters/observers).                        |
| Algebraic Form     | Ratio of polynomials in $s$ (scalar/matrix).                                                  | First-order matrix equations ($\mathbf{A}, \mathbf{B}, \mathbf{C}, \mathbf{D}$).       |
### Question 4(d) — Magnitude Bode Plot for $G(s) = \frac{160}{(s+2)(s+20)}$

#### Problem Statement

Draw the magnitude Bode plot for the unity feedback system with open-loop transfer function:

$$G(s) = \frac{160}{(s+2)(s+20)}$$

#### Step 1: Convert to Standard Time-Constant (Bode) Form

Factor out $2$ from $(s+2)$ and $20$ from $(s+20)$ so each factor has unity DC gain:

$$G(s) = \frac{160}{2\left(1 + \frac{s}{2}\right) \cdot 20\left(1 + \frac{s}{20}\right)} = \frac{160}{40\left(1 + \frac{s}{2}\right)\left(1 + \frac{s}{20}\right)} = \frac{4}{\left(1 + \frac{s}{2}\right)\left(1 + \frac{s}{20}\right)}$$

Substitute $s = j\omega$:

$$G(j\omega) = \frac{4}{\left(1 + j\frac{\omega}{2}\right)\left(1 + j\frac{\omega}{20}\right)}$$

#### Step 2: Identify Corner Frequencies and Asymptotic Slopes

1. **DC Gain Term ($K_{\text{dc}} = 4$):**
    
    $$\text{Magnitude in dB} = 20\log_{10}(4) = 20 \times 0.6021 \approx +12.04\text{ dB}$$
    
    - Horizontal line with slope **$0\text{ dB/decade}$** from $\omega \to 0$ up to the first corner frequency $\omega_{c1} = 2\text{ rad/s}$.
        
2. **First Pole at $\omega_{c1} = 2\text{ rad/s}$ ($\frac{1}{1 + j\omega/2}$):**
    
    - Below $\omega = 2\text{ rad/s}$: contributes $0\text{ dB}$ (asymptotically).
        
    - Above $\omega = 2\text{ rad/s}$: contributes a slope of **$-20\text{ dB/decade}$**.
        
    - Combined slope for $\omega \in [2, 20]\text{ rad/s}$: $0 - 20 = \mathbf{-20\text{ dB/decade}}$.
        
3. **Second Pole at $\omega_{c2} = 20\text{ rad/s}$ ($\frac{1}{1 + j\omega/20}$):**
    
    - Below $\omega = 20\text{ rad/s}$: contributes $0\text{ dB}$ (asymptotically).
        
    - Above $\omega = 20\text{ rad/s}$: contributes an additional **$-20\text{ dB/decade}$**.
        
    - Combined slope for $\omega > 20\text{ rad/s}$: $-20 - 20 = \mathbf{-40\text{ dB/decade}}$.
        

#### Step 3: Key Points on the Asymptotic Magnitude Plot

- **At $\omega < 2\text{ rad/s}$:**
    
    $$\vert{}G(j\omega)\vert{}_{\text{dB}} = 12.04\text{ dB} \quad (\text{slope } 0\text{ dB/dec})$$
    
- **At first corner $\omega = 2\text{ rad/s}$:**
    
    $$\vert{}G(j2)\vert{}_{\text{asymptotic}} = 12.04\text{ dB}$$
    
    _(Exact magnitude at $\omega = 2\text{ rad/s}$: $20\log_{10}\frac{4}{\sqrt{1+1}\sqrt{1+0.01}} \approx 12.04 - 3.05 = +8.99\text{ dB}$.)_
    
- **At second corner $\omega = 20\text{ rad/s}$:** Since $\omega = 20$ is $1$ decade above $\omega = 2$, the magnitude drops by $20\text{ dB}$ along the $-20\text{ dB/decade}$ line:
    
    $$\vert{}G(j20)\vert{}_{\text{asymptotic}} = 12.04 - 20\log_{10}\left(\frac{20}{2}\right) = 12.04 - 20 = -7.96\text{ dB}$$
    
    _(Exact magnitude at $\omega = 20\text{ rad/s}$: $20\log_{10}\frac{4}{\sqrt{1+100}\sqrt{1+1}} \approx 12.04 - 20.04 - 3.01 = -11.01\text{ dB}$.)_
    
- **At $\omega = 200\text{ rad/s}$ ($1$ decade above $\omega = 20$):** Drops by $40\text{ dB}$ from $-7.96\text{ dB}$ along the $-40\text{ dB/decade}$ line:
    
    $$\vert{}G(j200)\vert{}_{\text{asymptotic}} = -7.96 - 40 = -47.96\text{ dB}$$
    

#### Step 4: Sketch of the Magnitude Bode Plot
```c
   dB
   ^
12 |------------* (12.04 dB)
   |  0 dB/dec  \
   |             \ -20 dB/dec
   |              \
-8 +---------------* (-7.96 dB at ω = 20)
   |                \
   |                 \ -40 dB/dec
-48+                  \
   +-------+--------+--------+---> log10(ω) [rad/s]
       ω = 0.2   ω = 2   ω = 20  ω = 200
```
- **Dashed / Piecewise-linear asymptotes:** Flat at $+12.04\text{ dB}$ up to $\omega = 2\text{ rad/s}$, slope $-20\text{ dB/dec}$ from $\omega = 2\text{ rad/s}$ to $\omega = 20\text{ rad/s}$, and slope $-40\text{ dB/dec}$ for $\omega > 20\text{ rad/s}$.
    
- **Actual smooth curve:** Lies slightly below the asymptotes near corner frequencies (by about $-3\text{ dB}$ at each individual corner when well-separated, reaching about $-6\text{ dB}$ below the piecewise-linear corner intersection).
	ref. https://share.gemini.google/tCEaqObXTM3F

---
**2024**
### Question (c): Time-Domain Transient Response Specifications

#### Problem Statement

A system is given by the differential equation:

$$\frac{d^2y(t)}{dt^2} + 4\frac{dy(t)}{dt} + 8y(t) = 8x(t)$$

(written in the problem as $\text{d}^2\text{y (t)/dt}^2 + 4\text{ dy/dt} + 8\text{y} = 8\text{x}$).

Determine for a **unit step input**:

1. Delay time ($T_d$)
    
2. Rise time ($T_r$)
    
3. Peak time ($T_p$)
    
4. Maximum overshoot ($\%M_p$)
    
5. Settling time ($T_s$)
    

#### Step 1: Find the Transfer Function and Standard Second-Order Parameters

Take the Laplace transform of both sides assuming zero initial conditions:

$$(s^2 + 4s + 8)Y(s) = 8X(s)$$

So, the transfer function is:

$$T(s) = \frac{Y(s)}{X(s)} = \frac{8}{s^2 + 4s + 8}$$

The standard form of a second-order system transfer function is:

$$T(s) = \frac{K\omega_n^2}{s^2 + 2\zeta\omega_n s + \omega_n^2}$$

Comparing the denominator $s^2 + 4s + 8$ with $s^2 + 2\zeta\omega_n s + \omega_n^2$:

- **Undamped natural frequency ($\omega_n$):**
    
    $$\omega_n^2 = 8 \implies \omega_n = \sqrt{8} = 2\sqrt{2}\text{ rad/s} \approx 2.8284\text{ rad/s}$$
    
- **Damping ratio ($\zeta$):**
    
    $$2\zeta\omega_n = 4 \implies \zeta = \frac{4}{2\omega_n} = \frac{2}{2\sqrt{2}} = \frac{1}{\sqrt{2}} \approx 0.7071$$
    

Since $0 < \zeta < 1$ ($\zeta = 0.7071$), the system is **underdamped**.

- **Damped natural frequency ($\omega_d$):**
    
    $$\omega_d = \omega_n\sqrt{1 - \zeta^2} = 2\sqrt{2}\sqrt{1 - \left(\frac{1}{\sqrt{2}}\right)^2} = 2\sqrt{2}\sqrt{\frac{1}{2}} = 2\text{ rad/s}$$
    

Also note the DC gain: since the numerator is $8$ and $\omega_n^2 = 8$, the DC gain is $\frac{8}{8} = 1$. For a unit step input $X(s) = \frac{1}{s}$, the steady-state value is $y_{ss} = 1$.

#### Step 2: Calculate Each Transient Specification

##### 1. Delay Time ($T_d$)

Delay time is the time required for the response to reach **50%** of its final value for the first time. A standard second-order approximation for underdamped systems is:

$$T_d \approx \frac{1 + 0.7\zeta}{\omega_n}$$

Substitute $\zeta = \frac{1}{\sqrt{2}}$ and $\omega_n = 2\sqrt{2}$:

$$T_d \approx \frac{1 + 0.7\left(\frac{1}{\sqrt{2}}\right)}{2\sqrt{2}} \approx \frac{1 + 0.4950}{2.8284} \approx \frac{1.4950}{2.8284} \approx 0.5286\text{ s}$$

_(Note: Some textbooks use $T_d = \frac{1 + 0.6\zeta}{\omega_n}$ or solve $\cos(\omega_d T_d + \phi) + \dots$ directly; using $\frac{1 + 0.7\zeta}{\omega_n}$ gives $\approx 0.529\text{ s}$.)_

##### 2. Rise Time ($T_r$)

For an underdamped system, rise time is usually defined as the time taken for the response to go from **0% to 100%** of the final value:

$$T_r = \frac{\pi - \theta}{\omega_d}, \quad \text{where } \theta = \tan^{-1}\left(\frac{\sqrt{1 - \zeta^2}}{\zeta}\right)$$

Since $\zeta = \frac{1}{\sqrt{2}}$ and $\sqrt{1 - \zeta^2} = \frac{1}{\sqrt{2}}$:

$$\theta = \tan^{-1}\left(\frac{1/\sqrt{2}}{1/\sqrt{2}}\right) = \tan^{-1}(1) = \frac{\pi}{4}\text{ rad } (45^\circ)$$

Now substitute $\theta = \frac{\pi}{4}$ and $\omega_d = 2\text{ rad/s}$:

$$T_r = \frac{\pi - \frac{\pi}{4}}{2} = \frac{\frac{3\pi}{4}}{2} = \frac{3\pi}{8}\text{ s} \approx 1.1781\text{ s}$$

_(If your course uses the **0% to 90%** or **10% to 90%** approximation $T_r \approx \frac{1.8\zeta + \dots}{\omega_n}$, be sure to state which definition your exam/textbook follows—the $\frac{\pi - \theta}{\omega_d}$ formula is the standard analytical 0–100% definition for underdamped second-order systems.)_

##### 3. Peak Time ($T_p$)

Peak time is the time required to reach the first peak of the response:

$$T_p = \frac{\pi}{\omega_d}$$

Substitute $\omega_d = 2\text{ rad/s}$:

$$T_p = \frac{\pi}{2}\text{ s} \approx 1.5708\text{ s}$$

##### 4. Maximum Percent Overshoot ($\%M_p$)

Maximum percent overshoot measures how much the peak response exceeds the final steady-state value, expressed as a percentage:

$$\%M_p = 100 \times \exp\left(\frac{-\zeta\pi}{\sqrt{1 - \zeta^2}}\right)$$

Since $\zeta = \frac{1}{\sqrt{2}}$ and $\sqrt{1 - \zeta^2} = \frac{1}{\sqrt{2}}$, their ratio is:

$$\frac{\zeta}{\sqrt{1 - \zeta^2}} = 1$$

Thus:

$$\%M_p = 100 \times e^{-\pi} \approx 100 \times 0.043214 \approx 4.32\%$$

##### 5. Settling Time ($T_s$)

Settling time is the time after which the response stays within a small tolerance band around the final value. Depending on your syllabus/textbook convention:

- **For the $\pm 2\%$ tolerance criterion:**
    
    $$T_{s(2\%)} = \frac{4}{\zeta\omega_n}$$
    
    Since $\zeta\omega_n = \frac{1}{\sqrt{2}} \times 2\sqrt{2} = 2$:
    
    $$T_{s(2\%)} = \frac{4}{2} = 2\text{ s}$$
    
- **For the $\pm 5\%$ tolerance criterion:**
    
    $$T_{s(5\%)} = \frac{3}{\zeta\omega_n} = \frac{3}{2} = 1.5\text{ s}$$
    

##### Summary of Results for Question (c)

- **$\omega_n = 2\sqrt{2}\text{ rad/s} \approx 2.83\text{ rad/s}$, $\zeta = \frac{1}{\sqrt{2}} \approx 0.707$, $\omega_d = 2\text{ rad/s}$**
    
- **Delay time ($T_d$):** $\approx 0.53\text{ s}$
    
- **Rise time ($T_r$):** $\frac{3\pi}{8}\text{ s} \approx 1.18\text{ s}$ (0–100%)
    
- **Peak time ($T_p$):** $\frac{\pi}{2}\text{ s} \approx 1.57\text{ s}$
    
- **Maximum overshoot ($\%M_p$):** $\approx 4.32\%$
    
- **Settling time ($T_s$):** $2\text{ s}$ (for $\pm 2\%$ criterion) or $1.5\text{ s}$ (for $\pm 5\%$ criterion)
    

### Question (d): Stability Range of $K$ Using the Routh–Hurwitz Method

#### Problem Statement

Determine the range of $K$ (written as $k$ in the text and $4K$ in the equation) for stability of the system given by the characteristic equation:

$$s^3 + 8s^2 + 2s + 4K = 0$$

using the **Routh–Hurwitz method**.

#### Step 1: Construct the Routh Array

The characteristic polynomial is of degree $n = 3$:

$$a_3 s^3 + a_2 s^2 + a_1 s^1 + a_0 s^0 = 0$$

where:

$$a_3 = 1, \quad a_2 = 8, \quad a_1 = 2, \quad a_0 = 4K$$

Arrange the first two rows from the coefficients:

- **$s^3$ row:** $a_3 = 1$, $\quad a_1 = 2$
    
- **$s^2$ row:** $a_2 = 8$, $\quad a_0 = 4K$
    

Now compute the **$s^1$ row** entry:

$$b_1 = \frac{(8)(2) - (1)(4K)}{8} = \frac{16 - 4K}{8} = 2 - 0.5K$$

_(Any subsequent term in the $s^1$ row is $0$.)_

Now compute the **$s^0$ row** entry:

$$c_1 = \frac{(b_1)(4K) - (8)(0)}{b_1} = 4K$$

The complete Routh array is:

| **Power of s** | **Column 1** | **Column 2** |
| -------------- | ------------ | ------------ |
| **$s^3$**      | $1$          | $2$          |
| **$s^2$**      | $8$          | $4K$         |
| **$s^1$**      | $2 - 0.5K$   | $0$          |
| **$s^0$**      | $4K$         | $0$          |
#### Step 2: Apply the Routh–Hurwitz Stability Condition

For a continuous-time system to be **strictly (asymptotically) stable**, all roots of the characteristic equation must lie strictly in the **open left half of the $s$-plane** ($\text{Re}(s) < 0$).

By the Routh–Hurwitz criterion, this holds **if and only if all elements in the first column of the Routh array have the same sign (all strictly positive, since the first entry $1 > 0$) and there are no sign changes**.

Therefore, we require every first-column term to be strictly greater than zero:

1. $s^3$ term: $1 > 0$ (always satisfied)
    
2. $s^2$ term: $8 > 0$ (always satisfied)
    
3. $s^1$ term:
    
    $$2 - 0.5K > 0 \implies 0.5K < 2 \implies K < 4$$
    
4. $s^0$ term:
    
    $$4K > 0 \implies K > 0$$
    

#### Step 3: State the Stability Range and Boundary Cases

- **Range of $K$ for asymptotic stability:**
    
    $$0 < K < 4$$
    
- **Boundary values (marginal stability / imaginary axis crossings):**
    
    - **At $K = 0$:** The $s^0$ row becomes $0$, giving a pole at the origin ($s = 0$)—the system is **marginally stable** (on the stability boundary).
        
    - **At $K = 4$:** The $s^1$ row becomes $0$ (an auxiliary row condition). The auxiliary equation from the $s^2$ row is:
        
        $$8s^2 + 4(4) = 0 \implies 8s^2 + 16 = 0 \implies s^2 + 2 = 0 \implies s = \pm j\sqrt{2}\text{ rad/s}$$
        
        Thus, at $K = 4$, the system has a pair of poles on the imaginary axis (sustained oscillations at $\omega = \sqrt{2}\text{ rad/s}$), making it **marginally stable**.
        
    - **For $K < 0$ or $K > 4$:** There is at least one sign change in the first column, meaning there is at least one pole in the right half-plane and the system is **unstable**.
        

#### Summary of Results for Question (d)

- **For stability ($0 < K < 4$):** All first-column elements are positive, so no poles lie in the right half-plane or on the imaginary axis.
    
- **Marginal stability at $K = 0$ and $K = 4$** (poles on the imaginary axis; sustained oscillation at $\omega = \sqrt{2}\text{ rad/s}$ when $K = 4$).
    
- **Unstable for $K < 0$ or $K > 4$.**
### Q. 3 (a): Advantages of State-Space Method & State-Space Model of the RC Network

#### Part 1: Two Main Advantages of State-Space Method over Transfer Function Method

1. **Applicable to Multiple-Input Multiple-Output (MIMO), Nonlinear, and Time-Varying Systems:** Classical transfer function models are restricted to Single-Input Single-Output (SISO), Linear Time-Invariant (LTI) systems, whereas state-space representation easily models complex MIMO systems, nonlinear dynamics, and time-varying parameters in a unified vector-matrix framework.
    
2. **Accounts for Non-Zero Initial Conditions & Internal States:** The transfer function approach assumes zero initial conditions and only relates the input to the output (hiding internal behavior, which can miss unstable pole-zero cancellations). State-space analysis incorporates arbitrary initial conditions directly and tracks all internal energy-storage variables (states) of the system.
    

#### Part 2: State-Space Model for the Electrical Network (Figure 3)

##### 1. Circuit Identification & State Variables

From Figure 3:

- Input voltage source: $u(t)$
    
- Two series resistors: $R_1 = R_2 = R = 1\text{ M}\Omega = 10^6\ \Omega$
    
- Two shunt capacitors: $C_1 = C_2 = C = 4.7\ \mu\text{F} = 4.7 \times 10^{-6}\text{ F}$
    
- State variables (voltages across the two capacitors, which are the energy-storage elements):
    
    - $x_1(t) = v_{C1}(t)$ (voltage at node 1 with respect to ground)
        
    - $x_2(t) = v_{C2}(t)$ (voltage at node 2 with respect to ground)
        
- Output voltage: $y(t) = x_2(t)$
    

Notice the time constant of each identical $RC$ section:

$$RC = (1 \times 10^6\ \Omega)(4.7 \times 10^{-6}\text{ F}) = 4.7\text{ s}, \qquad \frac{1}{RC} = \frac{1}{4.7} \approx 0.2128\text{ s}^{-1}$$

##### 2. Nodal Equations (KCL)

- **At Node 1 ($x_1$):** The sum of currents leaving node 1 is zero:
    
    $$\frac{x_1 - u}{R} + C\frac{dx_1}{dt} + \frac{x_1 - x_2}{R} = 0$$
    
    Multiply through by $R$:
    
    $$RC\dot{x}_1 = u - 2x_1 + x_2$$
    
    $$\dot{x}_1 = -\frac{2}{RC}x_1 + \frac{1}{RC}x_2 + \frac{1}{RC}u$$
    
- **At Node 2 ($x_2$):** The sum of currents leaving node 2 is zero:
    
    $$\frac{x_2 - x_1}{R} + C\frac{dx_2}{dt} = 0$$
    
    Multiply through by $R$:
    
    $$RC\dot{x}_2 = x_1 - x_2$$
    
    $$\dot{x}_2 = \frac{1}{RC}x_1 - \frac{1}{RC}x_2 + 0\cdot u$$
    
- **Output Equation:**
    
    $$y = x_2 = \begin{bmatrix} 0 & 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} + [0]u$$
    

##### 3. Standard Matrix Form ($\dot{\mathbf{x}} = \mathbf{Ax} + \mathbf{Bu}$, $\mathbf{y} = \mathbf{Cx} + \mathbf{Du}$)

In symbolic form:

$$\begin{bmatrix} \dot{x}_1 \\ \dot{x}_2 \end{bmatrix} = \begin{bmatrix} -\frac{2}{RC} & \frac{1}{RC} \\ \frac{1}{RC} & -\frac{1}{RC} \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} + \begin{bmatrix} \frac{1}{RC} \\ 0 \end{bmatrix} u, \qquad y = \begin{bmatrix} 0 & 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}$$

Substituting $RC = 4.7\text{ s}$ ($\frac{1}{4.7} \approx 0.2128$, $\frac{2}{4.7} \approx 0.4255$):

$$\begin{bmatrix} \dot{x}_1 \\ \dot{x}_2 \end{bmatrix} = \begin{bmatrix} -0.4255 & 0.2128 \\ 0.2128 & -0.2128 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} + \begin{bmatrix} 0.2128 \\ 0 \end{bmatrix} u$$

$$y = \begin{bmatrix} 0 & 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}$$
### Q. 3 (b): Individual Effects of P, I, and D Control on Time Response

For a closed-loop control system with error $e(t) = r(t) - y(t)$, each controller term affects transient and steady-state performance as follows:

1. **Proportional Control ($u_P(t) = K_p e(t)$):**
    
    - **Rise Time ($T_r$):** **Decreases** (faster initial response) because higher proportional gain $K_p$ increases the natural frequency $\omega_n$ and loop gain.
        
    - **Peak Overshoot ($\%M_p$):** **Increases** because increasing $K_p$ reduces the damping ratio $\zeta \propto \frac{1}{\sqrt{K_p}}$, making the system more oscillatory.
        
    - **Settling Time ($T_s$):** **Small change / slightly increases** (or stays roughly constant in an ideal second-order system since $\zeta\omega_n$ remains constant, though in higher-order systems excessive $K_p$ degrades relative stability and lengthens $T_s$).
        
    - **Steady-State Error ($e_{ss}$):** **Decreases** (inversely proportional to $1 + K_p G(0)$ for Type-0 systems), **but cannot be completely eliminated** for step inputs in Type-0 systems because a finite error is required to maintain a non-zero control output.
        
2. **Integral Control ($u_I(t) = K_i \int_0^t e(\tau)\,d\tau$):**
    
    - **Rise Time ($T_r$):** **Decreases** (speeds up the error accumulation), though initial action is slower than pure P control.
        
    - **Peak Overshoot ($\%M_p$):** **Increases significantly** because the integrator adds a pole at the origin ($1/s$), increasing system order/type and introducing a $-90^\circ$ phase lag that reduces phase margin and damping.
        
    - **Settling Time ($T_s$):** **Increases** (takes longer to settle due to stronger oscillations and lower damping).
        
    - **Steady-State Error ($e_{ss}$):** **Eliminates completely ($e_{ss} = 0$)** for a step input by increasing the system type by $1$ (making the position error constant $K_p \to \infty$).
        
3. **Derivative Control ($u_D(t) = K_d \frac{de(t)}{dt}$):**
    
    - **Rise Time ($T_r$):** **Small change / slightly increases** (acts as a brake when the error drops rapidly, slightly slowing the final approach to $100\%$).
        
    - **Peak Overshoot ($\%M_p$):** **Decreases significantly** because derivative action anticipates the rate of change of error, adding phase lead and increasing the effective damping ratio $\zeta$.
        
    - **Settling Time ($T_s$):** **Decreases** because higher damping ($\zeta\omega_n$ increases) damps out oscillations faster.
        
    - **Steady-State Error ($e_{ss}$):** **No direct effect**, because in steady state the error is constant ($\frac{de}{dt} = 0$), so the derivative output vanishes (however, by stabilizing the loop, it indirectly permits using a higher $K_p$ to reduce $e_{ss}$).
        

#### Summary Comparison Table,
| Controller Action (Increasing Gain) | Rise Time (Tr​) | Peak Overshoot (%Mp​) | Settling Time (Ts​) | Steady-State Error (ess​) |
| --------------------------------------- | ------------------- | ------------------------- | ----------------------- | ----------------------------- |
| Proportional ($K_p$)                | Decreases           | Increases                 | Small change            | Decreases (non-zero)          |
| Integral ($K_i$)                    | Decreases           | Increases                 | Increases               | Eliminates ($0$)          |
| Derivative ($K_d$)                  | Small change        | Decreases                 | Decreases               | No direct change              |
### Q. 4 (a): Root Locus Plot for $G(s) = \frac{K}{s(s+1)(s+4)}$ (Unity Feedback, $H(s)=1$)

#### Step 1: Open-Loop Poles and Zeros

- **Open-loop poles ($P$):** $s = 0, \ -1, \ -4$ $\implies n = 3$ poles (marked with $\times$).
    
- **Open-loop zeros ($Z$):** None $\implies m = 0$ finite zeros.
    
- Number of root locus branches: $N = \max(n, m) = 3$ (starting at $0, -1, -4$ for $K=0$, and all three tending to $\infty$ as $K \to \infty$).
    

#### Step 2: Real-Axis Segments

A point on the real axis lies on the root locus (for $K > 0$) if the total number of real poles and zeros to its **right** is **odd**:

- $(0, \infty)$: $0$ poles to the right (even) $\to$ **Not on root locus**.
    
- $(-1, 0)$: $1$ pole ($s = 0$) to the right (odd) $\to$ **On root locus**.
    
- $(-4, -1)$: $2$ poles ($s = 0, -1$) to the right (even) $\to$ **Not on root locus**.
    
- $(-\infty, -4)$: $3$ poles ($s = 0, -1, -4$) to the right (odd) $\to$ **On root locus**.
    

#### Step 3: Asymptotes (Angles and Centroid)

- **Number of asymptotes:** $n - m = 3 - 0 = 3$.
    
- **Angles of asymptotes:**
    
    $$\theta_q = \frac{(2q + 1)180^\circ}{n - m} = \frac{(2q + 1)180^\circ}{3}, \quad q = 0, 1, 2$$
    
    $$\theta_0 = 60^\circ, \qquad \theta_1 = 180^\circ, \qquad \theta_2 = 300^\circ \ (-60^\circ)$$
    
- **Centroid ($\sigma_a$):**
    
    $$\sigma_a = \frac{\sum \text{Real parts of poles} - \sum \text{Real parts of zeros}}{n - m} = \frac{(0 - 1 - 4) - 0}{3} = -\frac{5}{3} \approx -1.67$$
    

#### Step 4: Breakaway Point

The characteristic equation is:

$$1 + \frac{K}{s(s+1)(s+4)} = 0 \implies K = -(s^3 + 5s^2 + 4s)$$

Set $\frac{dK}{ds} = 0$:

$$\frac{dK}{ds} = -(3s^2 + 10s + 4) = 0 \implies 3s^2 + 10s + 4 = 0$$

Using the quadratic formula:

$$s = \frac{-10 \pm \sqrt{100 - 4(3)(4)}}{6} = \frac{-10 \pm \sqrt{52}}{6} = \frac{-10 \pm 7.211}{6}$$

- $s_1 = \frac{-2.789}{6} \approx -0.465$ (lies in the root-locus interval $(-1, 0)$ $\to$ **Valid breakaway point**).
    
- $s_2 = \frac{-17.211}{6} \approx -2.869$ (lies in $(-4, -1)$, which is not on the root locus for $K>0$ $\to$ **Invalid**).
    

At $s = -0.465$, the gain is $K = -((-0.465)^3 + 5(-0.465)^2 + 4(-0.465)) \approx 0.879$.

#### Step 5: Imaginary-Axis Crossings (Routh–Hurwitz Criterion)

Characteristic polynomial: $s^3 + 5s^2 + 4s + K = 0$.

- $s^3$ row: $1, \quad 4$
    
- $s^2$ row: $5, \quad K$
    
- $s^1$ row: $\frac{20 - K}{5}, \quad 0$
    
- $s^0$ row: $K$
    

Setting the $s^1$ row to zero gives the marginal gain:

$$20 - K = 0 \implies K_{\text{marginal}} = 20$$

Substitute $K = 20$ into the auxiliary equation from the $s^2$ row:

$$5s^2 + 20 = 0 \implies s^2 = -4 \implies s = \pm j2$$

#### Step 6: Sketch Description of the Root Locus

- **Pole at $s = -4$** moves left along the negative real axis toward $-\infty$ along the $180^\circ$ asymptote.
    
- **Poles at $s = 0$ and $s = -1$** move toward each other on the real segment $(-1, 0)$, collide and break away at **$s = -0.465$** ($K \approx 0.88$) at $\pm 90^\circ$, curve into the left half-plane, cross the imaginary axis at **$s = \pm j2$** ($K = 20$), and approach the asymptotes centered at **$\sigma_a = -1.67$** with angles **$\pm 60^\circ$**.
    
- The closed-loop system is stable for **$0 < K < 20$**.
### Q. 4 (b): Frequency Response Specifications & Calculations for $T(s) = \frac{64}{s^2 + 5s + 64}$

#### Part 1: Definitions of Frequency Response Specifications

1. **Resonant Peak ($M_r$):** The maximum value of the closed-loop frequency response magnitude $\vert{}T(j\omega)\vert{}$. A larger $M_r$ indicates a more oscillatory system (higher overshoot).
    
2. **Resonant Frequency ($\omega_r$):** The frequency (in rad/s) at which the maximum magnitude $M_r$ occurs.
    
3. **Bandwidth ($\text{BW}$):** The range of frequencies ($0 \le \omega \le \omega_c$ for a low-pass system) over which the closed-loop magnitude $\vert{}T(j\omega)\vert{}$ remains at or above $\frac{1}{\sqrt{2}} \approx 0.707$ (i.e., within $-3\text{ dB}$) of its zero-frequency (DC) value $\vert{}T(j0)\vert{}$.
    
4. **Cut-off Frequency ($\omega_c$):** The upper frequency at which the magnitude $\vert{}T(j\omega)\vert{}$ drops to $\frac{1}{\sqrt{2}}$ ($-3\text{ dB}$) of its DC gain $\vert{}T(j0)\vert{}$. (For a low-pass system starting at $\omega = 0$, $\text{BW} = \omega_c$).
    

#### Part 2: Calculations for $T(s) = \frac{64}{s^2 + 5s + 64}$

Comparing with the standard second-order transfer function $T(s) = \frac{\omega_n^2}{s^2 + 2\zeta\omega_n s + \omega_n^2}$:

1. **Natural Frequency ($\omega_n$):**
    
    $$\omega_n^2 = 64 \implies \omega_n = \sqrt{64} = 8\text{ rad/s}$$
    
2. **Damping Factor / Ratio ($\zeta$):**
    
    $$2\zeta\omega_n = 5 \implies \zeta = \frac{5}{2(8)} = \frac{5}{16} = 0.3125$$
    
    _(Note: Since $\zeta = 0.3125 < \frac{1}{\sqrt{2}} \approx 0.7071$, a distinct resonant peak exists.)_
    
3. **Resonant Peak ($M_r$):**
    
    $$M_r = \frac{1}{2\zeta\sqrt{1 - \zeta^2}} = \frac{1}{2(0.3125)\sqrt{1 - (0.3125)^2}}$$
    
    $$M_r = \frac{1}{0.625\sqrt{1 - 0.097656}} = \frac{1}{0.625\sqrt{0.902344}} = \frac{1}{0.625 \times 0.94992} \approx 1.684 \quad (\text{or } 4.53\text{ dB})$$
    
4. **Resonant Frequency ($\omega_r$):**
    
    $$\omega_r = \omega_n\sqrt{1 - 2\zeta^2} = 8\sqrt{1 - 2(0.3125)^2}$$
    
    $$\omega_r = 8\sqrt{1 - 2(0.097656)} = 8\sqrt{0.804688} = 8 \times 0.89704 \approx 7.176\text{ rad/s}$$
    
5. **Bandwidth ($\text{BW}$) and Cut-off Frequency ($\omega_c$):** For a standard second-order low-pass system, $\text{BW} = \omega_c$, given by:
    
    $$\omega_c = \text{BW} = \omega_n\sqrt{\left(1 - 2\zeta^2\right) + \sqrt{4\zeta^4 - 4\zeta^2 + 2}}$$
    
    Compute the inner terms with $\zeta^2 = 0.097656$ and $\zeta^4 = 0.009537$:
    
    - $1 - 2\zeta^2 = 0.804688$
        
    - $4\zeta^4 - 4\zeta^2 + 2 = 4(0.009537) - 4(0.097656) + 2 = 0.038147 - 0.390625 + 2 = 1.647522$
        
    - $\sqrt{1.647522} \approx 1.283558$
        
        $$\omega_c = \text{BW} = 8\sqrt{0.804688 + 1.283558} = 8\sqrt{2.088246} = 8 \times 1.44508 \approx 11.56\text{ rad/s}$$

### Q. 4 (c): Magnitude Bode Plot for $G(s) = \frac{160}{(s+2)(s+20)}$

#### Step 1: Convert $G(s)$ into Bode (Time-Constant) Standard Form

Factor out the constants from each pole factor:

$$G(s) = \frac{160}{2\left(1 + \frac{s}{2}\right) \cdot 20\left(1 + \frac{s}{20}\right)} = \frac{160}{40\left(1 + \frac{s}{2}\right)\left(1 + \frac{s}{20}\right)} = \frac{4}{\left(1 + \frac{s}{2}\right)\left(1 + \frac{s}{20}\right)}$$

Substitute $s = j\omega$:

$$G(j\omega) = \frac{4}{\left(1 + j\frac{\omega}{2}\right)\left(1 + j\frac{\omega}{20}\right)}$$

#### Step 2: Identify Factors, Corner Frequencies, and Slopes

1. **Constant Gain Factor ($K = 4$):**
    
    - Magnitude in dB: $20\log_{10}(4) \approx 20 \times 0.6021 = +12.04\text{ dB}$ (flat horizontal line at $12.04\text{ dB}$ for $\omega < 2\text{ rad/s}$).
        
2. **First Simple Pole at $\omega_{c1} = 2\text{ rad/s}$:**
    
    - Contributes $0\text{ dB/decade}$ for $\omega < 2\text{ rad/s}$, and **$-20\text{ dB/decade}$** for $\omega > 2\text{ rad/s}$.
        
3. **Second Simple Pole at $\omega_{c2} = 20\text{ rad/s}$:**
    
    - Contributes $0\text{ dB/decade}$ for $\omega < 20\text{ rad/s}$, and an additional **$-20\text{ dB/decade}$** for $\omega > 20\text{ rad/s}$.
        

#### Step 3: Asymptotic Magnitude Table (Key Points for Plotting)
| Frequency ω (rad/s)  | Active Slope                | Asymptotic Magnitude (dB)                    | Exact Magnitude $20\log_{10}\vert{}G(j\omega)\vert{}$ (dB) |
| -------------------- | --------------------------- | -------------------------------------------- | ---------------------------------------------------------- |
| $0.2$                | $0\text{ dB/dec}$           | $+12.04\text{ dB}$                           | $+12.00\text{ dB}$                                         |
| $2$ ($\omega_{c1}$)  | $0 \to -20\text{ dB/dec}$   | $+12.04\text{ dB}$                           | $12.04 - 3.01 - 0.04 = +8.99\text{ dB}$                    |
| $20$ ($\omega_{c2}$) | $-20 \to -40\text{ dB/dec}$ | $12.04 - 20\log_{10}(10) = -7.96\text{ dB}$  | $-7.96 - 0.04 - 3.01 = -11.01\text{ dB}$                   |
| $200$                | $-40\text{ dB/dec}$         | $-7.96 - 40\log_{10}(10) = -47.96\text{ dB}$ | $-48.00\text{ dB}$                                         |
#### Step 4: Gain Crossover Frequency ($\omega_{gc}$)

On the asymptotic plot, the $0\text{ dB}$ crossing lies between $\omega = 2\text{ rad/s}$ and $\omega = 20\text{ rad/s}$:

$$12.04 - 20\log_{10}\left(\frac{\omega_{gc}}{2}\right) = 0 \implies \log_{10}\left(\frac{\omega_{gc}}{2}\right) = \frac{12.04}{20} = 0.602 \implies \omega_{gc} = 2 \times 4 = 8\text{ rad/s}$$

_(Exact value: $\vert{}G(j\omega_{gc})\vert{} = 1 \implies \sqrt{\omega_{gc}^2 + 4}\sqrt{\omega_{gc}^2 + 400} = 160 \implies \omega_{gc} \approx 7.66\text{ rad/s}$.)_

#### Step 5: How to Draw the Graph on Semi-Log Paper

1. Label the horizontal axis ($\log_{10}\omega$) from $\omega = 0.1$ to $1000\text{ rad/s}$ and the vertical axis in $\text{dB}$ from $+20\text{ dB}$ down to $-60\text{ dB}$.
    
2. Draw a horizontal straight line at **$+12.04\text{ dB}$** from $\omega = 0.1$ to $\omega = 2\text{ rad/s}$.
    
3. From **$(2\text{ rad/s},\ +12.04\text{ dB})$**, draw a straight line with a slope of **$-20\text{ dB/decade}$** passing through **$(8\text{ rad/s},\ 0\text{ dB})$** down to **$(20\text{ rad/s},\ -7.96\text{ dB})$**.
    
4. From **$(20\text{ rad/s},\ -7.96\text{ dB})$**, draw a steeper straight line with a slope of **$-40\text{ dB/decade}$** passing through **$(200\text{ rad/s},\ -47.96\text{ dB})$**.
    
5. Sketch the smooth exact curve $3\text{ dB}$ below the corner points at $\omega = 2\text{ rad/s}$ ($+9.0\text{ dB}$) and $\omega = 20\text{ rad/s}$ ($-11.0\text{ dB}$).
### Q. 4 (d): Polar Plot Definition & Magnitude/Phase Concept via an RC Filter Circuit

#### Part 1: Definition of a Polar Plot

A **polar plot** of a sinusoidal transfer function $G(j\omega)$ is the graphical locus of the tip of the phasor $G(j\omega) = \vert{}G(j\omega)\vert{}\angle G(j\omega) = M\angle\phi$ traced in the complex plane (with real axis $\text{Re}[G(j\omega)]$ and imaginary axis $\text{Im}[G(j\omega)]$) as the input frequency $\omega$ varies continuously from **$0$ to $\infty$**. Each point on the curve corresponds to a specific frequency $\omega$, defined by its radial distance $M = \vert{}G(j\omega)\vert{}$ from the origin and its angle $\phi = \angle G(j\omega)$ measured counterclockwise from the positive real axis.

#### Part 2: Magnitude $M$ and Phase Angle $\phi$ Using a First-Order Low-Pass RC Filter

Consider a series $RC$ low-pass filter with input voltage $V_i(s)$ across the series combination and output voltage $V_o(s)$ taken across the capacitor $C$:

##### 1. Transfer Function

Using the voltage divider rule in the $s$-domain:

$$G(s) = \frac{V_o(s)}{V_i(s)} = \frac{\frac{1}{sC}}{R + \frac{1}{sC}} = \frac{1}{1 + sRC} = \frac{1}{1 + sT}$$

where $T = RC$ is the circuit time constant.

Substitute $s = j\omega$:

$$G(j\omega) = \frac{1}{1 + j\omega T} = \frac{1 - j\omega T}{1 + \omega^2 T^2} = \underbrace{\frac{1}{1 + \omega^2 T^2}}_{\text{Re}[G(j\omega)]} + j\underbrace{\left(\frac{-\omega T}{1 + \omega^2 T^2}\right)}_{\text{Im}[G(j\omega)]}$$

##### 2. Magnitude ($M$) and Phase Angle ($\phi$) Expressions

- **Magnitude ($M$):**
    
    $$M(\omega) = \vert{}G(j\omega)\vert{} = \frac{1}{\sqrt{1 + (\omega T)^2}} = \frac{1}{\sqrt{1 + (\omega RC)^2}}$$
    
- **Phase Angle ($\phi$):**
    
    $$\phi(\omega) = \angle G(j\omega) = -\tan^{-1}(\omega T) = -\tan^{-1}(\omega RC)$$
    

##### 3. Physical Behavior Across Frequencies
| **Frequency ω**                       | Magnitude $M = \vert{}G(j\omega)\vert{}$ | Phase Angle $\phi = \angle G(j\omega)$ | Coordinates $(M\angle\phi)$ | **Physical Interpretation**                                                          |
| ------------------------------------- | ---------------------------------------- | -------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------ |
| **$\omega = 0$ (DC)**                 | $1$                                      | $0^\circ$                              | $1\angle 0^\circ$           | Capacitor acts as an open circuit; output equals input in magnitude and phase.       |
| **$\omega = \frac{1}{RC}$ (Cut-off)** | $\frac{1}{\sqrt{2}} \approx 0.707$       | $-45^\circ$                            | $0.707\angle -45^\circ$     | Half-power ($-3\text{ dB}$) point; output lags input by $45^\circ$.                  |
| **$\omega \to \infty$**               | $0$                                      | $-90^\circ$                            | $0\angle -90^\circ$         | Capacitor acts as a short circuit; output attenuates to zero and lags by $90^\circ$. |
##### 4. Resulting Polar Plot Geometry

Eliminating $\omega T$ from the real part $X = \frac{1}{1 + \omega^2 T^2}$ and imaginary part $Y = \frac{-\omega T}{1 + \omega^2 T^2}$ yields:

$$\left(X - \frac{1}{2}\right)^2 + Y^2 = \left(\frac{1}{2}\right)^2, \quad Y \le 0$$

Thus, as $\omega$ increases from $0$ to $\infty$, the polar plot of the $RC$ low-pass filter traces a **semicircle in the fourth quadrant** of diameter $1$, starting at $(1, 0)$ for $\omega = 0$, passing through $(0.5, -0.5)$ at $\omega = \frac{1}{RC}$ (where $M = 0.707$, $\phi = -45^\circ$), and terminating tangentially to the negative imaginary axis at the origin $(0, 0)$ as $\omega \to \infty$.
ref. https://share.gemini.google/Stwj9nDd1O14