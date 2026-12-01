# Problem 8 — Solution

## 1. Problem Statement

Find the volume of the parallelepiped spanned by $a=(1,0,1)$, $b=(0,2,1)$, and $c=(2,1,0)$. Also give the signed scalar triple product.

## 2. Theoretical Background and Concepts

The **scalar triple product** is
$$[a,b,c]=a\cdot(b\times c)=\det\begin{pmatrix}a_1&a_2&a_3\\b_1&b_2&b_3\\c_1&c_2&c_3\end{pmatrix}.$$
Its absolute value is the volume of the parallelepiped spanned by $a,b,c$; its sign gives the orientation (positive for a right-handed triple, negative for a left-handed one). It is zero exactly when the vectors are coplanar.

## 3. Detailed Step-by-Step Solution

$$b\times c=(2\cdot0-1\cdot1,\ 1\cdot2-0\cdot0,\ 0\cdot1-2\cdot2)=(-1,2,-4),$$
$$a\cdot(b\times c)=1(-1)+0\cdot2+1(-4)=\boxed{-5}.$$
$$V=|a\cdot(b\times c)|=\boxed{5}.$$
The negative sign means that $(a,b,c)$ is a left-handed triple.

![Parallelepiped spanned by a, b, and c](figures/problem_08_parallelepiped.svg)

## 4. Verification and Consistency Checks

Determinant expanded along the first row:
$$\begin{vmatrix}1&0&1\\0&2&1\\2&1&0\end{vmatrix}=1(0-1)-0+1(0-4)=-1-4=-5\ \checkmark.$$
The value is nonzero, so the vectors are not coplanar and the volume is positive.
