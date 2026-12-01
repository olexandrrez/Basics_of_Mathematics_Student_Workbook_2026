# Problem 5 — Solution

## 1. Problem Statement

Find the equation of the line through $P=(2,1)$ perpendicular to $3x+y-4=0$. Solve the two line equations to find their point of intersection. Give the equation of the new line in slope-intercept form.

## 2. Theoretical Background and Concepts

Two non-vertical lines with slopes $m_1,m_2$ are perpendicular exactly when $m_1m_2=-1$, i.e. the slopes are negative reciprocals. Equivalently, the normal vector $(A,B)$ of the given line is a **direction** vector of the perpendicular line. The intersection point is the solution of the system formed by the two equations.

## 3. Detailed Step-by-Step Solution

The given line is $y=-3x+4$, slope $-3$. The perpendicular slope is $\frac13$. Through $(2,1)$:
$$y-1=\tfrac13(x-2)\ \Longrightarrow\ \boxed{y=\tfrac13x+\tfrac13},\qquad\text{general form } x-3y+1=0.$$

**Intersection.** Substitute $y=\frac{x+1}3$ into $3x+y-4=0$:
$$3x+\frac{x+1}{3}-4=0\ \Longrightarrow\ 9x+x+1-12=0\ \Longrightarrow\ x=\frac{11}{10},$$
$$y=\frac{11/10+1}{3}=\frac{21/10}{3}=\frac7{10}.$$
Intersection point: $\boxed{\left(\tfrac{11}{10},\tfrac{7}{10}\right)}$.

## 4. Verification and Consistency Checks

- $P$ on the new line: $\frac23+\frac13=1$ ✓.
- Perpendicularity: $(-3)\cdot\frac13=-1$ ✓.
- Intersection on both lines: $3\cdot\frac{11}{10}+\frac7{10}=\frac{40}{10}=4$ ✓ and $\frac13\cdot\frac{11}{10}+\frac13=\frac{21}{30}=\frac7{10}$ ✓.
- The intersection is the foot of the perpendicular from $P$; its distance from $P$, $\sqrt{0.81+0.09}=\frac{3}{\sqrt{10}}$, equals the point-to-line distance $\frac{|6+1-4|}{\sqrt{10}}=\frac3{\sqrt{10}}$ ✓.
