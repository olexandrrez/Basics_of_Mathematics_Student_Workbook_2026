# Problem 10 — Solution

## 1. Problem Statement

Convert the polar point $(r,\theta)=(4,5\pi/6)$ to Cartesian coordinates. Convert $P=(-\sqrt3,-1)$ to polar coordinates with $r\ge0$ and $0\le\theta<2\pi$. Finally, convert $Q=(1,\sqrt3,2)$ from Cartesian to cylindrical coordinates $(r,\theta,z)$. In each part, write the conversion formulas and show the substitutions.

## 2. Theoretical Background and Concepts

- Polar → Cartesian: $x=r\cos\theta$, $y=r\sin\theta$.
- Cartesian → polar: $r=\sqrt{x^2+y^2}$, and $\theta$ is chosen with $\cos\theta=x/r$, $\sin\theta=y/r$. The equation $\tan\theta=y/x$ alone does not fix the quadrant, so the signs of $x$ and $y$ must be used.
- Cylindrical coordinates: polar coordinates $(r,\theta)$ of $(x,y)$ together with the unchanged $z$.

## 3. Detailed Step-by-Step Solution

**(a) Polar to Cartesian.** $\cos\frac{5\pi}{6}=-\frac{\sqrt3}{2}$, $\sin\frac{5\pi}{6}=\frac12$:
$$x=4\left(-\tfrac{\sqrt3}{2}\right)=-2\sqrt3,\qquad y=4\cdot\tfrac12=2.$$
$$\boxed{(x,y)=(-2\sqrt3,\ 2)}$$

**(b) Cartesian to polar.**
$$r=\sqrt{(-\sqrt3)^2+(-1)^2}=\sqrt4=2.$$
$\cos\theta=-\frac{\sqrt3}{2}$, $\sin\theta=-\frac12$; both negative, so $P$ is in quadrant III. The reference angle is $\frac\pi6$, hence $\theta=\pi+\frac\pi6=\frac{7\pi}6\in[0,2\pi)$.
$$\boxed{(r,\theta)=\left(2,\ \tfrac{7\pi}{6}\right)}$$

**(c) Cartesian to cylindrical.**
$$r=\sqrt{1^2+(\sqrt3)^2}=2,\qquad\cos\theta=\tfrac12,\ \sin\theta=\tfrac{\sqrt3}{2}\ \Rightarrow\ \theta=\tfrac\pi3,\qquad z=2.$$
$$\boxed{(r,\theta,z)=\left(2,\ \tfrac\pi3,\ 2\right)}$$

## 4. Verification and Consistency Checks

Convert each answer back:
- (a) $r=\sqrt{12+4}=4$ and the point $(-2\sqrt3,2)$ is in quadrant II, matching $\theta=\frac{5\pi}{6}\in(\frac\pi2,\pi)$ ✓.
- (b) $2\cos\frac{7\pi}6=-\sqrt3$, $2\sin\frac{7\pi}6=-1$ ✓.
- (c) $2\cos\frac\pi3=1$, $2\sin\frac\pi3=\sqrt3$, $z=2$ ✓.
