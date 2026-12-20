---
publish: true
title: "Deep Learning(CS7015): Lec 3.1 Sigmoid Neuron"
description: lec03mod01
created: 2025-04-21
modified: 2026-10-15T16:16:14.559Z
published: 2018-10-24
tags:
  - resource
  - AI
  - DL
socialImage: https://i.ytimg.com/vi/X4RmokyD3U8/maxresdefault.jpg
source: https://www.youtube.com/watch?v=X4RmokyD3U8&list=PLEAYkSg4uSQ1r-2XrJ_GBzzS6I-f8yfRU&index=19
author: IIT Roorkee
cover: https://i.ytimg.com/vi/X4RmokyD3U8/maxresdefault.jpg
lecture: 3.1
project: "[[Artificial Intelligence]]"
reference:
type: literature
---

# Network which can mimic any arbitrary Function
till now we have studied about boolean functions but to represent any arbitrary function we need to first know about sigmoid neurons
# Functions
**Boolean Functions**
$$f:\{ 0,1 \}^{n}\to \{ 0,1 \}$$

**General Functions**
$$f:\mathbb{R}^{n}\to \mathbb{R}$$
# Sigmoid Neurons
![[System/Assets/Pasted image 20250421145007.png]]
The threshold logic used by percept very harsh as for w+0.01 and w-0.01 the result is different given by the perceptron
This logic is not smooth, not continuous, not diffferentialbe
So to encounter this we introduced Sigmoid neurons
one form of the sigmoid function called the logistic function is given as 
$$y=\frac{1}{1+e^{-w^{T}x}}$$
Result off sigmoid function between 0 and 1 and can be directly related to probability
This logic is not smooth, not continuous, not diffferentialbe
![[System/Assets/Pasted image 20250421145427.png]]

**Representation**
![[System/Assets/Pasted image 20250421145500.png]]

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
![](https://www.youtube.com/watch?v=X4RmokyD3U8&list=PLEAYkSg4uSQ1r-2XrJ_GBzzS6I-f8yfRU&index=19)