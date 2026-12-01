# Problem 3 — Solution

## 1. Problem Statement

A plane is given by
$$(x,y,z)=(1,2,-1)+s(1,0,1)+t(0,2,1).$$
Find its general equation and determine whether the origin lies on it.

## 2. Theoretical Background and Concepts

In the parametric form $X=P_0+su+tv$, the vectors $u,v$ (not parallel) span the plane. A normal vector is perpendicular to both of them, so it can be taken as $n=u\times v$. The general equation is then $n\cdot(X-P_0)=0$. A point lies on the plane exactly when it satisfies this equation.

## 3. Detailed Step-by-Step Solution

$u=(1,0,1)$, $v=(0,2,1)$:
$$n=u\times v=(0\cdot1-1\cdot2,\ 1\cdot0-1\cdot1,\ 1\cdot2-0\cdot0)=(-2,-1,2).$$
Through $P_0=(1,2,-1)$:
$$-2(x-1)-(y-2)+2(z+1)=0\ \Longrightarrow\ -2x-y+2z+6=0.$$
Multiply by $-1$:
$$\boxed{2x+y-2z-6=0}.$$
At the origin the left side equals $-6\neq0$, so **the origin does not lie on the plane**.

## 4. Verification and Consistency Checks

- $n\cdot u=-2+0+2=0$ and $n\cdot v=0-2+2=0$ ✓.
- $P_0$: $2+2+2-6=0$ ✓. The point with $s=t=1$, $(2,4,1)$: $4+4-2-6=0$ ✓.
- Parametric check for the origin: $(0,0,0)=(1+s,\ 2+2t,\ -1+s+t)$ requires $s=-1$, $t=-1$, and then $z=-1-1-1=-3\neq0$ — no parameters work, confirming the conclusion.
