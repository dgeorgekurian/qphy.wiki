# API Reference

## Entropy

Compute information-theoretic entropies for quantum and classical states.

This module provides functions for various entropy measures. All functions use natural logarithm (base e) by default and support an optional logarithm base. Normalization of input probability / density is assumed, but not enforced.

<a id="qphy.entropy.neumann"></a>

### qphy.entropy.neumann(rho, base=None)

Compute the von Neumann entropy of a density matrix.

* **Parameters:**
  * **rho** (*ndarray* *of* *shape* *(**N* *,* *N* *)*) – Density matrix of the quantum system.
  * **base** (*float* *or* *None* *,* *optional*) – Logarithm base. If None, use the natural logarithm. Use base=2 for entropy in bits.
* **Returns:**
  Von Neumann entropy, S(ρ) = −Tr(ρ log ρ), evaluated using the eigenvalues of the density matrix.
* **Return type:**
  float

### Notes

The input density matrix is symmetrized before diagonalization to suppress small numerical deviations from Hermiticity.

Eigenvalues are clipped to the interval [0, 1], and values below a numerical threshold are discarded.

The density matrix is assumed to be normalized, positive semidefinite, and square.

### Examples

```pycon
>>> rho = np.diag([0.5, 0.5])
>>> qphy.entropy.neumann(rho, base=2)
```

<a id="qphy.entropy.shannon"></a>

### qphy.entropy.shannon(x, base=None)

Compute the Shannon entropy of a probability distribution.

* **Parameters:**
  * **x** (*ndarray*) – Probability distribution. Can have any shape.
  * **base** (*float* *or* *None* *,* *optional*) – Logarithm base. If None, use the natural logarithm. Use base=2 for entropy in bits.
* **Returns:**
  Shannon entropy, H(x) = −Σᵢ xᵢ log(xᵢ).
* **Return type:**
  float

### Notes

Values less than or equal to the numerical threshold are discarded before evaluating the entropy.

The input is assumed to contain non-negative, normalized probabilities. Normalization is not performed internally.

### Examples

```pycon
>>> x = np.array([0.5, 0.5])
>>> qphy.entropy.shannon(x, base=2)
```

## Floquet

Construct and evolve quantum Floquet operators for kicked maps.

Provides functions for constructing the Floquet operator of a kicked quantum map and evolving quantum states under its dynamics.

<a id="qphy.floquet.kickedmap_evolve"></a>

### qphy.floquet.kickedmap_evolve(psi0, Uq, Up, dt=1, alpha=0, beta=0, phase=None, kickAfterFree=True)

Evolve a quantum state under repeated applications of a kicked map.

* **Parameters:**
  * **psi0** (*ndarray* *of* *shape* *(**N* *,* *) or*  *(**N* *,* *N* *)*) – Initial quantum state in the position basis. A two-dimensional array represents a bipartite state.
  * **Uq** (*ndarray* *of* *shape* *(**N* *,* *N* *)*) – Diagonal elements of kick evolution operator in position basis
  * **Up** (*ndarray* *of* *shape* *(**N* *,* *N* *)*) – Diagonal elements of free evolution operator in momentum basis
  * **dt** (*int* *,* *optional*) – Number of evolution steps. Positive values correspond to forward evolution and negative values to backward evolution.
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively. 0 ≤ alpha, beta < 1
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively. 0 ≤ alpha, beta < 1
  * **phase** (*sequence* *of* *ndarray* *or* *None* *,* *optional*) – Precomputed transformation phases used for changing between position and momentum representations. The expected order is [q2p_pre, q2p_post, p2q_pre, p2q_post]. Use functions, q2p_phase and p2q_phase to compute these.
  * **kickAfterFree** (*bool* *,* *optional*) – Determines the order of free evolution and kick application.
* **Returns:**
  Evolved quantum state. The output has the same shape as psi0.
* **Return type:**
  ndarray

### Notes

The evolution is performed in the position representation, using momentum-space evolution where required.

For bipartite states, the evolution acts on the corresponding subsystem representation while preserving the array dimensions.

Precomputed transformation phases can be supplied through phase to avoid repeatedly evaluating them.

### Examples

Evolve an initial state psi0 for 10 steps:

```pycon
>>> psi = kickedmap_evolve(psi0, Uq, Up, dt=10,
...                        alpha=0.3, beta=0.1)
```

Precompute the transformation phases and reuse them:

```pycon
>>> phase = [
...     \*q2p_phase(N=100, alpha=0.3, beta=0.1),
...     \*p2q_phase(N=100, alpha=0.3, beta=0.1)
... ]
>>> psi = psi0.copy()
>>> for _ in range(10):
...     psi = kickedmap_evolve(psi, Uq, Up, phase=phase)
```

<a id="qphy.floquet.kickedmap_optr"></a>

### qphy.floquet.kickedmap_optr(N, V, f, K=1, T=1, alpha=0, beta=0, Q=1, P=1, qBasis=True, kickAfterFree=True)

Construct the Floquet operator of a kicked quantum map.

* **Parameters:**
  * **N** (*int*) – Hilbert-space dimension.
  * **V** (*callable*) – Position-dependent potential function V(q, K).
  * **f** (*callable*) – Momentum-dependent kinetic energy function f(p).
  * **K** (*float* *,* *optional*) – Kick strength.
  * **T** (*float* *,* *optional*) – Time interval between successive kicks.
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively. 0 ≤ alpha, beta < 1
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively. 0 ≤ alpha, beta < 1
  * **Q** (*float* *,* *optional*) – Maximum position and momentum coordinates on torus. Minimum coordinate value is assumed to be 0.
  * **P** (*float* *,* *optional*) – Maximum position and momentum coordinates on torus. Minimum coordinate value is assumed to be 0.
  * **qBasis** (*bool* *,* *optional*) – If True, return the Floquet operator in the position basis. Otherwise, return it in the momentum basis.
  * **kickAfterFree** (*bool* *,* *optional*) – If True, apply the kick after free evolution. If False, apply the kick before free evolution.
* **Returns:**
  Floquet operator in the selected basis.
* **Return type:**
  ndarray of shape (N, N)

### Notes

The Floquet operator is constructed from the diagonal kick and free-evolution operators.

The kick operator is diagonal in the position basis, whereas the free-evolution operator is diagonal in the momentum basis.

The order of the two operations is determined by kickAfterFree.

### Examples

```pycon
>>> Uq = kickedmap_optr(N, V, f, K=1, T=1, qBasis=True)
```

## Husimi

Compute Husimi distributions of quantum states on finite-dimensional phase space.

Supports pure states and density matrices, with dense or sparse representations of translated fiducial (coherent) states.

<a id="qphy.husimi.husimi"></a>

### qphy.husimi.husimi(psi, psiH=None, alpha=0, beta=0, qBasis=True, useSparse=True, sparseThreshold=0.001, sample=1, q_idx=None, p_idx=None)

Compute the Husimi distribution of a quantum state.

* **Parameters:**
  * **psi** (*ndarray* *of* *shape* *(**N* *,* *) or*  *(**N* *,* *N* *)*) – Quantum state vector or density matrix.
  * **psiH** (*ndarray* *or* *scipy.sparse matrix* *,* *optional*) – 

    Fiducial (coherent) state or precomputed set of translated fiducial states used as kernels for the Husimi distribution. Supported representations include:
    - ndarray of shape (N,): a single fiducial state.
    - ndarray of shape (Ns_p, Ns_q, N): dense translated fiducial states.
    - Sparse matrix of shape (Ns_p \* Ns_q, N): sparse translated fiducial states.
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively. Both are dimensionless and lie in the interval [0, 1).
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively. Both are dimensionless and lie in the interval [0, 1).
  * **qBasis** (*bool* *,* *optional*) – If True, interpret the input state in the position basis. Otherwise, interpret it in the momentum basis.
  * **useSparse** (*bool* *,* *optional*) – If True, use sparse representations for the translated fiducial states where appropriate.
  * **sparseThreshold** (*float* *,* *optional*) – Threshold used to discard sufficiently small components when constructing sparse fiducial states.
  * **sample** (*int* *,* *optional*) – Sampling stride for the phase-space grid. A value of 1 uses the full grid.
  * **q_idx** (*array_like* *,* *optional*) – Explicit position and momentum grid indices at which to evaluate the Husimi distribution. If supplied, these determine the phase-space sampling and override sample.
  * **p_idx** (*array_like* *,* *optional*) – Explicit position and momentum grid indices at which to evaluate the Husimi distribution. If supplied, these determine the phase-space sampling and override sample.
* **Returns:**
  * **Hpq** (*ndarray of shape (Ns_p, Ns_q)*) – Husimi distribution, with momentum indices along rows and position indices along columns.
  * **psiH** (*ndarray or scipy.sparse matrix*) – Translated fiducial states used in the calculation.

### Notes

For a pure state ``|ψ⟩``, the Husimi distribution is constructed from the squared overlaps with translated fiducial states ``|p,q⟩``:

> ``H(p, q) = |⟨p,q|ψ⟩|²``

For a density matrix ρ, the corresponding expression is:

> ``H(p, q) = ⟨p,q|ρ|p,q⟩``

The output convention is Hpq[p_index, q_index]

Precomputed fiducial states are checked for compatible dimensions. Their compatibility with alpha, beta, qBasis, and the requested sampling grid cannot be inferred from their shape alone.

For sufficiently large N, sparse representations may be selected automatically.

### Examples

Compute the Husimi distribution of psi:

```pycon
>>> Hpq, psiH = husimi(psi, alpha=0.2, beta=0.1)
```

Reuse the precomputed fiducial states in subsequent calculations:

```pycon
>>> Hpq, _ = husimi(psi, psiH=psiH, alpha=0.2, beta=0.1)
```

Restrict the calculation to a downsampled phase-space grid:

```pycon
>>> Hpq, _ = husimi(psi, alpha=0.2, beta=0.1, sample=5)
```

Evaluate the Husimi distribution on explicitly specified grids:

```pycon
>>> Hpq, _ = husimi(psi, alpha=0.2, beta=0.1,
...     q_idx=np.arange(0, N, 5), p_idx=np.arange(0, N, 3))
```

## States

Generate special quantum states for finite-dimensional quantum systems. eg: coherent state, Haar-random state

<a id="qphy.state.coherent"></a>

### qphy.state.coherent(N, alpha=0, beta=0, qBasis=True, dn=0, dm=0, dtype=<class 'numpy.complex128'>, geo=0)

Generate a coherent state from the ground state of a discrete Harper Hamiltonian.

* **Parameters:**
  * **N** (*int*) – Hilbert-space dimension.
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively. 0 ≤ alpha, beta < 1
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively. 0 ≤ alpha, beta < 1
  * **qBasis** (*bool* *,* *optional*) – If True, return the state in the position basis. Otherwise, return it in the momentum basis.
  * **dn** (*int* *,* *optional*) – position and momentum indices, respectively on which the coherent state is to be centred.
  * **dm** (*int* *,* *optional*) – position and momentum indices, respectively on which the coherent state is to be centred.
  * **dtype** (*data-type* *,* *optional*) – Data type of the returned state.
  * **geo** (*int* *,* *optional*) – Phase-space geometry. Use 0 for torus geometry and 1 for cylinder geometry.
* **Returns:**
  Normalized coherent state.
* **Return type:**
  ndarray of shape (N,)

### Notes

The coherent state is obtained from the ground state of a discrete Harper Hamiltonian.

For cylinder geometry (geo=1), the state is represented in the momentum basis and alpha is set to zero.

The parameters dn and dm specify indices at which the coherent state has to be centred.

### Examples

```pycon
>>> psi = coherent(N, alpha=0.2, beta=0.1)
```

<a id="qphy.state.haar"></a>

### qphy.state.haar(N, rng=None, seed=None)

Generate a Haar-random normalized pure quantum state.

* **Parameters:**
  * **N** (*int*) – Hilbert-space dimension.
  * **rng** (*numpy.random.Generator* *,* *optional*) – Random number generator. If supplied, this takes precedence over seed.
  * **seed** (*int* *or* *None* *,* *optional*) – Seed used to initialize the random number generator. If neither rng nor seed is supplied, the default seed is 42.
* **Returns:**
  Normalized complex state vector sampled from the Haar measure.
* **Return type:**
  ndarray of shape (N,)

### Notes

The state is generated by drawing independent Gaussian random variables for the real and imaginary components, followed by normalization.

Using the same seed produces the same state.

### Examples

Generate reproducible haar state with specified seed:

```pycon
>>> psi = haar(N, seed=123)
```

Generate reproducible haar state with global random number generator:

```pycon
>>> rng = np.random.default_rng(seed=42)
>>> psi = haar(N, rng=rng)
```

## Transforms

Transform quantum states and operators between position and momentum representations.

Implements discrete Fourier transformations using FFT with quasiperiodic boundary phases for finite-dimensional quantum systems.

<a id="qphy.transform.p2q"></a>

### qphy.transform.p2q(x, alpha=0, beta=0, optr=False, pre=None, post=None)

Transform a quantum state or operator from momentum to position representation.

* **Parameters:**
  * **x** (*ndarray*) – Input state or operator in 1D or 2D system. `optr=False`: state of shape (N,) or (N1,N2). `optr=True` : operator of shape (N,N) or (N1,N2,N1,N2).
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (0 ≤ alpha, beta < 1). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (0 ≤ alpha, beta < 1). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **optr** (*bool* *,* *optional*) – If True, interpret x as an operator and transform both its row and column indices.
  * **pre** (*ndarray* *,* *optional*) – Precomputed phase factors applied before and after the inverse Fourier transformation, respectively. Use p2q_phase() to compute it.
  * **post** (*ndarray* *,* *optional*) – Precomputed phase factors applied before and after the inverse Fourier transformation, respectively. Use p2q_phase() to compute it.
* **Returns:**
  Transformed state or operator.

  Supported state shapes: - (N,) for a single state. - (N1, N2) for a bipartite state.

  Supported operator shapes: - (N, N) for a single-system operator. - (N1, N2, N1, N2) for a bipartite operator.
* **Return type:**
  ndarray

### Notes

For an operator, the transformation is

> x_q = U† x_p U,

where U is the position-to-momentum transformation matrix.

This function implements the inverse of q2p.

### Examples

Basis transformation for 1D system state:

```pycon
>>> psi_q = p2q(psi_p, alpha=0.2, beta=0.1)
```

Basis transformation for a bipartite state:

```pycon
>>> psi_q = p2q(psi_p, alpha=[0.2,0.3], beta=[0.1,0.5])
```

Pre-compute phases and evolve psi0 (faster for algorithm which involves multiple function calls):

```pycon
>>> pre, post = p2q_phase(N=100, alpha=0.3, beta=0.1)
>>> psi_q = p2q(psi_p, pre=pre, post=post)
```

<a id="qphy.transform.p2q_phase"></a>

### qphy.transform.p2q_phase(N, alpha=0, beta=0, optr=False)

Compute the phase factors required for transforming from momentum to position representation.

* **Parameters:**
  * **N** (*int* *or* *sequence* *of* *int*) – Hilbert-space dimensions of subsystems: `N` or `(N1,)` for 1D, and `(N1, N2)` for 2D. A state’s `.shape` can be passed directly.
  * **alpha** (*float* *or* *sequence* *of* *float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (0 ≤ alpha, beta < 1). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **beta** (*float* *or* *sequence* *of* *float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (0 ≤ alpha, beta < 1). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **optr** (*bool* *,* *optional*) – If True, construct phase factors for operator transformations.
* **Returns:**
  **pre, post** – Pre-FFT and post-FFT phase factors. Each is returned as the scalar `1` when it’s an identity matrix; otherwise, an array of shape: - `(N,)` when `optr=False` & dim=1 - `(N1, N2)` when `optr=False` & dim=2 - `(N, N)` when `optr=True` & dim=1 - `(N1, N2, N1, N2)` when `optr=True` & dim=2
* **Return type:**
  ndarray or int

### Notes

These phase factors account for the quasiperiodic boundary conditions in the discrete Fourier transformation.

<a id="qphy.transform.q2p"></a>

### qphy.transform.q2p(x, alpha=0, beta=0, optr=False, pre=None, post=None)

Transform a quantum state or operator from position to momentum representation.

* **Parameters:**
  * **x** (*ndarray*) – Input state or operator in 1D or 2D system. `optr=False`: state of shape (N,) or (N1,N2). `optr=True` : operator of shape (N,N) or (N1,N2,N1,N2).
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (0 ≤ alpha, beta < 1). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (0 ≤ alpha, beta < 1). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **optr** (*bool* *,* *optional*) – If True, interpret x as an operator and transform both its row and column indices.
  * **pre** (*ndarray* *,* *optional*) – Precomputed phase factors applied before and after the Fourier transformation, respectively. Use q2p_phase() to compute it.
  * **post** (*ndarray* *,* *optional*) – Precomputed phase factors applied before and after the Fourier transformation, respectively. Use q2p_phase() to compute it.
* **Returns:**
  Transformed state or operator.

  Supported state shapes: - (N,) for a single state. - (N1, N2) for a bipartite state.

  Supported operator shapes: - (N, N) for a single-system operator. - (N1, N2, N1, N2) for a bipartite operator.
* **Return type:**
  ndarray

### Notes

For a state, the transformation implements the discrete Fourier transformation with quasiperiodic boundary phases.

For an operator, the transformation is

> x_p = U x_q U†,

where U is the position-to-momentum transformation matrix.

### Examples

Basis transformation for 1D system state:

```pycon
>>> psi_p = q2p(psi_q, alpha=0.2, beta=0.1)
```

Basis transformation for a bipartite state:

```pycon
>>> psi_p = q2p(psi_q, alpha=[0.2,0.3], beta=[0.1,0.5])
```

Pre-compute phases and evolve psi0 (faster for algorithm which involves multiple function calls):

```pycon
>>> pre, post = q2p_phase(N=100, alpha=0.3, beta=0.1)
>>> psi_p = q2p(psi_q, pre=pre, post=post)
```

<a id="qphy.transform.q2p_phase"></a>

### qphy.transform.q2p_phase(N, alpha=0, beta=0, optr=False)

Compute the phase factors required for transforming from position to momentum representation.

* **Parameters:**
  * **N** (*int* *or* *sequence* *of* *int*) – Hilbert-space dimensions of subsystems: `N` or `(N1,)` for 1D, and `(N1, N2)` for 2D. A state’s `.shape` can be passed directly.
  * **alpha** (*float* *or* *sequence* *of* *float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (0 ≤ alpha, beta < 1). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **beta** (*float* *or* *sequence* *of* *float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (0 ≤ alpha, beta < 1). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **optr** (*bool* *,* *optional*) – If True, construct phase factors for operator transformations.
* **Returns:**
  **pre, post** – Pre-FFT and post-FFT phase factors. Each is returned as the scalar `1` when it’s an identity matrix; otherwise, an array of shape: - `(N,)` when `optr=False` & dim=1 - `(N1, N2)` when `optr=False` & dim=2 - `(N, N)` when `optr=True` & dim=1 - `(N1, N2, N1, N2)` when `optr=True` & dim=2
* **Return type:**
  ndarray or int

### Notes

These phase factors account for the quasiperiodic boundary conditions in the discrete Fourier transformation.

## Translations

Translate quantum states and operators in finite-dimensional phase space.

Provides position translations and momentum translations, including the quasiperiodic boundary phases associated with toral phase space.

<a id="qphy.translate.ptranslate"></a>

### qphy.translate.ptranslate(x, alpha=0, r=1, qBasis=True, dtype=<class 'numpy.complex128'>)

Translate a quantum state or operator in momentum.

* **Parameters:**
  * **x** (*ndarray*) – Input state or operator.
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phase associated with position.
  * **r** (*int* *,* *optional*) – Integer translation in momentum.
  * **qBasis** (*bool* *,* *optional*) – If True, interpret x in the position basis. Otherwise, interpret it in the momentum basis.
  * **dtype** (*data-type* *,* *optional*) – Data type used for the translation operation.
* **Returns:**
  Translated state or operator, with the same shape as x.
* **Return type:**
  ndarray

### Notes

This function applies the momentum-translation operator Tp directly to the input array.

Negative values of r correspond to translations in the opposite direction.

### Examples

```pycon
>>> psi_translated = ptranslate(psi, alpha=0.2, r=1)
```

<a id="qphy.translate.qtranslate"></a>

### qphy.translate.qtranslate(x, beta=0, r=1, qBasis=True, dtype=<class 'numpy.complex128'>)

Translate a quantum state or operator in position.

* **Parameters:**
  * **x** (*ndarray*) – Input state or operator.
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phase associated with momentum.
  * **r** (*int* *,* *optional*) – Integer translation in position.
  * **qBasis** (*bool* *,* *optional*) – If True, interpret x in the position basis. Otherwise, interpret x in the momentum basis.
  * **dtype** (*data-type* *,* *optional*) – Data type used for the translation operation.
* **Returns:**
  Translated state or operator, with the same shape as x.
* **Return type:**
  ndarray

### Notes

This function applies the position-translation operator Tq directly to the input array.

Negative values of r correspond to translations in the opposite direction.

### Examples

```pycon
>>> psi_translated = qtranslate(psi, beta=0.2, r=1)
```

<a id="qphy.translate.tp_matrix"></a>

### qphy.translate.tp_matrix(N, alpha=0, r=1, qBasis=True, dtype=<class 'numpy.complex128'>)

Construct the momentum-translation operator.

* **Parameters:**
  * **N** (*int*) – Hilbert-space dimension.
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phase associated with position.
  * **r** (*int* *,* *optional*) – Integer translation in momentum.
  * **qBasis** (*bool* *,* *optional*) – If True, construct the operator in the position basis. Otherwise, construct it in the momentum basis.
  * **dtype** (*data-type* *,* *optional*) – Data type of the returned matrix.
* **Returns:**
  Momentum-translation operator Tp.
* **Return type:**
  ndarray of shape (N, N)

### Notes

The operator translates momentum indices by r, including the appropriate boundary phase when the translated index wraps around the finite grid.

Negative values of r correspond to translations in the opposite direction.

### Examples

```pycon
>>> Tp = tp_matrix(N, alpha=0.2, r=1)
```

<a id="qphy.translate.tq_matrix"></a>

### qphy.translate.tq_matrix(N, beta=0, r=1, qBasis=True, dtype=<class 'numpy.complex128'>)

Construct the position-translation operator.

* **Parameters:**
  * **N** (*int*) – Hilbert-space dimension.
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phase associated with momentum.
  * **r** (*int* *,* *optional*) – Integer translation in position.
  * **qBasis** (*bool* *,* *optional*) – If True, construct the operator in the position basis. Otherwise, construct it in the momentum basis.
  * **dtype** (*data-type* *,* *optional*) – Data type of the returned matrix.
* **Returns:**
  Position-translation operator Tq.
* **Return type:**
  ndarray of shape (N, N)

### Notes

The operator translates position indices by r, including the appropriate boundary phase when the translated index wraps around the finite grid.

Negative values of r correspond to translations in the opposite direction.

### Examples

```pycon
>>> Tq = tq_matrix(N, beta=0.2, r=1)
```
