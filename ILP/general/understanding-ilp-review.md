

## Summary

Solving interval linear programs is done in two steps:

    - Feasibility: Establish solutions that are mathematically possible.
    - Optimality: Filter these solutions down to those that are mathematically optimal.


## Interpreting Definition 1

> **Definition 1:** The point $x_0 = (x_{0,1}, x_{0,2}, \ldots, x_{0,n}) \in \mathbb{R}^n$ is a feasible solution to the ILP model (1), if it satisfies in the best model constraints which have the largest feasible region (i.e., $x_0 \in Q = \{x \mid Ax \leq b^+, x \in \mathbb{R}^n, x \geq 0\}$, where Q has been defined as the largest feasible solution region of the ILP model (1).

- $X^{0}$ is part of set $Q$ which is created from three conditions:
    - $X$ times the lower bound matrix $A^{-}$ is less than or equal to the upper bound of the interval
    - $X$ is in the set of real numbers,
    - $X$ is greater than or equal to zero
- This is a vector of decision variables which are feasible, meaning that they satisfy the constraints the constraints minimally, but aren't necessarily optimal yet.
best way to extend my desk to be L shapred
### Example ILP model from the paper that illustrates this

#### In theory:

$$\begin{align}
\max \quad & Z = [3, 3.5]x_1 - [1, 1.2]x_2 \\
\text{s.t.} \quad
  & [1, 1.1]x_1 + [1.6, 1.8]x_2 \leq [11.6, 12] \\
  & [3, 4]x_1 - [2, 3]x_2 \leq [5, 7] \\
  & x_1, x_2 \geq 0
\end{align}$$

- What this means in English is:
    - Find the biggest $Z$ (set of vars) for this equation:
        - (somewhere between $3$ and $3.5$ of $x1$) - (somewhere between $1$ and $1.2$ of $x2$).
    - Such that one of $x_1$ + 1.6 of $x_2$ s is less than or equal to between $11.6$ and $12$.
        - Specifically, the lower bound of the first two and the upper bound of the second two.
            - $1x_1 + 1.6x_2 \leq 12$
            - $3x_1 - 2x_2 \leq 7$
    - And $3x_1$s - $2x_2$s is less than or equal to $5$ and $7$.
    - And $x_1$s and $x_2$s are both greater than or equal to $0$.

$Z$ will be vector of length two representing the high and low bound of the objective function (the actual function with the $x$ s). This means the number you multiply these things by that makes the biggest output given your constraints is somewhere between these two numbers.

We have only used the lower constraints so far, but this is just because we're looking for feasible. Optimal comes next.

#### In practice:

Consider a bakery. That makes premium bread and discount bread. More money is made from premium bread, and discount bread is made to minimize loss of aging inventory. _Intuitively, this explains why $x2$ is positive in one constraint but negative in the other. The bakery makes small amounts of money from it and prevents loss, but has to put effort into doing so_

**Objective:** Maximize profit from premium bread minus processing costs for discount bread
- **x₁** = batches of premium bread (higher margin)
- **x₂** = batches of discount bread (from aging inventory)

**Constraint (Labor):** Labor hours (oven/staff time)
- Premium: [1, 1.1] hours/batch
- Discount: [1.6, 1.8] hours/batch (requires testing/inspection)
- Available: [11.6, 12] hours

**Constraint (Ingredients):** Fresh ingredient availability
- Premium requires: [3, 4] units/batch
- Discount consumes (clears aging stock): [2, 3] units/batch
- Available: [5, 7] units

$$\begin{align}
\max \quad & Z = [3, 3.5]x_1 - [1, 1.2]x_2 \\
\text{s.t.} \quad
  & [1, 1.1]x_1 + [1.6, 1.8]x_2 \leq [11.6, 12] \tag{Labor} \\
  & [3, 4]x_1 - [2, 3]x_2 \leq [5, 7] \tag{Ingredients} \\
  & x_1, x_2 \geq 0
\end{align}$$


## Interpreting Definition 2

> **Definition 2:** A zone $\hat X$ is an extreme zone of the feasible region of the ILP model if each of the its points is an extreme point of the feasible region of a given characteristic model of the ILP model.

- A given characteristic model is a specific model that is within the constraints.
    - For example, one might select $1.05$ from the bound $1.0-1.1$.
    - In programming terms it's something like an ILP being a class or interface and the characteristic model is an instance of that class or interface.

## Interpreting Definition 3

> **Definition 3:** A point $x$ is an optimal solution to the ILP model if it is an optimal solution to a given characteristic model of the ILP model. The exact optimal solution set to the ILP model is the union of all solutions that are optimal solution to a given characteristic model.


