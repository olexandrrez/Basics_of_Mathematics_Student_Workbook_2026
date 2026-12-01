# Problem 7 — Solution

## 1. Problem Statement

Find the acute angle between $y=x+1$ and $y=3x-2$.

## 2. Theoretical Background and Concepts

For non-vertical lines with slopes $m_1,m_2$ and $1+m_1m_2\ne0$, the acute angle $\theta$ between them satisfies
$$\tan\theta=\left|\frac{m_2-m_1}{1+m_1m_2}\right|.$$
This follows from $\theta=|\alpha_2-\alpha_1|$, where $\tan\alpha_i=m_i$ are the inclination angles.

## 3. Detailed Step-by-Step Solution

$m_1=1$, $m_2=3$:
$$\tan\theta=\left|\frac{3-1}{1+3}\right|=\frac12\quad\Longrightarrow\quad\boxed{\theta=\arctan\tfrac12\approx26.57^\circ}.$$

## 4. Verification and Consistency Checks

Inclination angles: $\arctan1=45^\circ$ and $\arctan3\approx71.57^\circ$; their difference is $\approx26.57^\circ$ ✓.
Direction vectors give the same value: $d_1=(1,1)$, $d_2=(1,3)$,
$$\cos\theta=\frac{1+3}{\sqrt2\sqrt{10}}=\frac{4}{\sqrt{20}}=\frac{2}{\sqrt5},$$
so $\tan\theta=\frac{\sqrt{1-4/5}}{2/\sqrt5}=\frac12$ ✓. The angle lies in $(0^\circ,90^\circ)$, as an acute angle must.
