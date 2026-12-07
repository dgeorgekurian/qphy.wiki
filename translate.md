# translate

Translate quantum states and operators in finite-dimensional phase space.

Provides position translations and momentum translations, including the quasiperiodic boundary phases associated with toral phase space.

### Contents

- [ptranslate](#qphy.translate.ptranslate)
- [qtranslate](#qphy.translate.qtranslate)
- [tp_matrix](#qphy.translate.tp_matrix)
- [tq_matrix](#qphy.translate.tq_matrix)

<a id="qphy.translate.ptranslate"></a>

## qphy.translate.ptranslate(x, alpha=0, r=1, qBasis=True, dtype=<class 'numpy.complex128'>)

Translate a quantum state or operator in momentum.

* **Parameters:**
  * **x** (*ndarray*) – Input state or operator.
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phase associated with position.
  * **r** (*int* *,* *optional*) – Integer translation in momentum.
  * **qBasis** (*bool* *,* *optional*) – If True, interpret `x` in the position basis. Otherwise, interpret it in the momentum basis.
  * **dtype** (*data-type* *,* *optional*) – Data type used for the translation operation.
* **Returns:**
  Translated state or operator, with the same shape as `x`
* **Return type:**
  ndarray

### Notes

- This function applies the momentum-translation operator `Tp` directly to the input array.
- Negative values of `r` correspond to translations in the opposite direction.

### Examples

```pycon
>>> psi_translated = ptranslate(psi, alpha=0.2, r=1)
```

<a id="qphy.translate.qtranslate"></a>

## qphy.translate.qtranslate(x, beta=0, r=1, qBasis=True, dtype=<class 'numpy.complex128'>)

Translate a quantum state or operator in position.

* **Parameters:**
  * **x** (*ndarray*) – Input state or operator.
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phase associated with momentum.
  * **r** (*int* *,* *optional*) – Integer translation in position.
  * **qBasis** (*bool* *,* *optional*) – If True, interpret `x` in the position basis. Otherwise, interpret `x` in the momentum basis.
  * **dtype** (*data-type* *,* *optional*) – Data type used for the translation operation.
* **Returns:**
  Translated state or operator, with the same shape as `x`
* **Return type:**
  ndarray

### Notes

- This function applies the position-translation operator `Tq` directly to the input array.
- Negative values of `r` correspond to translations in the opposite direction.

### Examples

```pycon
>>> psi_translated = qtranslate(psi, beta=0.2, r=1)
```

<a id="qphy.translate.tp_matrix"></a>

## qphy.translate.tp_matrix(N, alpha=0, r=1, qBasis=True, dtype=<class 'numpy.complex128'>)

Construct the momentum-translation operator.

* **Parameters:**
  * **N** (*int*) – Hilbert-space dimension.
  * **alpha** (*float* *,* *optional*) – Quasiperiodic boundary phase associated with position.
  * **r** (*int* *,* *optional*) – Integer translation in momentum.
  * **qBasis** (*bool* *,* *optional*) – If True, construct the operator in the position basis. Otherwise, construct it in the momentum basis.
  * **dtype** (*data-type* *,* *optional*) – Data type of the returned matrix.
* **Returns:**
  Momentum-translation operator `Tp`
* **Return type:**
  ndarray of shape `(N, N)`

### Notes

- The operator translates momentum indices by `r`, including the appropriate boundary phase when the translated index wraps around the finite grid.
- Negative values of `r` correspond to translations in the opposite direction.

### Examples

```pycon
>>> Tp = tp_matrix(N, alpha=0.2, r=1)
```

<a id="qphy.translate.tq_matrix"></a>

## qphy.translate.tq_matrix(N, beta=0, r=1, qBasis=True, dtype=<class 'numpy.complex128'>)

Construct the position-translation operator.

* **Parameters:**
  * **N** (*int*) – Hilbert-space dimension.
  * **beta** (*float* *,* *optional*) – Quasiperiodic boundary phase associated with momentum.
  * **r** (*int* *,* *optional*) – Integer translation in position.
  * **qBasis** (*bool* *,* *optional*) – If True, construct the operator in the position basis. Otherwise, construct it in the momentum basis.
  * **dtype** (*data-type* *,* *optional*) – Data type of the returned matrix.
* **Returns:**
  Position-translation operator `Tq`
* **Return type:**
  ndarray of shape `(N, N)`

### Notes

- The operator translates position indices by `r`, including the appropriate boundary phase when the translated index wraps around the finite grid.
- Negative values of `r` correspond to translations in the opposite direction.

### Examples

```pycon
>>> Tq = tq_matrix(N, beta=0.2, r=1)
```
