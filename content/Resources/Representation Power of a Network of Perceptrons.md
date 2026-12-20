---
publish: true
title: "Deep Learning(CS7015): Lec 2.8 Representation Power of a Network of Perceptrons"
description: lec02mod08
created: 2025-04-19
modified: 2026-10-15T16:16:14.558Z
published: 2018-10-24
tags:
  - resource
  - AI
  - DL
source: https://www.youtube.com/watch?v=CJr4Dst0uZE&list=PLEAYkSg4uSQ1r-2XrJ_GBzzS6I-f8yfRU&index=19
author: IIT Roorkee
lecture: 2.8
project: "[[Artificial Intelligence]]"
reference:
cover:
type: literature
---

# Network of perceptrons

```mermaid
flowchart LR
input --> hidded --> ouput
```

 ![[System/Assets/Pasted image 20250421040509.png]]
- There is one pattern with two features, and it can either belong to +1 class or -1 class
- In first layer we have 4 perceptron and depending on the class of initial pattern only single perceptron fires in the hidden layer
- So This model can represent any boolean function
- Each boolean function results in different set of non contradicting inequalities which can be satisfied by appropriately setting $w_{1},w_{2},w_{3},w_{4}$

# MLN for XOR
![[System/Assets/Pasted image 20250421041406.png]]
# MLN for n inputs or patterns
![[System/Assets/Pasted image 20250421041800.png]]
for n inputs we have $2^{n}$ perceptron in the hidden layer
# Theorem
Any boolean function of n IPS can be represented exactly by a MLP containing 1 hidden layer with $2^{n}$ perceptrons and one output layer containing 1 perceptron
> [!important]
> This condition for $2^{n}+1$ perceptron for constructing a boolean function is sufficient but not a necessary condition, you can implement linearly seprable functions in less than $2^{n}+1$ perceptrons
> 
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
![](https://www.youtube.com/watch?v=CJr4Dst0uZE&list=PLEAYkSg4uSQ1r-2XrJ_GBzzS6I-f8yfRU&index=19)