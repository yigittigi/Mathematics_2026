# Exercise 7. Choosing a Method Deliberately

## Question

Do not solve all of the following systems completely. For each situation, choose the method that best uses its structure and justify your choice:

1. one system with a triangular coefficient matrix

$$
\begin{cases}
2x-y=3, \\
4y=8; \\
\end{cases}
$$

2. three systems $Ax=b_i$ with the same invertible matrix $A$, when $A^{-1}$ is already known;
3. one $3\times3$ system for which the inverse matrix is not given and the goal is only to find one solution vector.

For case 1, carry out the chosen method completely. For cases 2 and 3, describe the plan and indicate which part of the computation would be reusable or unnecessary. Do not judge a method by its name alone — refer to the number of right-hand sides and the structure of the matrix.

## Solution

### Case 1: one triangular system

The system is already triangular, so use back substitution. The last equation gives $y=8/4=2$. Substituting into the first gives $2x-2=3$, so

$$
(x,y)=\left(\frac52,2\right).
$$

Quick check: $2(5/2)-2=3$ and $4\cdot2=8$. No elimination or inverse computation is needed because the system is already triangular.

### Case 2: three right-hand sides and a known inverse

Use the already available inverse separately on each right-hand side:

$$
x_i=A^{-1}b_i,\qquad i=1,2,3.
$$

**What gets reused:** The same matrix $A^{-1}$ is used in all three matrix-vector products. Equivalently, the products can be grouped as $X=A^{-1}B$, where the columns of $B$ are $b_1,b_2,b_3$ and the columns of $X$ are their solutions. Recomputing the inverse or performing three independent eliminations is unnecessary.

### Case 3: one $3\times3$ system and no given inverse

Apply Gaussian elimination to $[A\mid b]$, then use back substitution if the resulting system has a pivot in each variable column. There is only one right-hand side to process. Finding the whole inverse would also solve for three identity columns, which we do not need here.

Unlike case 2, invertibility is not stated here. Elimination also detects an inconsistent row or free variables. If the system is consistent with free variables, choose their values and back-substitute to obtain one solution; if it is inconsistent, no solution vector exists. The row operations or a factorization could be reused for later right-hand sides, but no such additional systems are requested.
