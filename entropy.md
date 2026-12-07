# entropy

Compute information-theoretic entropies for quantum and classical states.

This module provides functions for various entropy measures. All functions use natural logarithm (base e) by default and support an optional logarithm base. Normalization of input probability / density is assumed, but not enforced.

### Contents

- [neumann](#qphy.entropy.neumann)
- [shannon](#qphy.entropy.shannon)

<a id="qphy.entropy.neumann"></a>

## qphy.entropy.neumann(rho, base=None)

Compute the von Neumann entropy of a density matrix.

* **Parameters:**
  * **rho** (ndarray of shape `(N, N)`) – Density matrix of the quantum system.
  * **base** (*float* *or* *None* *,* *optional*) – Logarithm base. If None, use the natural logarithm. Use base=2 for entropy in bits.
* **Returns:**
  Von Neumann entropy, `S(ρ) = −Tr(ρ log ρ)`, evaluated using the eigenvalues of the density matrix.
* **Return type:**
  float

### Notes

- The input density matrix is symmetrized before diagonalization to suppress small numerical deviations from hermiticity.
- Eigenvalues are clipped to the interval [0, 1], and values below a numerical threshold are discarded.
- The density matrix is assumed to be normalized, positive semidefinite and square.

### Examples

```pycon
>>> rho = np.diag([0.5, 0.5])
>>> qphy.entropy.neumann(rho, base=2)
```

<a id="qphy.entropy.shannon"></a>

## qphy.entropy.shannon(x, base=None)

Compute the Shannon entropy of a probability distribution.

* **Parameters:**
  * **x** (*ndarray*) – Probability distribution. Can have any shape.
  * **base** (*float* *or* *None* *,* *optional*) – Logarithm base. If None, use the natural logarithm. Use base=2 for entropy in bits.
* **Returns:**
  Shannon entropy, `H(x) = −Σᵢ xᵢ log(xᵢ)`
* **Return type:**
  float

### Notes

- Values less than or equal to the numerical threshold are discarded before evaluating the entropy.
- The input is assumed to contain non-negative, normalized probabilities. Normalization is not performed internally.

### Examples

```pycon
>>> x = np.array([0.5, 0.5])
>>> qphy.entropy.shannon(x, base=2)
```
