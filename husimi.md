# husimi

Compute Husimi distributions of quantum states on finite-dimensional phase space.

Supports both pure states and density matrices.

<a id="qphy.husimi.husimi"></a>

### qphy.husimi.husimi(psi, ker=None, alpha=0, beta=0, qBasis=True, sample=1, q_idx=None, p_idx=None)

Compute the Husimi distribution of a quantum state.

* **Parameters:**
  * **psi** (*ndarray* *of* *shape* *(**N* *,* *) or*  *(**N* *,* *N* *)*) – Quantum state vector or density matrix.
  * **ker** (*ndarray* *or* *scipy.sparse matrix* *,* *optional*) – 

    Fiducial (coherent) state or precomputed sparse set of translated fiducial states used as kernels for the Husimi distribution. Supported representations include:
    - ndarray of shape (N,): a single fiducial state.
    - Sparse matrix of shape (Ns_p \* Ns_q, N): sparse translated fiducial states.
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively. Both are dimensionless and lie in the interval [0, 1).
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively. Both are dimensionless and lie in the interval [0, 1).
  * **qBasis** (*bool* *,* *optional*) – If True, interpret the input state in the position basis. Otherwise, interpret it in the momentum basis.
  * **sample** (*int* *,* *optional*) – Sampling stride for the phase-space grid. A value of 1 uses the full grid.
  * **q_idx** (*array_like* *,* *optional*) – Explicit position and momentum grid indices at which to evaluate the Husimi distribution. If supplied, these determine the phase-space sampling and override sample.
  * **p_idx** (*array_like* *,* *optional*) – Explicit position and momentum grid indices at which to evaluate the Husimi distribution. If supplied, these determine the phase-space sampling and override sample.
* **Returns:**
  **Hpq** – Husimi distribution, with momentum indices along rows and position indices along columns
* **Return type:**
  ndarray of shape (Ns_p, Ns_q)

### Notes

For a pure state ``|ψ⟩``, the Husimi distribution is constructed from the squared overlaps with translated fiducial states ``|p,q⟩``:

> ``H(p, q) = |⟨p,q|ψ⟩|²``

For a density matrix ρ, the corresponding expression is:

> ``H(p, q) = ⟨p,q|ρ|p,q⟩``

The output convention is Hpq[p_index, q_index]

### Examples

Compute the Husimi distribution of psi:

```pycon
>>> Hpq = husimi(psi, alpha=0.2, beta=0.1)
```

Reuse the precomputed fiducial states in subsequent calculations:

```pycon
>>> kerGrid = kernel(N, alpha=0.2, beta=0.1)
>>> Hpq = husimi(psi, ker=kerGrid)
```
