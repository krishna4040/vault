---
publish: true
title: "Deep Learning(CS7015): Lec 3.3 Learning Parameters: (Infeasible) guess work"
description: lec03mod03
created: 2025-04-21
modified: 2026-10-15T16:16:14.556Z
published: 2018-10-24
tags:
  - resource
  - AI
  - DL
socialImage: https://i.ytimg.com/vi/HnaBcIL2shc/maxresdefault.jpg
source: https://www.youtube.com/watch?v=HnaBcIL2shc&list=PLyqSpQzTE6M9gCgajvQbc68Hk_JKGBAYT&index=22
author: IIT Roorkee
cover: https://i.ytimg.com/vi/HnaBcIL2shc/maxresdefault.jpg
lecture: 3.3
project: "[[Artificial Intelligence]]"
reference:
type: literature
---

# Learning Parameters with guess work
Lets consider a simple model $f:\mathbb{R}\to \mathbb{R}, \hat{y}=f(x)=\frac{1}{1+e^{-(wx+b)}}$
![[System/Assets/Pasted image 20250421152335.png]]
- Data → $\{ x_{i},y_{i} \}_{i=1}^{n} \implies \text{n pairs of }(x,y)$
- Objective function → $min_{w,b} \mathcal{L}(w,b)=\sum_{i=1}^{n}(y_{i}-\hat{y}_{i})^{2}$
# Guessing parameters for learning
![[System/Assets/Pasted image 20250421152936.png]]
![[System/Assets/Pasted image 20250421153420.png]]
# Optimizing our guess work 
Lets set our range of w where we will guess and plot the error or objective function
![[System/Assets/Pasted image 20250421153252.png]]


---
# Follow up
`````tabs
tab: Next Lectures
```dataview
TABLE created
FROM #DL
where lecture > this.lecture
SORT lecture ASC
LIMIT 5
```
tab: Previous Lectures
```dataview
TABLE created
FROM #DL
where lecture < this.lecture
SORT lecture DESC
LIMIT 5
```
`````

---
# References
![](https://www.youtube.com/watch?v=HnaBcIL2shc&list=PLyqSpQzTE6M9gCgajvQbc68Hk_JKGBAYT&index=22)