# Problem 2 — Solution

## 1. Problem Statement

Consider the surface
$$\frac{x^2}{9}+\frac{y^2}{4}+z^2=1.$$
Find its intersections with the three coordinate axes. Set $z=0$ and then $z=\frac{\sqrt3}{2}$ to obtain two horizontal cross-sections. Write each section in standard form and give its semiaxes. Identify the surface.

## 2. Theoretical Background and Concepts

The surface $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}+\dfrac{z^2}{c^2}=1$ is an **ellipsoid** with semiaxes $a,b,c$ along the coordinate axes. Its horizontal sections $z=h$ satisfy $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1-\dfrac{h^2}{c^2}$: for $|h|<c$ they are ellipses that shrink as $|h|$ grows, for $|h|=c$ a single point, and for $|h|>c$ they are empty. Dividing by the right-hand side gives the standard form of the section.

## 3. Detailed Step-by-Step Solution

Here $a=3$, $b=2$, $c=1$.

**Axis intercepts** (set the other two coordinates to 0):
- $x$-axis: $x^2/9=1\Rightarrow x=\pm3$: $(\pm3,0,0)$;
- $y$-axis: $y^2/4=1\Rightarrow y=\pm2$: $(0,\pm2,0)$;
- $z$-axis: $z^2=1\Rightarrow z=\pm1$: $(0,0,\pm1)$.

**Section $z=0$:**
$$\frac{x^2}{9}+\frac{y^2}{4}=1,$$
an ellipse with semiaxes $3$ (along $x$) and $2$ (along $y$).

**Section $z=\frac{\sqrt3}{2}$:** $z^2=\frac34$, so
$$\frac{x^2}{9}+\frac{y^2}{4}=\frac14\ \Longrightarrow\ \frac{x^2}{9/4}+\frac{y^2}{1}=1,$$
an ellipse with semiaxes $\frac32$ (along $x$) and $1$ (along $y$).

**Identification:** an $\boxed{\text{ellipsoid}}$ centred at the origin with semiaxes $3,2,1$.

## 4. Verification and Consistency Checks

- The point $\left(\frac32,0,\frac{\sqrt3}2\right)$ lies on the surface: $\frac{9/4}{9}+0+\frac34=\frac14+\frac34=1$ ✓.
- The section at height $h$ has semiaxes $3\sqrt{1-h^2}$ and $2\sqrt{1-h^2}$; for $h=\frac{\sqrt3}{2}$ the factor is $\sqrt{1/4}=\frac12$, giving $\frac32$ and $1$ ✓.
- All sections are bounded and shrink to the points $(0,0,\pm1)$, so the surface is bounded and closed, as an ellipsoid must be.
