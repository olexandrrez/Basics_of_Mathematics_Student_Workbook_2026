# Problem 10 — Solution

## 1. Problem Statement

The hyperbola $x^2-z^2=1$ lies in the plane $y=0$. Rotate it about the $x$-axis. Find the equation of the surface of revolution. Determine its sections at $x=0$ and $x=2$, then identify the resulting surface.

## 2. Theoretical Background and Concepts

Rotating a curve in the $xz$-plane about the $x$-axis moves each point $(x_0,0,z_0)$ along a circle of radius $|z_0|$ in the plane $x=x_0$. A point $(x,y,z)$ lies on the surface exactly when its distance to the $x$-axis, $\sqrt{y^2+z^2}$, equals $|z_0|$ for a curve point with the same $x$. In practice: **replace $z^2$ by $y^2+z^2$** in the equation of the curve. A surface $\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}-\dfrac{z^2}{c^2}=1$ is a hyperboloid of two sheets with axis along $x$.

## 3. Detailed Step-by-Step Solution

**Equation.** Replace $z^2$ by $y^2+z^2$ in $x^2-z^2=1$:
$$\boxed{x^2-y^2-z^2=1}.$$

**Section $x=0$:** $-y^2-z^2=1$, i.e. $y^2+z^2=-1$, which has **no real points**: the section is empty. (The original hyperbola has $x^2=1+z^2\ge1$, so it never reaches $x=0$.)

**Section $x=2$:** $4-y^2-z^2=1$, i.e.
$$y^2+z^2=3,$$
a **circle** of radius $\sqrt3$ centred at $(2,0,0)$ in the plane $x=2$.

**Identification.** Sections $x=h$ are empty for $|h|<1$, single points $(\pm1,0,0)$ for $|h|=1$, and circles of radius $\sqrt{h^2-1}$ for $|h|>1$. The surface consists of two separate pieces ($x\ge1$ and $x\le-1$): a $\boxed{\text{hyperboloid of two sheets (of revolution about the } x\text{-axis)}}$ with vertices $(\pm1,0,0)$.

## 4. Verification and Consistency Checks

- In the plane $y=0$ the equation gives back $x^2-z^2=1$, the original hyperbola ✓.
- The hyperbola points at $x=2$ are $(2,0,\pm\sqrt3)$ (since $z^2=4-1=3$); rotating them about the $x$-axis gives a circle of radius $\sqrt3$ — exactly the section found ✓.
- The point $(2,\sqrt3,0)$: $4-3-0=1$ ✓.
- The sign pattern (one plus, two minus, right side $+1$) matches the two-sheet hyperboloid, the same type as in Problem 4 but with axis $x$ instead of $z$.
