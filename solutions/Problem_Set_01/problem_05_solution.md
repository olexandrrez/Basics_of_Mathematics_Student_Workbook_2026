# Problem 5 — Solution

## 1. Problem Statement

Classify
$$D=\begin{pmatrix}3&0\\0&3\end{pmatrix},\quad S=\begin{pmatrix}1&-2\\-2&5\end{pmatrix},\quad K=\begin{pmatrix}0&4\\-4&0\end{pmatrix}$$
as diagonal, scalar, symmetric and/or skew-symmetric; more than one label may apply. Also classify
$$T=\begin{pmatrix}2&1\\0&3\end{pmatrix},\qquad I_2,\qquad 0_{2\times3}$$
as triangular, identity or zero matrices, stating their dimensions.

## 2. Theoretical Background and Concepts

For a square matrix $M=(m_{ij})$:
- **diagonal**: $m_{ij}=0$ for $i\ne j$;
- **scalar**: $M=kI$ (diagonal with all diagonal entries equal);
- **symmetric**: $M^T=M$, i.e. $m_{ij}=m_{ji}$;
- **skew-symmetric**: $M^T=-M$, i.e. $m_{ij}=-m_{ji}$; in particular the diagonal entries must be $0$;
- **upper (lower) triangular**: all entries below (above) the main diagonal are $0$;
- **identity** $I_n$: diagonal with ones on the diagonal.

A **zero matrix** $0_{m\times n}$ has every entry $0$ and can be of any size. The triangular and identity labels apply only to square matrices.

## 3. Detailed Step-by-Step Solution

- $D=3I_2$: off-diagonal entries are $0$, diagonal entries are equal. $D$ is **diagonal, scalar and symmetric**. It is not skew-symmetric because its diagonal entries are nonzero.
- $S$: $s_{12}=s_{21}=-2$, so $S^T=S$ and $S$ is **symmetric**. It is not diagonal (nonzero off-diagonal entries), hence not scalar, and not skew-symmetric (nonzero diagonal).
- $K$: $K^T=\begin{pmatrix}0&-4\\4&0\end{pmatrix}=-K$, so $K$ is **skew-symmetric**. It is not diagonal, not scalar and not symmetric ($4\neq-4$).
- $T$ ($2\times2$): the entry below the diagonal is $0$, so $T$ is **upper triangular**. It is not lower triangular because $t_{12}=1\neq0$.
- $I_2=\begin{pmatrix}1&0\\0&1\end{pmatrix}$ ($2\times2$): the **identity** matrix. It is also diagonal, scalar, symmetric and both upper and lower triangular.
- $0_{2\times3}$ ($2\times3$): the **zero matrix**. It is not square, so it is neither an identity nor a triangular matrix.

## 4. Verification and Consistency Checks

The transpose tests were done explicitly: $D^T=D$, $S^T=S$, $K^T=-K$. A matrix that is both symmetric and skew-symmetric must be zero ($M=-M$), so no nonzero matrix here could carry both labels — consistent with the results. Every scalar matrix is diagonal, and every diagonal matrix is symmetric, which matches the chain of labels found for $D$ and $I_2$.
