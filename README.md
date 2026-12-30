# Plain SCAFFOLD Has Accelerated Communication and Linear Speed-Up at the Same Time

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/scaffold-accelerated-communication-and-linear-speedup.html) | [DOI](https://doi.org/10.5281/zenodo.25774970)

Can plain SCAFFOLD have accelerated communication and a linear speed-up in the number of clients at the same time?

The paper answers yes for strongly convex quadratic functions with arbitrary client heterogeneity. For condition number κ, step size η, strong convexity μ, dimension d, M clients and directional noise variance at most τ², the stationary squared error is about 2ητ²d/(μM), and O(√κ log(1/ε)) communication rounds suffice. This version adds a schedule that doubles the number of local steps in stages. Then the noise part of the stochastic gradients per client is O(τ²d/(μ²Mε)) without a logarithm, which is the optimal order. In decentralized networks with gossip averaging the noise term is the same.

Keywords: federated learning, SCAFFOLD, linear speed-up, communication complexity, accelerated communication, local steps, stochastic gradients, control variates, heterogeneous clients, ProxSkip, decentralized optimization, strongly convex optimization

[Programs](supplement.zip)

The [first release](main_old_2026-12-29.pdf) of December 29, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25774669)).
