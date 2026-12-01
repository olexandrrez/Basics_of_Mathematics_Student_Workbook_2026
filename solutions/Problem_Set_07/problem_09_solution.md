# Problem 9 — Solution

## 1. Problem Statement

Using cylindrical coordinates $r\ge0$, $x=r\cos\theta$, $y=r\sin\theta$, rewrite $z=r$ in Cartesian coordinates. Compare this surface with $z^2=x^2+y^2$. Are they the same set? Give one explicit point that lies on the second surface but not on the first.

## 2. Theoretical Background and Concepts

In cylindrical coordinates $r=\sqrt{x^2+y^2}\ge0$ is the distance from the $z$-axis. Squaring an equation can add solutions: from $z=r$ it follows that $z^2=r^2$, but $z^2=r^2$ means $z=r$ **or** $z=-r$. So $z^2=x^2+y^2$ describes a full (double) cone, while $z=\sqrt{x^2+y^2}$ describes only its upper half.

## 3. Detailed Step-by-Step Solution

**Cartesian form.** Since $r=\sqrt{x^2+y^2}$,
$$z=r\iff\boxed{z=\sqrt{x^2+y^2}}\iff\bigl(z^2=x^2+y^2\ \text{and}\ z\ge0\bigr).$$
This is the **upper half-cone** (nappe) with vertex at the origin and axis along $z$; it contains no points with $z<0$.

**Comparison.** $z^2=x^2+y^2$ is equivalent to $z=\sqrt{x^2+y^2}$ or $z=-\sqrt{x^2+y^2}$: the **double cone**, consisting of the upper and lower nappes. The two sets are therefore **not the same**: the first is a proper subset of the second.

**Point on the second surface but not on the first:** $\boxed{(1,0,-1)}$. Indeed $(-1)^2=1=1^2+0^2$, so it lies on $z^2=x^2+y^2$; but $r=\sqrt{1+0}=1\neq-1=z$, so it does not lie on $z=r$.

## 4. Verification and Consistency Checks

- A point of the upper nappe, $(3,4,5)$: $r=5=z$ ✓ and $25=9+16$ ✓ — it lies on both surfaces.
- Its mirror image $(3,4,-5)$ satisfies $z^2=x^2+y^2$ but has $z<0\le r$, so it is only on the second surface ✓.
- Both surfaces share the vertex $(0,0,0)$ and the whole upper nappe, which is consistent with "first ⊂ second".
