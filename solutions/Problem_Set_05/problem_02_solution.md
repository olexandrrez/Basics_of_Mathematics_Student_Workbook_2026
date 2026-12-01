# Problem 2 — Solution

## 1. Problem Statement

Find the centre and radius of
$$x^2+y^2-6x+4y-12=0,$$
and write its canonical form.

## 2. Theoretical Background and Concepts

A circle with centre $(h,k)$ and radius $r>0$ has canonical equation $(x-h)^2+(y-k)^2=r^2$. A general equation $x^2+y^2+Dx+Ey+F=0$ is brought to this form by **completing the square**: $x^2+Dx=\left(x+\frac D2\right)^2-\frac{D^2}4$, and similarly for $y$.

## 3. Detailed Step-by-Step Solution

Group terms and complete the squares:
$$(x^2-6x)+(y^2+4y)=12,$$
$$(x-3)^2-9+(y+2)^2-4=12,$$
$$\boxed{(x-3)^2+(y+2)^2=25}.$$
Centre $\boxed{(3,-2)}$, radius $\boxed{5}$.

## 4. Verification and Consistency Checks

Expanding: $x^2-6x+9+y^2+4y+4=25\Rightarrow x^2+y^2-6x+4y-12=0$ ✓. Formula check: $h=-\frac D2=3$, $k=-\frac E2=-2$, $r^2=h^2+k^2-F=9+4+12=25$ ✓. The point $(8,-2)$ (centre shifted by $r$ along $x$) satisfies the original equation: $64+4-48-8-12=0$ ✓.
