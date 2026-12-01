# Problem 3 — Solution

## 1. Problem Statement

Put
$$4x^2+9y^2-8x+36y+4=0$$
into canonical form. State its centre, semiaxes, and foci.

## 2. Theoretical Background and Concepts

An equation $Ax^2+Cy^2+Dx+Ey+F=0$ with $A,C>0$ and no $xy$ term describes an axis-parallel ellipse (or a point, or the empty set). Completing the square in each variable — after factoring out the leading coefficient — gives
$$\frac{(x-h)^2}{a^2}+\frac{(y-k)^2}{b^2}=1,$$
with centre $(h,k)$ and semiaxes $a,b$. If $a>b$, the foci are $(h\pm c,k)$ with $c^2=a^2-b^2$.

## 3. Detailed Step-by-Step Solution

$$4(x^2-2x)+9(y^2+4y)+4=0,$$
$$4\big[(x-1)^2-1\big]+9\big[(y+2)^2-4\big]+4=0,$$
$$4(x-1)^2+9(y+2)^2-4-36+4=0\ \Longrightarrow\ 4(x-1)^2+9(y+2)^2=36.$$
Divide by 36:
$$\boxed{\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1}.$$
- centre $\boxed{(1,-2)}$;
- semiaxes $\boxed{a=3}$ (horizontal, major) and $\boxed{b=2}$ (vertical, minor);
- $c^2=9-4=5$, foci $\boxed{(1-\sqrt5,-2)\text{ and }(1+\sqrt5,-2)}$.

## 4. Verification and Consistency Checks

- The vertex $(4,-2)$ satisfies the original equation: $64+36-32-72+4=0$ ✓.
- The co-vertex $(1,0)$: $4+0-8+0+4=0$ ✓.
- Sum of focal distances for $(1,0)$: each distance is $\sqrt{5+4}=3$, total $6=2a$ ✓.
