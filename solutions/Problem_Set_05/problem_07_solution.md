# Problem 7 — Solution

## 1. Problem Statement

Find the intersection points of the ellipse and line
$$\frac{x^2}{4}+y^2=1,\qquad y=\frac{x}{2}.$$

## 2. Theoretical Background and Concepts

Intersection points of a curve and a line are the common solutions of their equations. Substituting the line into a second-degree equation gives a quadratic equation in one variable: two real roots mean the line is a secant, a double root means it is tangent, and no real roots mean it misses the curve.

## 3. Detailed Step-by-Step Solution

Substitute $y=\frac x2$, so $y^2=\frac{x^2}4$:
$$\frac{x^2}{4}+\frac{x^2}{4}=1\ \Longrightarrow\ \frac{x^2}{2}=1\ \Longrightarrow\ x^2=2\ \Longrightarrow\ x=\pm\sqrt2.$$
With $y=\frac x2$:
$$\boxed{\left(\sqrt2,\tfrac{\sqrt2}{2}\right)\ \text{and}\ \left(-\sqrt2,-\tfrac{\sqrt2}{2}\right)}.$$
There are two distinct roots, so the line is a secant.

## 4. Verification and Consistency Checks

At either point $\frac{x^2}4=\frac12$ and $y^2=\frac12$, so $\frac12+\frac12=1$ ✓, and $y=x/2$ holds by construction ✓. The line passes through the centre of the ellipse, so the two intersection points are symmetric with respect to the origin, as found.
