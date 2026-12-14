---
title: Mechanics - Rapid Revision Sheet
subject: AL Physics
source: "[[Lesson 02 - Mechanics]]"
tags:
  - AL-Physics
  - Lesson-02
  - Mechanics
---

# ⚡ Mechanics — Rapid Revision Sheet

> [!INFO] Source
> Condensed strictly from [[Lesson 02 - Mechanics]] — formulas and stated points only, nothing added.

---

## 1. Kinematics (2.1)

**Core equations (constant $a$ only):**

$$v = u + at \qquad s = ut + \tfrac{1}{2}at^2 \qquad v^2 = u^2 + 2as \qquad s = \left(\tfrac{u+v}{2}\right)t$$

$$s_n = u + \tfrac{1}{2}a(2n-1) \quad \text{(displacement in } n^{\text{th}}\text{ second)}$$

**Graphs:**

| Graph | Gradient | Area |
| :--- | :--- | :--- |
| $s$–$t$ | $v = ds/dt$ | — |
| $v$–$t$ | $a = dv/dt$ | displacement $s = \int v\,dt$ |
| $a$–$t$ | jerk | $\Delta v$ |

- Distance $= \sum|\text{area}|$; displacement $= \sum(\text{signed area})$.
- $s$–$t$ parabola $\Rightarrow$ constant $a$; straight line $\Rightarrow$ constant $v$.

**Vertical motion** (up positive, $a=-g$):

$$t_{\text{up}} = \frac{u}{g} \qquad H_{\max} = \frac{u^2}{2g} \qquad T = \frac{2u}{g} \qquad v_{\text{return}} = -u$$

**Relative motion:** $\vec v_{A/B} = \vec v_A - \vec v_B$

**River crossing** (width $d$, current $v_w$, boat speed in water $v_{b/w}$):

- Shortest time: $t_{\min} = \dfrac{d}{v_{b/w}}$, drift $= \dfrac{v_w d}{v_{b/w}}$
- Zero drift: $\sin\alpha = \dfrac{v_w}{v_{b/w}}$ (steer upstream), $t = \dfrac{d}{\sqrt{v_{b/w}^2 - v_w^2}}$ — needs $v_{b/w} > v_w$

**Projectile** (angle $\theta$ above horizontal):

$$v_x = u\cos\theta,\quad v_y = u\sin\theta - gt$$
$$T = \frac{2u\sin\theta}{g} \qquad H_{\max} = \frac{u^2\sin^2\theta}{2g} \qquad R = \frac{u^2\sin 2\theta}{g}$$
$$y = x\tan\theta - \frac{gx^2}{2u^2\cos^2\theta} = x\tan\theta - \frac{gx^2(1+\tan^2\theta)}{2u^2}$$

- $R_{\max} = u^2/g$ at $45^\circ$; $\theta$ and $90^\circ-\theta$ give the **same** $R$.

---

## 2. Forces, Moments & Centre of Gravity (2.2)

$$R = \sqrt{P^2 + Q^2 + 2PQ\cos\theta}, \qquad \tan\alpha = \frac{Q\sin\theta}{P + Q\cos\theta}$$

$$\Sigma X = \sum F_i\cos\theta_i,\quad \Sigma Y = \sum F_i\sin\theta_i,\quad R = \sqrt{(\Sigma X)^2 + (\Sigma Y)^2}$$

$$\tau = F\,d_\perp \qquad \tau_{\text{couple}} = F \times d \ \ (\text{same about every point; } \Sigma F = 0)$$

**Centre of gravity — standard bodies:**

| Body | CG from base / reference |
| :--- | :--- |
| Uniform rod, length $L$ | $L/2$ |
| Triangular lamina | $h/3$ from base (centroid) |
| Semicircular lamina, radius $r$ | $4r/3\pi$ from diameter |
| Solid hemisphere | $3r/8$ from base |
| Hollow hemispherical shell | $r/2$ from base |
| Solid cone | $h/4$ from base |
| Hollow cone | $h/3$ from base |

**Composite bodies:** $\bar x = \dfrac{\sum m_i x_i}{\sum m_i}$; with a cavity, **subtract**: $\bar x = \dfrac{A_1x_1 - A_2x_2}{A_1 - A_2}$

**Slide vs topple** (block width $b$, height $h$, pull $P$ at height $y$):
- Slides: $P \ge \mu_s Mg$; Topples: $P \ge \dfrac{Mgb}{2y}$
- Slides first if $\mu_s < \dfrac{b}{2y}$; topples first if $\mu_s > \dfrac{b}{2y}$
- On incline: slides first if $\mu_s < b/h$, topples first if $\mu_s > b/h$

---

## 3. Newton's Laws, Momentum & Friction (2.3)

$$\vec F_{\text{net}} = \frac{d\vec p}{dt} = m\vec a \qquad 1\,\text{N} = 1\,\text{kg m s}^{-2}$$

- Action–reaction: equal, opposite, **on different bodies** $\Rightarrow$ never cancel.
- Non-inertial frame: add pseudo force $\vec F_{\text{pseudo}} = -m\vec a_{\text{frame}}$.
- $m_i = F/a$ (inertial) $\equiv m_g = W/g$ (gravitational).

**Elevator:** $N = m(g+a)$ going up / $N = m(g-a)$ going down; $a=g \Rightarrow N=0$.

**Atwood machine:** $a = \left(\dfrac{m_1 - m_2}{m_1 + m_2}\right)g$, $\quad T = \left(\dfrac{2m_1m_2}{m_1 + m_2}\right)g$

**Impulse–momentum:** $\vec J = \vec F_{\text{avg}}\Delta t = \Delta\vec p = mv - mu$ (area under $F$–$t$)

**Momentum conservation:** $\Sigma\vec F_{\text{ext}} = 0 \Rightarrow \Sigma\vec p_i = \Sigma\vec p_f$

**Friction:**
$$0 \le F_s \le \mu_s R, \qquad F_{\text{lim}} = \mu_s R, \qquad F_k = \mu_k R \ (\mu_k < \mu_s)$$
$$\tan\lambda = \mu_s, \qquad \theta_{\text{repose}} = \lambda \ (\tan\theta_{\text{repose}} = \mu_s)$$

---

## 4. Equilibrium of Rigid Bodies (2.4)

1. $\Sigma F_x = 0$, $\Sigma F_y = 0$ (translation)
2. $\Sigma\tau = 0$ about **any** point (rotation)

**Three non-parallel coplanar forces:** must be **concurrent** → triangle of forces closes → **Lami:**

$$\frac{P}{\sin\alpha} = \frac{Q}{\sin\beta} = \frac{R}{\sin\gamma}$$

| State | CG on displacement | PE |
| :--- | :--- | :--- |
| Stable | rises | local min (restoring torque) |
| Unstable | falls | local max |
| Neutral | unchanged | constant |

---

## 5. Work, Energy, Power & Collisions (2.5)

$$W = \int F\,dx \qquad F(x) = -\frac{dU}{dx}$$

Equilibrium: $dU/dx = 0$; stable if $d^2U/dx^2 > 0$, unstable if $< 0$.

**Springs:**
$$E = \tfrac{1}{2}kx^2 = \tfrac{1}{2}Fx = \frac{F^2}{2k}$$
- Series: $\dfrac{1}{k_{\text{eq}}} = \dfrac{1}{k_1} + \dfrac{1}{k_2}$ — Parallel: $k_{\text{eq}} = k_1 + k_2$

**Energy:**
$$W_{\text{net}} = \Delta E_k = \tfrac{1}{2}mv^2 - \tfrac{1}{2}mu^2 \qquad E_k + E_p = \text{const}\ (W_{\text{nc}} = 0)$$

**Power / vehicles:**
$$P = Fv \Rightarrow F_{\text{engine}} = \frac{P}{v} \qquad a = \frac{1}{M}\left(\frac{P}{v} - F_{\text{res}}\right)$$
$$v_{\max} = \frac{P}{F_{\text{res}}} \qquad \text{(incline: } v_{\max} = \frac{P}{F_{\text{res}} + Mg\sin\theta}\text{)}$$

**Collisions:**
$$e = \frac{v_2 - v_1}{u_1 - u_2}$$
- $e=1$: elastic; equal masses **exchange velocities** ($v_1 = u_2$, $v_2 = u_1$)
- $0<e<1$: $\Delta E_k = \dfrac{1}{2}\left(\dfrac{m_1m_2}{m_1+m_2}\right)(1-e^2)(u_1-u_2)^2$
- $e=0$: coalesce, $V = \dfrac{m_1u_1 + m_2u_2}{m_1+m_2}$

---

## 6. Circular Motion & Rotation (2.6)

$$\omega = \frac{v}{r} = 2\pi f = \frac{2\pi}{T} \qquad a_c = \frac{v^2}{r} = \omega^2 r = v\omega \qquad F_c = \frac{mv^2}{r} = m\omega^2 r$$

| Situation | Condition |
| :--- | :--- |
| Flat curve (friction) | $v_{\max} = \sqrt{\mu_s rg}$ |
| Banked, no friction | $\tan\theta = \dfrac{v^2}{rg}$ |
| Banked + friction | $v_{\max} = \sqrt{rg\,\dfrac{\tan\theta + \mu}{1 - \mu\tan\theta}}$ |
| Vertical circle (string) | $v_{\text{top}} \ge \sqrt{rg}$, $v_{\text{bottom}} \ge \sqrt{5rg}$, $T_{\text{bot}} - T_{\text{top}} = 6mg$ |

**Rotation:**
$$\tau_{\text{net}} = I\alpha \qquad E_{k,\text{rot}} = \tfrac{1}{2}I\omega^2 \qquad P = \tau\omega \qquad I = \sum m_ir_i^2 = \int r^2\,dm$$

| Body | $I$ |
| :--- | :--- |
| Rod, centre / end | $\frac{1}{12}ML^2$ / $\frac{1}{3}ML^2$ |
| Disc, perpendicular / diameter | $\frac{1}{2}MR^2$ / $\frac{1}{4}MR^2$ |
| Ring, perpendicular | $MR^2$ |
| Solid cylinder, axis | $\frac{1}{2}MR^2$ |
| Solid sphere | $\frac{2}{5}MR^2$ |
| Hollow spherical shell | $\frac{2}{3}MR^2$ |

$$I = I_{\text{cm}} + Md^2 \ (\text{parallel axis}) \qquad I_z = I_x + I_y \ (\text{lamina})$$

**Rolling without slipping:** $v_{\text{cm}} = R\omega$, $a_{\text{cm}} = R\alpha$
$$E_k = \tfrac{1}{2}Mv_{\text{cm}}^2\left(1 + \frac{k^2}{R^2}\right) \qquad a_{\text{cm}} = \frac{g\sin\theta}{1 + k^2/R^2}$$

$$\Sigma\tau_{\text{ext}} = 0 \Rightarrow I_1\omega_1 = I_2\omega_2$$

---

## 7. Hydrostatics (2.7)

$$P = h\rho g \qquad P_{\text{total}} = P_{\text{atm}} + h\rho g$$

- U-tube: $h_1\rho_1 = h_2\rho_2$
- Hare's apparatus: $h_1 = \left(\dfrac{\rho_2}{\rho_1}\right)h_2$; graph $h_1$ vs $h_2$ → gradient $\rho_2/\rho_1$ (kills end error)

**Pascal / hydraulics:**
$$\frac{F_1}{A_1} = \frac{F_2}{A_2} \qquad F_1d_1 = F_2d_2$$

**Archimedes & flotation:**
$$U = V_{\text{sub}}\,\rho_{\text{fluid}}\,g \qquad W_{\text{app}} = W\left(1 - \frac{\rho_{\text{fluid}}}{\rho_{\text{solid}}}\right) \qquad \frac{V_{\text{sub}}}{V_{\text{total}}} = \frac{\rho_{\text{solid}}}{\rho_{\text{fluid}}}$$

**Hydrometer:**
$$x = \frac{M}{a\rho} - \frac{V_0}{a} \qquad \left|\frac{dx}{d\rho}\right| = \frac{M}{a\rho^2}$$
Sensitive with **big bulb mass $M$**, **narrow stem $a$**; graduations **closer at bottom** (high $\rho$).

---

## 8. Fluid Dynamics (2.8)

Ideal fluid: incompressible, non-viscous, steady, irrotational.

$$A_1v_1 = A_2v_2 = Q \qquad P + \tfrac{1}{2}\rho v^2 + \rho gh = \text{constant}$$

$$v_{\text{efflux}} = \sqrt{2gh} \quad \text{(Torricelli)}$$

$$Q_{\text{Venturi}} = A_1A_2\sqrt{\frac{2(P_1-P_2)}{\rho(A_1^2-A_2^2)}} = A_1A_2\sqrt{\frac{2h\rho_m g}{\rho(A_1^2-A_2^2)}}$$

$$v_{\text{Pitot}} = \sqrt{\frac{2(P_{\text{stag}} - P_0)}{\rho}} = \sqrt{\frac{2h\rho_m g}{\rho}}$$

- **Lift:** higher speed on top $\Rightarrow$ lower pressure $\Rightarrow F = (P_{\text{bottom}} - P_{\text{top}})A$
- **Siphon:** $h_{\max} < \dfrac{P_{\text{atm}}}{\rho g}$

---

## 9. Points People Get Wrong (all from the note)

- [ ] A couple's torque is the **same about every point** in the plane; $\Sigma F = 0$, so it causes **pure rotation** only.
- [ ] On a $v$–$t$ graph, areas **below** the axis are negative displacement; total distance $= \sum|\text{area}|$.
- [ ] Action and reaction act **simultaneously on different bodies**, so they never cancel.
- [ ] $\mu_k < \mu_s$; the angle of repose equals the angle of friction, $\tan\theta_{\text{repose}} = \mu_s$.
- [ ] Rolling KE includes **both** terms: $\frac12Mv_{\text{cm}}^2\left(1 + k^2/R^2\right)$.
- [ ] Vertical circle: $v_{\text{top}} \ge \sqrt{rg}$, $v_{\text{bottom}} \ge \sqrt{5rg}$, $T_{\text{bot}} - T_{\text{top}} = 6mg$.
- [ ] Venturi/Pitot: **manometer liquid** density $\rho_m$ sits in the head term; **flowing fluid** density $\rho$ sits in the velocity term.
- [ ] Upthrust uses **submerged volume** only: $U = V_{\text{sub}}\rho_{\text{fluid}}g$.
- [ ] Hare's apparatus: heights are **inversely** proportional to density, $\frac{h_1}{h_2} = \frac{\rho_2}{\rho_1}$.
- [ ] Hydrometer: submerged depth is inversely proportional to density, so graduations are **closer at the bottom** (high $\rho$).
- [ ] Complementary angles $\theta$ and $(90^\circ - \theta)$ give the same range because $\sin(180^\circ - 2\theta) = \sin 2\theta$.
- [ ] On an incline, slide-before-topple is decided by $\mu_s$ vs $b/h$.

---

## 10. Worked Examples (condensed)

- **Cliff projectile:** split $u$ → $s_y = -h$ in $s = ut + \frac12at^2$ → $t$ → $x = u_xt$ → $v_y = u_y - gt$ → $v,\phi$.
- **Ladder:** $R_f = Mg$, $F_f = N_w$, moments about foot → $N_w = \dfrac{Mg}{2\tan\theta}$ → $\mu_{\min} = \dfrac{1}{2\tan\theta}$.
- **Cylinder rolling down incline:** $Mg\sin\theta - F = Ma$, $FR = \frac12MR^2\alpha$ → $a = \frac23 g\sin\theta$, $\mu_{s,\min} = \frac13\tan\theta$.
