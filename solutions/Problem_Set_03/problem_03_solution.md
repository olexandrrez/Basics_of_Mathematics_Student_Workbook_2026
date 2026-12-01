# Problem 3 — Solution

## 1. Problem Statement

Find the point $P$ dividing the segment from $A=(-2,1,3)$ to $B=(4,7,-3)$ internally in the ratio $AP:PB=1:2$.

## 2. Theoretical Background and Concepts

If $P$ divides $AB$ internally in the ratio $AP:PB=m:n$, then $P$ lies on the segment at the fraction $\frac{m}{m+n}$ of the way from $A$ to $B$:
$$P=A+\frac{m}{m+n}\overrightarrow{AB}=\frac{nA+mB}{m+n}\qquad\text{(section formula)}.$$

## 3. Detailed Step-by-Step Solution

Here $m=1$, $n=2$, so $P$ is $\tfrac13$ of the way from $A$ to $B$.
$$\overrightarrow{AB}=B-A=(6,6,-6),\qquad\tfrac13\overrightarrow{AB}=(2,2,-2),$$
$$P=(-2,1,3)+(2,2,-2)=\boxed{(0,3,1)}.$$
Section formula check: $P=\dfrac{2A+B}{3}=\dfrac{(-4+4,\ 2+7,\ 6-3)}{3}=(0,3,1)$.

## 4. Verification and Consistency Checks

$\overrightarrow{AP}=(2,2,-2)$ and $\overrightarrow{PB}=(4,4,-4)=2\overrightarrow{AP}$. The vectors point the same way (so $P$ lies between $A$ and $B$) and $|PB|=2|AP|$, giving $AP:PB=1:2$ ✓. Lengths: $|AP|=2\sqrt3$, $|PB|=4\sqrt3$, $|AB|=6\sqrt3=|AP|+|PB|$ ✓.
