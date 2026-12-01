# Problem 10 — Solution

## 1. Problem Statement

For each real $a$, consider
$$L_a:(x,y,z)=(0,0,a)+t(1,1,0),\qquad t\in\mathbb R,$$
and the plane $\Pi:x-y+z=2$. Substitute the line's parametric equations into the plane equation. Determine for which $a$ the entire line lies in $\Pi$, and for which $a$ it is parallel to but does not meet $\Pi$. For $a=0$, calculate the distance from $L_0$ to $\Pi$ using the point-to-plane distance formula. Explain why every point of $L_0$ has the same distance to $\Pi$.

## 2. Theoretical Background and Concepts

Substituting a line $X=P_0+td$ into a plane $n\cdot X=c$ gives $n\cdot P_0+t\,(n\cdot d)=c$. If $n\cdot d=0$, the parameter $t$ disappears: the line is parallel to the plane, and it either lies in the plane (if $n\cdot P_0=c$) or misses it completely. The point-to-plane distance is
$$d=\frac{|Ax_0+By_0+Cz_0+D|}{\sqrt{A^2+B^2+C^2}}.$$

## 3. Detailed Step-by-Step Solution

Parametric equations: $x=t$, $y=t$, $z=a$. Substitute into $x-y+z=2$:
$$t-t+a=2\quad\Longrightarrow\quad a=2.$$
The parameter $t$ cancels because $d\cdot n=(1,1,0)\cdot(1,-1,1)=0$: every line $L_a$ is parallel to $\Pi$.

- $a=2$: the equation holds for every $t$, so **the entire line lies in $\Pi$**.
- $a\neq2$: the equation is false for every $t$, so **the line is parallel to $\Pi$ and does not meet it**.

**Distance for $a=0$.** Take $(0,0,0)\in L_0$; the plane is $x-y+z-2=0$:
$$d=\frac{|0-0+0-2|}{\sqrt{1+1+1}}=\boxed{\frac{2}{\sqrt3}=\frac{2\sqrt3}{3}}.$$

**Why the distance is the same for all points.** A general point of $L_0$ is $(t,t,0)$, and
$$\frac{|t-t+0-2|}{\sqrt3}=\frac{2}{\sqrt3}$$
does not depend on $t$. This is because the line's direction is perpendicular to the normal, so moving along the line never changes the value of $x-y+z$.

## 4. Verification and Consistency Checks

- For $a=2$: the points $(0,0,2)$ and $(1,1,2)$ give $0-0+2=2$ and $1-1+2=2$ ✓.
- For $a=0$: the foot of the perpendicular from the origin is $\frac{2}{3}(1,-1,1)$, which lies on $\Pi$ ($\frac23+\frac23+\frac23=2$) and has length $\frac23\sqrt3=\frac{2}{\sqrt3}$ ✓.
- In general the distance from $L_a$ to $\Pi$ is $\frac{|a-2|}{\sqrt3}$, which is zero exactly for $a=2$, consistent with the classification.
