
## MLE

- General MLE = adjust θ to maximize p(data|θ).
- All mean-based (MSE) are MLE (under Gaussian assumption)
- Not all MLE are mean-based (could be median, mode, quantiles, etc.)
- Even with perfect likelihood you can have bad "control" ie decisions
    - Go left, go right average to straight ahead which ma be a wall
    - An outcome that occurs 99 percent of the time so the model just says "yes" every time
- In OMD we optimize **expected return directly** instead of prediction accuracy.

## Bellman Optimality Operator

- For a given model θ = (p_θ, r_θ), the Bellman optimality operator B^θ takes any Q-function and returns a "better" Q-function
- This feels a little metaphysical, but what it means is a "one-step lookahead" operator".
    - If we act greedily with regards to Q for one step and keep doing that, what do we get (Q)?

### Notation interlude: Why the superscript θ? Because the Bellman operator depends on the model:
- It's not B(theta)=>Q, it's Qnew = model(theta).bellman(Qold)
- This is called a "contraction mapping" - the distance between two inputs shrinks after application of this operator (by a scaling factor γ < 1)
- The model will not converge if it's not strictly made to contract (or at least we can't prove that it will)


### Jacobian interlude:

- A simple derivative is a single input -> single output
    - Tells us:
        - The slope of a curve
        - The rate of change
- A gradient derivative is multiple inputs -> single output
    - This tells us:
        - The gradient of the steepest slope
        - Which input matters most
        - Optimal direction: moving the opposite of the gradient will minimize the function (which is a loss function)
- A Jacobian derivative is multiple inputs -> multiple outputs
    - This tells us:
        - How the entire output space stretches/rotates when input changes
        - Which input affects which output.
        - Linear approximation: F(x + Δx) ≈ F(x) + J · Δx
            - The best linear approximation of a non-linear thing

## Implicit Function Theorem

- The heart of this is that we want the derivative of something with no closed form solution.
- Instead of calculating the solution, we might observe how changes in the input affect the output (numerical differentiation).
    - This involves re-solving the problem for each input change.
    - IFT allows for more efficient estimation of what that would tell us.
        - It doesn't re-solve for Q* at each θ
        - It leverages the fact that F(θ, Q*) = 0 always holds
        - This gives us a formula for dQ*/dθ using only local derivatives ∂F/∂θ and ∂F/∂Q at the current point
    - This is done by linear approximation.
        - This is like drawing a polygon around an output space like N64 graphics for calculus.
    - It acts on the theta and Q in the loop, not the global outer ones - if it was easy to do we wouldn't need this algorithm.


