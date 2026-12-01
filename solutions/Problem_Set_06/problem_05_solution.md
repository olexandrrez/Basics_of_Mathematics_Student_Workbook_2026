# Problem 5 — Solution

## 1. Problem Statement

Find vector, parametric, and symmetric equations of the line through $P=(1,-1,2)$ and $Q=(3,0,1)$.

## 2. Theoretical Background and Concepts

A line through $P_0$ with direction $d=(a,b,c)\ne0$:
- vector form $X=P_0+td$, $t\in\mathbb R$;
- parametric form $x=x_0+ta$, $y=y_0+tb$, $z=z_0+tc$;
- symmetric (canonical) form $\dfrac{x-x_0}{a}=\dfrac{y-y_0}{b}=\dfrac{z-z_0}{c}$ when $a,b,c\neq0$.

For a line through two points, $d=Q-P$.

## 3. Detailed Step-by-Step Solution

$$d=Q-P=(2,1,-1).$$
$$\text{vector: }\boxed{(x,y,z)=(1,-1,2)+t(2,1,-1)},\ t\in\mathbb R,$$
$$\text{parametric: }\boxed{x=1+2t,\ y=-1+t,\ z=2-t},$$
$$\text{symmetric: }\boxed{\frac{x-1}{2}=\frac{y+1}{1}=\frac{z-2}{-1}}.$$

## 4. Verification and Consistency Checks

$t=0$ gives $P$, $t=1$ gives $(3,0,1)=Q$ ✓. In the symmetric form, $Q$ gives $\frac22=\frac11=\frac{-1}{-1}=1$ ✓ (all three ratios equal the parameter value $t=1$).
