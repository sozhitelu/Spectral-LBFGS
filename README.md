# L-BFGS with Cubic Spectral Regularization

A quasi-Newton optimizer that replaces the L2 norm in Cubic Newton with the operator norm.

## Method

At each step, solves:


$\Delta^* = \arg\min_{\Delta} \langle \nabla f, \Delta \rangle + \frac{1}{2}\langle H\Delta, \Delta \rangle + \lambda \|\Delta\|_{\mathrm{op}}^3$


The solution is a rank-1 correction to the L-BFGS Newton step, computed via power iteration and two-loop recursion without explicitly forming $H^{-1}$.

## Results

| Method | MNIST (acc) | a9a (acc) |
|---|---|---|
| SGD | 86.0% | 76.75% |
| SGD + Muon | 92.5% | 77.0% |
| Muon | 84.5% | 76.8% |
| L-BFGS (no reg.) | 62.0% | 76.75% |
| Spectral L-BFGS λ=0.1 | 65.7% | 78.5% |
| **Spectral L-BFGS λ=1** | 66.7% | 80.83% |
| Spectral L-BFGS λ=10 | 61.3% | 78.75% |