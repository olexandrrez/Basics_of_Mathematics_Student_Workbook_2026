# Problem 6 — Solution

## 1. Problem Statement

Consider the surface
$$x^2+(y-1)^2=4.$$
Find its cross-section in the plane $z=0$ and its intersection with the plane $y=1$. Identify the curves obtained and explain why this surface is a circular cylinder parallel to the $z$-axis. Make a simple sketch.

## 2. Theoretical Background and Concepts

If an equation in $x,y,z$ does not contain one of the variables, say $z$, then whenever $(x_0,y_0,0)$ satisfies it, so does $(x_0,y_0,z)$ for every $z$. The surface is therefore made of lines parallel to the $z$-axis (its **generators**) passing through the curve given by the same equation in the $xy$-plane (the **directrix**). Such a surface is a **cylinder**; if the directrix is a circle, it is a circular cylinder.

## 3. Detailed Step-by-Step Solution

**Section $z=0$.** The equation does not involve $z$, so in the plane $z=0$ it is
$$x^2+(y-1)^2=4,\quad z=0,$$
a **circle** with centre $(0,1,0)$ and radius $2$.

**Section $y=1$.** Substituting $y=1$:
$$x^2+0=4\ \Longrightarrow\ x=\pm2.$$
The variable $z$ is free, so the intersection consists of **two parallel lines**
$$\{x=2,\ y=1,\ z\in\mathbb R\}\quad\text{and}\quad\{x=-2,\ y=1,\ z\in\mathbb R\},$$
both parallel to the $z$-axis, at distance $4$ from each other.

**Why it is a circular cylinder parallel to the $z$-axis.** Since $z$ does not appear, every horizontal section $z=h$ is the same circle of radius 2 centred at $(0,1,h)$, and through each point of the circle at $z=0$ passes a whole line parallel to the $z$-axis lying on the surface. The plane $y=1$ contains the axis of the cylinder (the line $x=0$, $y=1$) and therefore cuts the surface along two opposite generators. Hence the surface is a circular cylinder of radius 2 with axis $x=0,\ y=1$, parallel to the $z$-axis.

![Section z=0 is a circle of radius 2; the plane y=1 cuts the cylinder along the lines x=±2](figures/problem_06_cylinder.svg)

## 4. Verification and Consistency Checks

- The points $(2,1,h)$ and $(-2,1,h)$ satisfy $4+0=4$ for every $h$ ✓.
- The point $(0,3,0)$ on the circle: $0+4=4$ ✓, and so does $(0,3,h)$ for any $h$ ✓.
- The distance from any point $(x,y,z)$ of the surface to the axis $\{x=0,y=1\}$ is $\sqrt{x^2+(y-1)^2}=2$, which is exactly the defining property of a circular cylinder of radius 2.
