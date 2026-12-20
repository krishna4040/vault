---
publish: true
title: "Lecture 39: Properties of Convex functions-II"
description: In this lecture, we discuss few more properties of convex functions.
created: 2025-04-15
modified: 2026-10-15T16:16:14.558Z
published: 2021-08-24
tags:
  - resource
  - maths
  - convex analysis
  - AI
  - ML
source: https://www.youtube.com/watch?v=dy8XP3xpqM8
author: IIT Roorkee
lecture: 39
project: "[[Artificial Intelligence]]"
reference:
cover:
type: literature
---

# Properties of convex functions
## Definiteness of a matrix
A symmetric matrix H of order n is said to be:
- PSD if,  and PS if followed strictly $$x^{T}Hx\geq0, \forall x\epsilon \mathbb{R}^{n}$$
- NSD if,  and NS if followed strictly $$x^{T}HX\leq0, \forall x\epsilon \mathbb{R}^{n}$$

> [!note]
> A symmetric matrix H is NSD/ND if and only if -H is PSD/PD

## Test for Definiteness of a Matrix
### Test 1 \~ Eigen value test
Let A be a real symmetric matrix of order n. Then A is
- *PD* if and only if eigen values are positive
- *PSD* iff evs are non negetive
- *ND* iff evs are negetive
- *NSD* iff evs are non positive
- *Indefinite* iff at least one positive and one negative eigen value
### Test 2 \~ Principal Minor test
**Principal Minor**
A PM D_k of a matrix A of order k is the determinant of the matrix formed by deleting any (n-k) rows and (n-k) columns with the same number

**PMT**
The necessay and sufficient condition for a symmetric matrix to be PSD is that all the possible principal minors should be *Nonnegative*

> [!note]
> for NSD multiply by -1 and check for PSD

## Convex function
if f is a function defined on an open subset S of Rn and if the hessian matrix of f is PSD then f is a convex function
$$\nabla^{2}f(x): PSD, \forall x\epsilon S\implies \text{f is convex}$$
**Proof**
let f be a convex function on S. let x bar belongs to S then we have to show that $$x^{T}\nabla^{2}f(\bar{x})x\geq 0$$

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
![](https://www.youtube.com/watch?v=dy8XP3xpqM8)