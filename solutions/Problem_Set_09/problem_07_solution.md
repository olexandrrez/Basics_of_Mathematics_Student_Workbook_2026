# Problem 7 — Solution

## 1. Problem Statement

For $x=t^2+1$, $y=t^3-t$, find $dy/dx$ and the tangent at t=1. State the condition for the derivative formula.

## 2. Theoretical Background and Concepts

For a parametrized curve, $dy/dx=(dy/dt)/(dx/dt)$ where $dx/dt\ne0$. This expresses the rate of change of y with respect to x through their rates with respect to the parameter.

## 3. Detailed Step-by-Step Solution

Differentiate with respect to t:
$$
\frac{dx}{dt}=2t,\qquad \frac{dy}{dt}=3t^2-1.
$$
Thus, for $t\ne0$,
$$
\frac{dy}{dx}=\frac{3t^2-1}{2t}.
$$
At t=1, the point is $x=2,y=0$ and the slope is $2/2=1$. Therefore the tangent is
$$
y-0=1(x-2),\quad\text{so }y=x-2.
$$
## 4. Verification and Consistency Checks

At t=1, $dx/dt=2\ne0$, so the derivative formula applies. The tangent line contains the parametrized point (2,0), and its slope agrees with the parameter-rate ratio.
