# Plain SCAFFOLD Has Accelerated Communication and Linear Speed-Up at the Same Time

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/scaffold-accelerated-communication-and-linear-speedup.html) | [DOI](https://doi.org/10.5281/zenodo.25775536)

Can plain SCAFFOLD have accelerated communication and a linear speed-up in the number of clients at the same time?

The paper answers yes for strongly convex quadratic functions with arbitrary client heterogeneity. For condition number κ, step size η, strong convexity μ, dimension d, M clients and directional noise variance at most τ², the stationary squared error is about 2ητ²d/(μM), and O(√κ log(1/ε)) communication rounds suffice. If the number of local steps is doubled in stages, the noise part of the stochastic gradients per client is O(τ²d/(μ²Mε)), which is the optimal order. This version adds matching bounds for noise whose total variance is bounded. They show a loss of order √κ in the worst case.

Keywords: federated learning, SCAFFOLD, linear speed-up, communication complexity, accelerated communication, local steps, stochastic gradients, control variates, heterogeneous clients, ProxSkip, decentralized optimization, strongly convex optimization

The [first release](main_old_2026-12-29.pdf) of December 29, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25774669)).

[Programs](supplement.zip)
