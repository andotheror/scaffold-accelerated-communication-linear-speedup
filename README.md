# Plain SCAFFOLD Has Accelerated Communication and Linear Speed-Up at the Same Time

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/scaffold-accelerated-communication-and-linear-speedup.html) | [DOI](https://doi.org/10.5281/zenodo.25774669)

Can plain SCAFFOLD have accelerated communication and a linear speed-up in the number of clients at the same time?

The paper answers yes for strongly convex quadratic functions with arbitrary client heterogeneity. For condition number κ, step size η, strong convexity μ, dimension d, M clients and directional noise variance at most τ², the stationary squared error is about 2ητ²d/(μM). So O(√κ log(1/ε)) communication rounds suffice, and the noise part of the stochastic gradients per client is divided by M. In decentralized networks with gossip averaging the noise term is the same.

Keywords: federated learning, SCAFFOLD, linear speed-up, communication complexity, accelerated communication, local steps, stochastic gradients, control variates, heterogeneous clients, ProxSkip, strongly convex optimization

[Programs](supplement.zip)
