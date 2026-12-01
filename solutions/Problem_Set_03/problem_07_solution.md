# Problem 7 — Solution

## 1. Problem Statement

Find the area of the triangle with vertices $A=(0,0,0)$, $B=(2,0,1)$, and $C=(0,3,1)$.

## 2. Theoretical Background and Concepts

$\|\overrightarrow{AB}\times\overrightarrow{AC}\|$ is the area of the parallelogram spanned by two sides of the triangle; the triangle is half of it:
$$S=\tfrac12\,\|\overrightarrow{AB}\times\overrightarrow{AC}\|.$$

## 3. Detailed Step-by-Step Solution

$$\overrightarrow{AB}=(2,0,1),\qquad\overrightarrow{AC}=(0,3,1).$$
$$\overrightarrow{AB}\times\overrightarrow{AC}=(0\cdot1-1\cdot3,\ 1\cdot0-2\cdot1,\ 2\cdot3-0\cdot0)=(-3,-2,6).$$
$$S=\tfrac12\sqrt{9+4+36}=\tfrac12\sqrt{49}=\boxed{\tfrac72}.$$

## 4. Verification and Consistency Checks

Independent check with $S=\tfrac12\sqrt{\|AB\|^2\|AC\|^2-(AB\cdot AC)^2}$: $\|AB\|^2=5$, $\|AC\|^2=10$, $AB\cdot AC=1$, so $S=\tfrac12\sqrt{50-1}=\tfrac72$ ✓. The cross product is nonzero, so the vertices are not collinear and the area is positive.
