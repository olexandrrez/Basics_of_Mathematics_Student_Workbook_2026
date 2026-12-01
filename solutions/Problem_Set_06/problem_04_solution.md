# Problem 4 — Solution

## 1. Problem Statement

Find the acute angle between the planes $x+y=1$ and $x+z=2$. Also give a plane through the origin parallel to the first plane, and one perpendicular to it.

## 2. Theoretical Background and Concepts

The angle between two planes equals the angle between their normals; the acute angle is
$$\cos\theta=\frac{|n_1\cdot n_2|}{\|n_1\|\|n_2\|}.$$
Planes are parallel when their normals are parallel, and perpendicular when their normals are perpendicular ($n_1\cdot m=0$). A plane through the origin has the form $Ax+By+Cz=0$.

## 3. Detailed Step-by-Step Solution

$n_1=(1,1,0)$, $n_2=(1,0,1)$:
$$\cos\theta=\frac{|1+0+0|}{\sqrt2\cdot\sqrt2}=\frac12\ \Longrightarrow\ \boxed{\theta=60^\circ=\tfrac\pi3}.$$

**Parallel plane through the origin.** Same normal $n_1$: $\boxed{x+y=0}$.

**Perpendicular plane through the origin.** Choose a normal $m$ with $m\cdot n_1=0$, e.g. $m=(1,-1,0)$: $\boxed{x-y=0}$. (Any $m=(a,-a,c)$ works, e.g. $z=0$ with $m=(0,0,1)$.)

## 4. Verification and Consistency Checks

- $x+y=0$ contains the origin and has normal $(1,1,0)=n_1$; since $0\neq1$ it is a different, parallel plane ✓.
- $x-y=0$ contains the origin and $(1,-1,0)\cdot(1,1,0)=0$, so the planes are perpendicular ✓.
- The angle is in $(0^\circ,90^\circ]$, as an acute angle between planes must be.
