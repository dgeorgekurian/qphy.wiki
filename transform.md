# transform

Transform quantum states and operators between position and momentum representations.

Implements discrete Fourier transformations using FFT with quasiperiodic boundary phases for finite-dimensional quantum systems.

### Contents

- [p2q](#qphy.transform.p2q)
- [p2q_phase](#qphy.transform.p2q_phase)
- [q2p](#qphy.transform.q2p)
- [q2p_phase](#qphy.transform.q2p_phase)

<a id="qphy.transform.p2q"></a>

## qphy.transform.p2q(x, alpha=0, beta=0, optr=False, pre=None, post=None)

Transform a quantum state or operator from momentum to position representation.

* **Parameters:**
  * **x** (*ndarray*) – Input state or operator in 1D or 2D system. `optr=False`: state of shape `(N,)` or `(N1,N2)` `optr=True` : operator of shape `(N,N)` or `(N1,N2,N1,N2)`
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (`0 ≤ alpha, beta < 1`). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (`0 ≤ alpha, beta < 1`). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **optr** (*bool* *,* *optional*) – If True, interpret x as an operator and transform both its row and column indices.
  * **pre** (*ndarray* *,* *optional*) – Precomputed phase factors applied before and after the inverse Fourier transformation, respectively. Use `p2q_phase()` to compute it.
  * **post** (*ndarray* *,* *optional*) – Precomputed phase factors applied before and after the inverse Fourier transformation, respectively. Use `p2q_phase()` to compute it.
* **Returns:**
  Transformed state or operator.

  Supported state shapes: - `(N,)` for a single state. - `(N1, N2)` for a bipartite state.

  Supported operator shapes: - `(N, N)` for a single-system operator. - `(N1, N2, N1, N2)` for a bipartite operator.
* **Return type:**
  ndarray

### Notes

For an operator, the transformation is

> `x_q = U† x_p U`

where `U` is the position-to-momentum transformation matrix.

This function implements the inverse of `q2p`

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

## qphy.transform.p2q_phase(N, alpha=0, beta=0, optr=False)

Compute the phase factors required for transforming from momentum to position representation.

* **Parameters:**
  * **N** (*int* *or* *sequence* *of* *int*) – Hilbert-space dimensions of subsystems: `N` or `(N1,)` for 1D, and `(N1, N2)` for 2D. A state’s `.shape` can be passed directly.
  * **alpha** (*float* *or* *sequence* *of* *float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (`0 ≤ alpha, beta < 1`). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **beta** (*float* *or* *sequence* *of* *float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (`0 ≤ alpha, beta < 1`). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **optr** (*bool* *,* *optional*) – If True, construct phase factors for operator transformations.
* **Returns:**
  **pre, post** – Pre-FFT and post-FFT phase factors. Each is returned as the scalar `1` when it’s an identity matrix; otherwise, an array of shape: - `(N,)` when `optr=False` & dim=1 - `(N1, N2)` when `optr=False` & dim=2 - `(N, N)` when `optr=True` & dim=1 - `(N1, N2, N1, N2)` when `optr=True` & dim=2
* **Return type:**
  ndarray or int

### Notes

These phase factors account for the quasiperiodic boundary conditions in the discrete Fourier transformation.

<a id="qphy.transform.q2p"></a>

## qphy.transform.q2p(x, alpha=0, beta=0, optr=False, pre=None, post=None)

Transform a quantum state or operator from position to momentum representation.

* **Parameters:**
  * **x** (*ndarray*) – Input state or operator in 1D or 2D system. `optr=False`: state of shape `(N,)` or `(N1,N2)` `optr=True` : operator of shape `(N,N)` or `(N1,N2,N1,N2)`.
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (`0 ≤ alpha, beta < 1`). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (`0 ≤ alpha, beta < 1`). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **optr** (*bool* *,* *optional*) – If True, interpret `x` as an operator and transform both its row and column indices.
  * **pre** (*ndarray* *,* *optional*) – Precomputed phase factors applied before and after the Fourier transformation, respectively. Use `q2p_phase()` to compute it.
  * **post** (*ndarray* *,* *optional*) – Precomputed phase factors applied before and after the Fourier transformation, respectively. Use `q2p_phase()` to compute it.
* **Returns:**
  Transformed state or operator.

  Supported state shapes: - `(N,)` for a single state. - `(N1, N2)` for a bipartite state.

  Supported operator shapes: - `(N, N)` for a single-system operator. - `(N1, N2, N1, N2)` for a bipartite operator.
* **Return type:**
  ndarray

### Notes

For a state, the transformation implements the discrete Fourier transformation with quasiperiodic boundary phases.

For an operator, the transformation is

> `x_p = U x_q U†`

where `U` is the position-to-momentum transformation matrix.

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

## qphy.transform.q2p_phase(N, alpha=0, beta=0, optr=False)

Compute the phase factors required for transforming from position to momentum representation.

* **Parameters:**
  * **N** (*int* *or* *sequence* *of* *int*) – Hilbert-space dimensions of subsystems: `N` or `(N1,)` for 1D, and `(N1, N2)` for 2D. A state’s `.shape` can be passed directly.
  * **alpha** (*float* *or* *sequence* *of* *float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (`0 ≤ alpha, beta < 1`). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **beta** (*float* *or* *sequence* *of* *float* *,* *optional*) – Quasiperiodic boundary phases associated with the position and momentum representations, respectively (`0 ≤ alpha, beta < 1`). For 2D systems, pass a length-2 sequence or a scalar (which broadcasts to both axes).
  * **optr** (*bool* *,* *optional*) – If True, construct phase factors for operator transformations.
* **Returns:**
  **pre, post** – Pre-FFT and post-FFT phase factors. Each is returned as the scalar `1` when it’s an identity matrix; otherwise, an array of shape: - `(N,)` when `optr=False` & dim=1 - `(N1, N2)` when `optr=False` & dim=2 - `(N, N)` when `optr=True` & dim=1 - `(N1, N2, N1, N2)` when `optr=True` & dim=2
* **Return type:**
  ndarray or int

### Notes

These phase factors account for the quasiperiodic boundary conditions in the discrete Fourier transformation.
