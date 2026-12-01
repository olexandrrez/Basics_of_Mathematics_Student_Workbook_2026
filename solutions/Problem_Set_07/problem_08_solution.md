# Problem 8 — Solution

## 1. Problem Statement

The parabola $z=x^2$ in the plane $y=0$ is rotated about the $z$-axis. Find the equation of the resulting surface. Determine its horizontal cross-sections at $z=0$, $z=1$ and $z=4$, and identify the surface.

## 2. Theoretical Background and Concepts

When a curve in the $xz$-plane is rotated about the $z$-axis, each of its points $(x_0,0,z_0)$ describes a horizontal circle of radius $|x_0|$ around the axis. A point $(x,y,z)$ lies on the surface of revolution exactly when its distance to the $z$-axis, $\sqrt{x^2+y^2}$, equals $|x_0|$ for a point of the curve at the same height. In practice: **replace $|x|$ by $\sqrt{x^2+y^2}$** (so $x^2$ by $x^2+y^2$) in the equation of the curve.

## 3. Detailed Step-by-Step Solution

**Equation.** The curve is $z=x^2$; replacing $x^2$ by $x^2+y^2$:
$$\boxed{z=x^2+y^2}.$$

**Horizontal sections** $z=h$: $x^2+y^2=h$.
- $z=0$: $x^2+y^2=0$, the **single point** $(0,0,0)$ (the vertex).
- $z=1$: $x^2+y^2=1$, a **circle** of radius $1$ centred at $(0,0,1)$.
- $z=4$: $x^2+y^2=4$, a **circle** of radius $2$ centred at $(0,0,4)$.

(For $z<0$ the sections are empty.)

**Identification.** A $\boxed{\text{paraboloid of revolution (circular paraboloid)}}$ with vertex at the origin, opening upward along the $z$-axis.

## 4. Verification and Consistency Checks

- In the plane $y=0$ the surface gives back $z=x^2$, the original parabola ✓.
- The radius at height $h$ is $\sqrt h$: $\sqrt1=1$ and $\sqrt4=2$ ✓. These are exactly the $|x|$-values of the parabola points $(\pm1,0,1)$ and $(\pm2,0,4)$, as rotation requires.
- The point $(0,2,4)$ (the rotated image of $(2,0,4)$ by $90^\circ$) satisfies $0+4=4$ ✓.
