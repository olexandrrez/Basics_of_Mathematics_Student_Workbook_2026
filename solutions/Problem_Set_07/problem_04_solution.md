# Problem 4 — Solution

## 1. Problem Statement

For the surface
$$\frac{z^2}{4}-x^2-y^2=1,$$
find the horizontal cross-sections at $z=0$, $z=2$ and $z=3$. Explain which sections are empty, a point or a circle. Determine the two vertices and identify the surface.

## 2. Theoretical Background and Concepts

The surface $\dfrac{z^2}{c^2}-\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}=1$ (one plus sign, two minus signs) is a **hyperboloid of two sheets** with axis along $z$. Its horizontal sections
$$\frac{x^2}{a^2}+\frac{y^2}{b^2}=\frac{h^2}{c^2}-1$$
are empty for $|h|<c$, a single point for $|h|=c$, and ellipses (circles when $a=b$) for $|h|>c$. The points $(0,0,\pm c)$ are the **vertices**.

## 3. Detailed Step-by-Step Solution

Rewrite the section at height $z=h$:
$$x^2+y^2=\frac{h^2}{4}-1.$$

- **$z=0$:** $x^2+y^2=-1$. A sum of squares cannot be negative, so the section is **empty**.
- **$z=2$:** $x^2+y^2=1-1=0$, so $x=y=0$: the section is the **single point** $(0,0,2)$.
- **$z=3$:** $x^2+y^2=\frac94-1=\frac54$: a **circle** with centre $(0,0,3)$ and radius $\frac{\sqrt5}{2}\approx1.12$.

**Vertices.** On the $z$-axis ($x=y=0$): $\frac{z^2}4=1\Rightarrow z=\pm2$, so the vertices are $\boxed{(0,0,2)\text{ and }(0,0,-2)}$.

**Identification.** There are no points with $|z|<2$, so the surface consists of two separate pieces ($z\ge2$ and $z\le-2$), with circular sections growing as $|z|$ increases. It is a $\boxed{\text{hyperboloid of two sheets}}$ (of revolution about the $z$-axis, since $a=b=1$).

## 4. Verification and Consistency Checks

- $\left(\frac{\sqrt5}{2},0,3\right)$: $\frac94-\frac54-0=1$ ✓.
- By symmetry in $z$, the section $z=-3$ is the same circle and $z=-2$ gives the other vertex, consistent with two symmetric sheets.
- The vertical section $y=0$ is $\frac{z^2}{4}-x^2=1$, a hyperbola opening up and down with vertices $z=\pm2$ — matching the vertices found.
