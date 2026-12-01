# Problem 9 — Solution

## 1. Problem Statement

**(a)** Find the distance from $P=(1,2,3)$ to $2x-y+2z=0$.
**(b)** Find the acute angle between a line with direction $(1,0,1)$ and the plane $z=0$.

## 2. Theoretical Background and Concepts

- Distance from $(x_0,y_0,z_0)$ to the plane $Ax+By+Cz+D=0$:
$$d=\frac{|Ax_0+By_0+Cz_0+D|}{\sqrt{A^2+B^2+C^2}}.$$
- The angle $\alpha$ between a line with direction $d$ and a plane with normal $n$ is the complement of the angle between $d$ and $n$:
$$\sin\alpha=\frac{|d\cdot n|}{\|d\|\|n\|}.$$

## 3. Detailed Step-by-Step Solution

**(a)** $(A,B,C,D)=(2,-1,2,0)$:
$$d=\frac{|2(1)-2+2(3)|}{\sqrt{4+1+4}}=\frac63=\boxed{2}.$$

**(b)** $n=(0,0,1)$, $d=(1,0,1)$:
$$\sin\alpha=\frac{|0+0+1|}{\sqrt2\cdot1}=\frac1{\sqrt2}\ \Longrightarrow\ \boxed{\alpha=45^\circ}.$$

## 4. Verification and Consistency Checks

(a) The foot of the perpendicular is $P-\frac{6}{9}(2,-1,2)=\left(-\frac13,\frac83,\frac53\right)$; it lies on the plane ($-\frac23-\frac83+\frac{10}3=0$) and its distance from $P$ is $\frac23\cdot3=2$ ✓.
(b) The projection of $(1,0,1)$ onto the plane $z=0$ is $(1,0,0)$; the angle between $(1,0,1)$ and $(1,0,0)$ has $\cos=\frac1{\sqrt2}$, i.e. $45^\circ$ ✓.
