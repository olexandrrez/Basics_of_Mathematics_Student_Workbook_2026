# Problem 3 — Solution

## 1. Problem Statement

Consider the surface
$$\frac{x^2}{4}+\frac{y^2}{9}-z^2=1.$$
Find its cross-sections at $z=0$ and $z=1$. Write the equations in standard form, calculate the semiaxes of both sections, and use the results to classify the surface.

## 2. Theoretical Background and Concepts

The surface $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}-\dfrac{z^2}{c^2}=1$ (two plus signs, one minus sign, right side $+1$) is a **hyperboloid of one sheet**. Its horizontal sections
$$\frac{x^2}{a^2}+\frac{y^2}{b^2}=1+\frac{h^2}{c^2}$$
are ellipses for **every** $h$, smallest at $h=0$ (the "waist") and growing as $|h|$ increases; its vertical sections are hyperbolas. The surface is connected (one piece).

## 3. Detailed Step-by-Step Solution

**Section $z=0$:**
$$\frac{x^2}{4}+\frac{y^2}{9}=1,$$
an ellipse with semiaxes $2$ (along $x$) and $3$ (along $y$).

**Section $z=1$:**
$$\frac{x^2}{4}+\frac{y^2}{9}=2\ \Longrightarrow\ \frac{x^2}{8}+\frac{y^2}{18}=1,$$
an ellipse with semiaxes $\sqrt8=2\sqrt2\approx2.83$ and $\sqrt{18}=3\sqrt2\approx4.24$.

**Classification.** The horizontal sections are ellipses that exist for every height and become larger (by the factor $\sqrt2$ at $z=1$) as one moves away from $z=0$. For comparison, the vertical section $x=0$ is $\frac{y^2}{9}-z^2=1$, a hyperbola. Therefore the surface is a $\boxed{\text{hyperboloid of one sheet}}$ with axis along $z$ and the smallest ellipse at $z=0$.

## 4. Verification and Consistency Checks

- The point $(2\sqrt2,0,1)$: $\frac84+0-1=1$ ✓; the point $(0,3\sqrt2,1)$: $0+\frac{18}9-1=1$ ✓.
- In general the semiaxes at height $h$ are $2\sqrt{1+h^2}$ and $3\sqrt{1+h^2}$; for $h=1$ this gives $2\sqrt2$ and $3\sqrt2$ ✓.
- The sections are never empty (the right side $1+h^2\ge1>0$), which rules out the two-sheet hyperboloid, and they are not bounded in $h$, which rules out the ellipsoid.
