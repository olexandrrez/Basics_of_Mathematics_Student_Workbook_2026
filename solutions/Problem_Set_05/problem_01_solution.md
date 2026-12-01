# Problem 1 — Solution

## 1. Problem Statement

Identify each conic and its main parameters:
**(a)** $x^2+y^2=9$; **(b)** $\dfrac{x^2}{9}+\dfrac{y^2}{4}=1$; **(c)** $\dfrac{x^2}{4}-y^2=1$; **(d)** $y^2=8x$.

## 2. Theoretical Background and Concepts

Canonical forms of the conics centred at (or with vertex at) the origin:
- circle $x^2+y^2=r^2$: centre $(0,0)$, radius $r$;
- ellipse $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1$ with $a>b>0$: semiaxes $a,b$, foci $(\pm c,0)$ with $c^2=a^2-b^2$, eccentricity $e=c/a<1$;
- hyperbola $\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}=1$: vertices $(\pm a,0)$, foci $(\pm c,0)$ with $c^2=a^2+b^2$, asymptotes $y=\pm\frac bax$, $e=c/a>1$;
- parabola $y^2=4px$: vertex $(0,0)$, focus $(p,0)$, directrix $x=-p$, axis of symmetry $y=0$.

## 3. Detailed Step-by-Step Solution

**(a) Circle.** $x^2+y^2=3^2$: centre $(0,0)$, radius $3$; it meets the axes at $(\pm3,0)$ and $(0,\pm3)$.

**(b) Ellipse.** $a^2=9$, $b^2=4$, so $a=3$ (horizontal semiaxis) and $b=2$ (vertical semiaxis). Vertices $(\pm3,0)$ and $(0,\pm2)$; $c^2=9-4=5$, foci $(\pm\sqrt5,0)$; eccentricity $e=\sqrt5/3\approx0.745$.

**(c) Hyperbola.** $\dfrac{x^2}{2^2}-\dfrac{y^2}{1^2}=1$: $a=2$, $b=1$, horizontal transverse axis. Vertices $(\pm2,0)$; $c^2=4+1=5$, foci $(\pm\sqrt5,0)$; asymptotes $y=\pm\frac12x$; eccentricity $e=\sqrt5/2\approx1.118$.

**(d) Parabola.** $y^2=4px$ with $4p=8$, so $p=2$. Vertex $(0,0)$; axis of symmetry is the $x$-axis ($y=0$); since $p>0$ it opens to the right (towards positive $x$). Focus $(2,0)$, directrix $x=-2$.

## 4. Verification and Consistency Checks

- (b) The focus property: for the vertex $(0,2)$ the distances to the foci are $\sqrt{5+4}=3$ each, with sum $6=2a$ ✓.
- (c) The vertex $(2,0)$ has distances $\sqrt5+2$ and $\sqrt5-2$ to the foci; their difference is $4=2a$ ✓.
- (d) The point $(2,4)$ lies on the parabola ($16=8\cdot2$); its distance to the focus is $4$ and to the directrix $2-(-2)=4$ ✓.
- Eccentricities: $e<1$ for the ellipse and $e>1$ for the hyperbola, as required.
