---
publish: true
title: "Lecture12: Singular Value Decomposition"
description: In this lecture, singular values and method to calculate orthogonal matrices U and V for singular value decomposition are discussed.
created: 2025-04-02
modified: 2026-10-15T16:16:14.559Z
published: 2021-07-24
tags:
  - resource
  - maths
  - LA
  - AI
  - ML
source: https://www.youtube.com/watch?v=igG1egOAsRM&list=PLLy_2iUCG87D1CXFxE-SxCFZUiJzQ3IvE&index=14
author: IIT Roorkee
lecture: 12
project: "[[Artificial Intelligence]]"
reference:
cover:
type: literature
---

# SVD need?
For rectangular matrices we cannot have diagonalization, we have singular values in case of rectangular matrices
# Singular values
Let A be a rectangular matrix of order m X n, consider the matrix A^T A, it is a symmetric matrix of order n which is PSD. The eigen values of A^T A are
$$\lambda_{1}\geq\lambda_{2}\geq\dots\geq\lambda_{n}\geq 0$$
let $$\sigma_{i}=\sqrt{ \lambda_{i} }$$
$$\sigma_{1}\geq\sigma_{2}\geq\dots\sigma_{n}\geq 0$$
The numbers s1,s2,..,sn are called singular values of A, where s is sigma

# SVD
Let A be a nXm matrix. The SVD of A is, $$A = U\Sigma V^{T}$$
where U and V are orthogonal matrix of order m and n respectively and sigma is a mXn matrix where diagonal elements of first r rows are singular values of a and rest of the entries are zeroes.

**Matrix V**
A is a mXn matrix then A^T A is mXm symmetric PSD matrix then eigen vectors corresponding to A^T A are v1,v2,...,vn are othonormal then V is given as $$V = \begin{bmatrix}
v_{1} & v_{2} & \dots & v_{n}
\end{bmatrix}$$
**Matrix U**
A is a mXn matrix then AA^T is nXn symmetric PSD matrix then eigen vectors corresponding to AA^T are u1,u2,...,um are othonormal then U is given as $$U = \begin{bmatrix}
u_{1} & u_{2} & \dots & u_{m}
\end{bmatrix}$$
**Matrix Sigma**
Let A is mXn matrix with rank(A)=r where, r<= min(m,n)
*if m>n*
$$\Sigma=\begin{bmatrix}
\sigma_{1} & 0 & \dots & 0 \\
0 & \sigma_{2} & \dots & 0 \\
\dots & \dots & \sigma_{r} & \dots \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
\end{bmatrix}$$
*if m < n*
$$\Sigma=\begin{bmatrix}
\sigma_{1} & 0 & \dots & 0 & 0 \\
0 & \sigma_{2} & \dots & 0 & 0 \\
\dots & \dots & \sigma_{r} & \dots & \dots \\
\end{bmatrix}$$

---
# Related


---
# Follow up
`````tabs
tab: Next Lectures
```dataview
TABLE created
FROM #maths and #ML 
where lecture > this.lecture
SORT lecture ASC
LIMIT 5
```
tab: Previous Lectures
```dataview
TABLE created
FROM #maths and #ML 
where lecture < this.lecture
SORT lecture DESC
LIMIT 5
```
`````
---
# References

![](https://www.youtube.com/watch?v=igG1egOAsRM)  