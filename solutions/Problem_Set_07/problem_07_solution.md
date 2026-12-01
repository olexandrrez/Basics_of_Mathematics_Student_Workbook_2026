# Problem 7 — Solution

## 1. Problem Statement

Consider the surface
$$z=x^2-y^2.$$
Set $y=0$, then $x=0$, to find the equations of its two vertical cross-sections. Identify each curve and state whether it opens upward or downward. Next set $z=0$, factor the resulting equation, and describe the horizontal cross-section. Make simple sketches of the two vertical parabolas and explain why the surface is called a hyperbolic paraboloid (a saddle surface).

## 2. Theoretical Background and Concepts

The surface $z=\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}$ is a **hyperbolic paraboloid**. Its sections by vertical planes $y=k$ or $x=k$ are parabolas (opening in opposite directions), and its horizontal sections $z=h\neq0$ are hyperbolas; the section $z=0$ is a pair of intersecting lines. The name combines these two kinds of sections ("hyperbolic" + "paraboloid").

## 3. Detailed Step-by-Step Solution

**Section $y=0$ (the $xz$-plane):**
$$z=x^2,$$
a parabola with vertex at the origin, opening **upward**.

**Section $x=0$ (the $yz$-plane):**
$$z=-y^2,$$
a parabola with vertex at the origin, opening **downward**.

**Section $z=0$:**
$$x^2-y^2=0\ \Longrightarrow\ (x-y)(x+y)=0,$$
so the section is the pair of **lines** $y=x$ and $y=-x$ (in the plane $z=0$), crossing at the origin.

![Sections y=0 (upward parabola), x=0 (downward parabola) and z=0 (two lines)](figures/problem_07_saddle_sections.svg)

**Why "hyperbolic paraboloid" and "saddle".** Vertical sections are parabolas, and horizontal sections $z=h\ne0$ are hyperbolas: $x^2-y^2=h$ (with transverse axis along $x$ for $h>0$ and along $y$ for $h<0$); at $h=0$ the hyperbolas degenerate into their asymptotes $y=\pm x$. At the origin the surface curves **up** along the $x$-direction and **down** along the $y$-direction, like a horse saddle: the origin is a minimum of the section $y=0$ but a maximum of the section $x=0$, so it is neither a peak nor a pit of the surface — a saddle point.

## 4. Verification and Consistency Checks

- $(1,0,1)$ and $(2,0,4)$ lie on $z=x^2$ and on the surface: $1-0=1$, $4-0=4$ ✓.
- $(0,1,-1)$ and $(0,2,-4)$: $0-1=-1$, $0-4=-4$ ✓.
- $(1,1,0)$ and $(1,-1,0)$: $1-1=0$ ✓, so both lines $y=\pm x$ lie on the surface.
- Sign check: $z>0$ in the regions $|x|>|y|$ and $z<0$ in $|x|<|y|$, the four "sectors" bounded by the lines $y=\pm x$ — consistent with a saddle.
