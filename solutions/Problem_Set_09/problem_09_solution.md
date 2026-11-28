# Problem 9 — Solution

## 1. Problem Statement

Use the differential of $f(x)=\sqrt{x}$ at x=9 to approximate $\sqrt{9.12}$. Write the tangent-line approximation and distinguish dy from the exact increment.

## 2. Theoretical Background and Concepts

The differential is $dy=f'(x_0)dx$, giving the linear change predicted by the tangent. The exact increment is $\Delta y=f(x_0+dx)-f(x_0)$; these are generally close but not equal.

## 3. Detailed Step-by-Step Solution

Here $f(9)=3$ and $f\'(x)=1/(2\sqrt{x})$, so $f\'(9)=1/6$. The tangent-line approximation at x=9 is
$$
y\approx 3+\frac16(x-9).
$$
For x=9.12, $dx=0.12$, so
$$
dy=\frac16(0.12)=0.02,
\qquad \sqrt{9.12}\approx3+0.02=3.02.
$$
The exact increment is $\Delta y=\sqrt{9.12}-3$, approximately 0.019934; it is not identical to dy=0.02.

## 4. Verification and Consistency Checks

The tangent estimate 3.02 is close to the exact value (about 3.019934). Since $f'(x)$ decreases for x>0, the square-root graph is concave down and the tangent estimate slightly overestimates the exact value.
