# One Cell Determines the Cost of Replicable Mean Estimation

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/one-cell-determines-the-cost-of-replicable-mean-estimation.html) | [DOI](https://doi.org/10.5281/zenodo.25686985) | [alphaXiv](https://www.alphaxiv.org/abs/2701.replicable-mean-estimation-cheeger)

For a prescribed centrally symmetric convex error body $K$, what is the sample complexity of estimating a mean reproducibly? We show that a single geometric quantity, the Dirichlet Cheeger constant $h(K)$, governs the cost of exact agreement. For independent observations with covariance at most the identity and error bodies of inradius at most one, disagreement probability $\rho$ and failure probability $\delta$, the minimax sample size is of order $1+h(K)^2/\rho^2+r(K)^{-2}\log(1/\delta)$, where $r(K)$ is the Euclidean inradius. The lower bound already holds for the Gaussian location family. The upper bound couples translates of one low-perimeter subset of the error body and uses a robust estimate only as a safeguard. Allowing the two runs to stop at different sample counts reduces the agreement term from $h(K)^2/\rho^2$ to $h(K)^2/\rho$ in worst expected sample size. No tiling of space is needed. For coordinatewise unconditional bodies we reduce the geometric quantity to a finite-dimensional convex program, giving explicit rates for all weighted power norms and arbitrary ellipsoids. For these bodies we also resolve the large-error regime, where the confidence term changes to $\log(1/\delta)/\log(1+r(K)^2)$ under bounded covariance. For Gaussian linear measurements with reproducible queries and output, a fixed design achieves the adaptive minimax rate for every compact spanning query set.

Research question: How does the shape of the error region affect the cost of returning exactly the same mean estimate on fresh samples? The Dirichlet Cheeger constant captures the agreement term for centrally symmetric convex error bodies.

Keywords: replicable mean estimation, Cheeger constant, convex geometry, bounded covariance, sequential estimation

[First release](main_old_20261224.pdf)
