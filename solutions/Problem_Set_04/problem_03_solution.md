# Problem 3 — Solution

## 1. Problem Statement

Find the vector, parametric, and canonical equations of the line through $P=(2,-1)$ with direction $d=(3,2)$. Convert the result to a general equation $Ax+By+C=0$, and find the point corresponding to parameter $t=1$.

## 2. Theoretical Background and Concepts

A line through $P_0$ with direction vector $d\ne0$ consists of the points $P_0+td$, $t\in\mathbb R$:
- vector form $(x,y)=(x_0,y_0)+t(d_1,d_2)$;
- parametric form $x=x_0+td_1$, $y=y_0+td_2$;
- canonical form $\dfrac{x-x_0}{d_1}=\dfrac{y-y_0}{d_2}$ (eliminating $t$; requires $d_1,d_2\neq0$).

A normal vector of the line is $n=(d_2,-d_1)$, giving the general form.

## 3. Detailed Step-by-Step Solution

$$\text{vector: }\boxed{(x,y)=(2,-1)+t(3,2)},\ t\in\mathbb R;\qquad\text{parametric: }\boxed{x=2+3t,\ y=-1+2t}.$$
Both components of $d$ are nonzero, so
$$\text{canonical: }\boxed{\frac{x-2}{3}=\frac{y+1}{2}}.$$
Cross-multiplying: $2(x-2)=3(y+1)$, i.e. $2x-4-3y-3=0$:
$$\text{general: }\boxed{2x-3y-7=0}.$$
At $t=1$: $x=2+3=5$, $y=-1+2=1$, the point $\boxed{(5,1)}$.

## 4. Verification and Consistency Checks

- $P=(2,-1)$: $4+3-7=0$ ✓; $(5,1)$: $10-3-7=0$ ✓.
- The normal $(2,-3)$ is perpendicular to $d$: $(2,-3)\cdot(3,2)=6-6=0$ ✓.
- The slope from the general form is $2/3$, equal to $d_2/d_1$ ✓.
