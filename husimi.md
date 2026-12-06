# husimi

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
