# entropy

Compute information-theoretic entropies for quantum and classical states.

This module provides functions for various entropy measures. All functions use natural logarithm (base e) by default and support an optional logarithm base. Normalization of input probability / density is assumed, but not enforced.

### Contents

- [linear](#qphy.entropy.linear)
- [neumann](#qphy.entropy.neumann)
- [renyi](#qphy.entropy.renyi)
- [shannon](#qphy.entropy.shannon)

<a id="qphy.entropy.linear"></a>

## qphy.entropy.linear(x)

Compute the linear entropy of a probability distribution.

* **Parameters:**
  **x** (*ndarray*) – shape `(N,)` - Probability distribution (all positive and normalized) shape `(N,N)` - Positive, Hermitian (density) matrix
* **Returns:**
  Linear entropy, `Hₗ(p) = 1 − ∑ᵢ pᵢ²`
* **Return type:**
  float

### Notes

- The input is assumed to contain non-negative, normalized probabilities. Normalization is not performed internally.

### Examples

```pycon
>>> x = np.array([0.5, 0.5])
>>> qphy.entropy.linear(x)
>>> qphy.entropy.linear(x=rho)
```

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
- The density matrix is assumed to be normalized, positive semidefinite and square.

### Examples

```pycon
>>> rho = np.diag([0.5, 0.5])
>>> qphy.entropy.neumann(rho, base=2)
```

<a id="qphy.entropy.renyi"></a>

## qphy.entropy.renyi(x, order=2, base=None)

Compute the Renyi-n entropy of a probability distribution.

* **Parameters:**
  * **x** (*ndarray*) – shape `(N,)` - Probability distribution (all positive and normalized) shape `(N,N)` - Positive, Hermitian (density) matrix
  * **order** (*float* *,* *optional*) – Should be `≥ 0` Order of Renyi entropy to compute. Renyi-2 entropy is computed by default if left unspecified
  * **base** (*float* *or* *None* *,* *optional*) – Logarithm base. If None, use the natural logarithm. Use base=2 for entropy in bits.
* **Returns:**
  Renyi-n entropy, `Hₙ(P) = (1 / (1 − n)) ln(∑ᵢ pᵢⁿ)`
* **Return type:**
  float

### Notes

- Values less than or equal to the numerical threshold are discarded before evaluating the entropy.
- The input is assumed to contain non-negative, normalized probabilities. Normalization is not performed internally.

### Examples

```pycon
>>> x = np.array([0.5, 0.5])
>>> qphy.entropy.renyi(x, base=2)
>>> qphy.entropy.renyi(x, order=3)
>>> qphy.entropy.renyi(x=rho)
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
