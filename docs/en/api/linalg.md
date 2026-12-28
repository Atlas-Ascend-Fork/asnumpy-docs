# Linear Algebra

## Matrix and Vector Products

### asnumpy.dot

```python
asnumpy.dot(a: ArrayLike, b: ArrayLike) -> ndarray
```

The implementation selects its computation path from the input dtypes:

- If either input has dtype `float64`, the Python wrapper uses Host `numpy.dot`, including its scalar and N-D dimensionality rules, then converts the result to an AsNumpy ndarray.
- Otherwise, the native implementation currently handles only pairs of two 0-D inputs, two 1-D inputs (vector dot product), or two 2-D inputs (matrix multiplication). Mixed-dimensional pairs and inputs with more than two dimensions are rejected by this path.

The NumPy reference below describes NumPy's general semantics. Those additional dimensionality combinations are available through the float64 Host fallback, but are not implemented by the native path.

**Arguments**
- `a` (ArrayLike): The first input array.
- `b` (ArrayLike): The second input array.

**Returns**
- `ndarray`: The dot product of `a` and `b`.

::: tip
Current tests cover 1-D, 2-D, non-square matrices, empty-array inputs, and `float32`/`float64` precision cases.
:::

**See Also**
- [`numpy.dot`](https://numpy.org/doc/stable/reference/generated/numpy.dot.html)
- [`asnumpy.matmul`](#asnumpy-matmul)

**Examples**
```python
>>> import numpy as np
>>> import asnumpy as ap
>>> vec1 = ap.ndarray.from_numpy(np.array([1., 2.], dtype=np.float32))
>>> vec2 = ap.ndarray.from_numpy(np.array([3., 4.], dtype=np.float32))
>>> ap.dot(vec1, vec2).to_numpy()
array(11., dtype=float32)
>>> mat1 = ap.ndarray.from_numpy(np.array([[1., 2.], [3., 4.]], dtype=np.float32))
>>> mat2 = ap.ndarray.from_numpy(np.array([[5., 6.], [7., 8.]], dtype=np.float32))
>>> ap.dot(mat1, mat2).to_numpy()
array([[19., 22.],
       [43., 50.]], dtype=float32)
```

### asnumpy.einsum

```python
asnumpy.einsum(subscripts: str, *operands: ArrayLike) -> ndarray
```

Execute tensor operations using subscript notation to specify contraction patterns.

The current implementation runs the native Einstein-summation operator on the device; the NumPy reference below describes its general semantics.

**Arguments**
- `subscripts` (str): A string specifying the subscripts for summation.
- `*operands` (ArrayLike): The arrays to operate on.

**Returns**
- `ndarray`: The result of the Einstein summation.

::: tip
Current tests cover the subscript patterns `"a,b->ab"` (outer product; `float32`, `int32`, and `int64`) and `"abcd,abced->abce"` (batched contraction; `float32`); empty-input cases are covered by passing tests. Other subscript combinations are not covered by the current tests.
:::

**See Also**
- [`numpy.einsum`](https://numpy.org/doc/stable/reference/generated/numpy.einsum.html)

**Examples**
```python
>>> import numpy as np
>>> import asnumpy as ap
>>> a = ap.ndarray.from_numpy(np.array([1., 2., 3.], dtype=np.float32))
>>> b = ap.ndarray.from_numpy(np.array([4., 5.], dtype=np.float32))
>>> ap.einsum("a,b->ab", a, b).to_numpy()
array([[ 4.,  5.],
       [ 8., 10.],
       [12., 15.]], dtype=float32)
```

### asnumpy.inner

```python
asnumpy.inner(a: ArrayLike, b: ArrayLike) -> ndarray
```

Calculate the inner product over the last dimension of the inputs.

For 1-D inputs, this function returns the standard vector inner product; for higher-dimensional inputs, it sums over the last axis. The current implementation copies the inputs to the host, computes via NumPy, and transfers the result back to the device, matching `numpy.inner` behavior.

**Arguments**
- `a` (ArrayLike): The first input array.
- `b` (ArrayLike): The second input array.

**Returns**
- `ndarray`: The inner product of the arrays.

::: tip
Current tests cover 1-D, 2-D, empty-array inputs, and `float32`/`float64` precision cases.
:::

**See Also**
- [`numpy.inner`](https://numpy.org/doc/stable/reference/generated/numpy.inner.html)

**Examples**
```python
>>> import numpy as np
>>> import asnumpy as ap
>>> vec1 = ap.ndarray.from_numpy(np.array([2., 3.], dtype=np.float32))
>>> vec2 = ap.ndarray.from_numpy(np.array([4., 5.], dtype=np.float32))
>>> ap.inner(vec1, vec2).to_numpy()
array(23., dtype=float32)
```

### asnumpy.matmul

```python
asnumpy.matmul(x1: ArrayLike, x2: ArrayLike) -> ndarray
```

Perform matrix multiplication following standard linear algebra broadcasting rules.

The current implementation copies the inputs to the host, computes via NumPy, and transfers the result back to the device.

**Arguments**
- `x1` (ArrayLike): The first input array.
- `x2` (ArrayLike): The second input array.

**Returns**
- `ndarray`: The matrix product of the inputs.

::: tip
Current tests cover 2-D, non-square matrices, batch broadcasting, empty-array inputs, and `float32`/`float64` precision cases.
:::

**See Also**
- [`numpy.matmul`](https://numpy.org/doc/stable/reference/generated/numpy.matmul.html)

**Examples**
```python
>>> import numpy as np
>>> import asnumpy as ap
>>> mat1 = ap.ndarray.from_numpy(np.array([[1., 2.], [3., 4.]], dtype=np.float32))
>>> mat2 = ap.ndarray.from_numpy(np.array([[5., 6.], [7., 8.]], dtype=np.float32))
>>> ap.matmul(mat1, mat2).to_numpy()
array([[19., 22.],
       [43., 50.]], dtype=float32)
```

### asnumpy.outer

```python
asnumpy.outer(a: ArrayLike, b: ArrayLike) -> ndarray
```

Generate an outer-product matrix from two inputs.

The inputs are first flattened to one dimension, and the result matrix is then constructed from pairwise products of their values. The current implementation copies the inputs to the host, computes via NumPy, and transfers the result back to the device.

**Arguments**
- `a` (ArrayLike): The first input array.
- `b` (ArrayLike): The second input array.

**Returns**
- `ndarray`: The outer product matrix.

::: tip
Current tests cover 1-D inputs, automatic flattening of 2-D inputs, empty-array inputs, and `float32`/`float64` precision cases.
:::

**See Also**
- [`numpy.outer`](https://numpy.org/doc/stable/reference/generated/numpy.outer.html)

**Examples**
```python
>>> import numpy as np
>>> import asnumpy as ap
>>> vec1 = ap.ndarray.from_numpy(np.array([1., 2., 3.], dtype=np.float32))
>>> vec2 = ap.ndarray.from_numpy(np.array([4., 5.], dtype=np.float32))
>>> ap.outer(vec1, vec2).to_numpy()
array([[ 4.,  5.],
       [ 8., 10.],
       [12., 15.]], dtype=float32)
```

### asnumpy.vdot

```python
asnumpy.vdot(a: ArrayLike, b: ArrayLike) -> ndarray
```

Flatten inputs and compute their scalar product. The implementation selects its path from the input dtypes:

- If either input is `float64`, the Python wrapper calls Host `numpy.vdot`, whose semantics include conjugating the first argument, and converts the result to an AsNumpy ndarray.
- Otherwise, the native implementation flattens both inputs and calls `aclnnDot`; it does not add a conjugation step. Do not assume this path implements NumPy's complex-conjugating `vdot` contract.

The tests described below cover real `float32` and `float64` inputs. They do not establish native complex-input support. For a complex inner product on the Host, explicitly transfer NPU inputs with `.to_numpy()` and use `numpy.vdot`.

**Arguments**
- `a` (ArrayLike): The first input array.
- `b` (ArrayLike): The second input array.

**Returns**
- `ndarray`: The dot product of the vectors.

::: tip
Current tests cover 1-D inputs, automatic flattening of 2-D inputs, empty-array inputs, and `float32`/`float64` precision cases.
:::

**See Also**
- [`numpy.vdot`](https://numpy.org/doc/stable/reference/generated/numpy.vdot.html)

## Decompositions

### asnumpy.linalg.qr

```python
asnumpy.linalg.qr(a: ArrayLike, mode: str = "reduced") -> Union[ndarray, tuple]
```

Decompose a matrix into an orthogonal matrix Q and an upper triangular matrix R.

**Arguments**
- `a` (ArrayLike): Input matrix to be factored.
- `mode` (str, optional): Factorization mode. Current tests cover `"reduced"`, `"complete"`, and `"r"`.

**Returns**
- `ndarray or tuple`: When `mode="r"`, returns `R`; otherwise returns `(Q, R)`.

::: tip
Current tests cover square matrices, rectangular matrices, rank-deficient matrices, batched matrices, `float32`/`float64` precision, and empty-matrix inputs. Note that empty-matrix inputs are marked `xfail` in the test suite, which means they are tracked as known failing cases rather than stable support.
:::

**See Also**
- [`numpy.linalg.qr`](https://numpy.org/doc/stable/reference/generated/numpy.linalg.qr.html)

## Norms and Other Numbers

### asnumpy.linalg.norm

```python
asnumpy.linalg.norm(
    a: ArrayLike,
    ord: Optional[Union[str, int, float]] = None,
    axis: AxisLike = None,
    keepdims: bool = False,
) -> ndarray
```

Measure the magnitude or size of a vector or matrix according to a specified order.

::: warning
The current frontend first converts the input to a Host NumPy array, computes with `numpy.linalg.norm`, then converts the result back to an AsNumpy ndarray. With a device-array input, this includes device-to-Host and Host-to-device copies. This is normally Host computation, not native NPU norm execution. Only if NumPy raises `TypeError` with both `axis=None` and `ord=None` does the wrapper attempt its native norm fallback.
:::

**Arguments**
- `a` (ArrayLike): Input vector or matrix.
- `ord` (int, float, or str, optional): Order of the norm.
- `axis` (AxisLike, optional): Axis or axes along which to compute.
- `keepdims` (bool, optional): If True, reduced axes are kept.

**Returns**
- `ndarray`: Norm values.

::: tip
Current tests cover vector norms (L1/L2/inf), matrix Frobenius norms, rectangular matrices, `axis`, `keepdims`, batched inputs, empty-array inputs, and `float32`/`float64` precision cases.
:::

**See Also**
- [`numpy.linalg.norm`](https://numpy.org/doc/stable/reference/generated/numpy.linalg.norm.html)

**Examples**
```python
>>> import numpy as np
>>> import asnumpy as ap
>>> v = ap.ndarray.from_numpy(np.array([3., 4.], dtype=np.float32))
>>> ap.linalg.norm(v).to_numpy()
array(5., dtype=float32)
```

### asnumpy.linalg.det

```python
asnumpy.linalg.det(a: ArrayLike) -> ndarray
```

Calculate the determinant of a square matrix.

**Arguments**
- `a` (ArrayLike): Square matrix or batch of square matrices.

**Returns**
- `ndarray`: Determinant value(s) for each matrix.

::: tip
Current tests cover 2x2, 3x3, singular matrices, batched matrices, `float32`/`float64` precision, and empty-matrix inputs. Note that empty-matrix inputs are marked `xfail` in the test suite, which means they are tracked as known failing cases rather than stable support.
:::

**See Also**
- [`numpy.linalg.det`](https://numpy.org/doc/stable/reference/generated/numpy.linalg.det.html)

**Examples**
```python
>>> import numpy as np
>>> import asnumpy as ap
>>> mtx = ap.ndarray.from_numpy(np.array([[1., 2.], [3., 4.]], dtype=np.float32))
>>> ap.linalg.det(mtx).to_numpy()
array(-2., dtype=float32)
```

### asnumpy.linalg.slogdet

```python
asnumpy.linalg.slogdet(a: ArrayLike) -> tuple
```

Return both the sign and natural logarithm of a matrix's determinant for numerical stability.

**Arguments**
- `a` (ArrayLike): Input square matrix.

**Returns**
- `tuple`: Returns `(sign, logdet)`, where `sign` is the sign of the determinant and `logdet` is the natural logarithm of its absolute value.
- The native path returns AsNumpy arrays. The NumPy fallback returns NumPy scalars for a single matrix or `numpy.ndarray` values for a batch.

::: tip
Current tests cover regular square matrices, singular matrices, batched matrices, `float32`/`float64` precision, and empty-matrix inputs. Note that empty-matrix inputs are marked `xfail` in the test suite, which means they are tracked as known failing cases rather than stable support. For floating-point inputs containing `nan` or `inf`, the current implementation falls back to NumPy.
:::

**See Also**
- [`numpy.linalg.slogdet`](https://numpy.org/doc/stable/reference/generated/numpy.linalg.slogdet.html)

## Solving Equations and Inverses

### asnumpy.linalg.inv

```python
asnumpy.linalg.inv(a: ArrayLike) -> ndarray
```

Find the matrix that yields the identity when multiplied by the original matrix.

**Arguments**
- `a` (ArrayLike): Square matrix to invert.

**Returns**
- `ndarray`: Inverse of the input matrix.

::: tip
Current tests cover 2x2, 3x3, 4x4, batched matrices, `float32`/`float64` precision, and empty-matrix inputs; singular and non-square inputs raise an exception, a behavior asserted by the tests.
:::

**See Also**
- [`numpy.linalg.inv`](https://numpy.org/doc/stable/reference/generated/numpy.linalg.inv.html)

**Examples**
```python
>>> import numpy as np
>>> import asnumpy as ap
>>> M = ap.ndarray.from_numpy(np.array([[1., 2.], [3., 4.]], dtype=np.float32))
>>> ap.linalg.inv(M).to_numpy()
array([[-2. ,  1. ],
       [ 1.5, -0.5]], dtype=float32)
```

### asnumpy.linalg.matrix_power

```python
asnumpy.linalg.matrix_power(a: ArrayLike, n: int) -> ndarray
```

Raise a matrix to a specified integer exponent through repeated multiplication.

::: warning
The current frontend computes this operation on the Host using `numpy.linalg.matrix_power`, then converts the result to an AsNumpy ndarray. Device-array inputs are copied to the Host first, and the result is copied back to the device; this wrapper does not perform native NPU matrix multiplication. Negative powers also perform the singularity check with Host `numpy.linalg.slogdet`.
:::

**Arguments**
- `a` (ArrayLike): Input square matrix.
- `n` (int): Integer exponent applied to the matrix.

**Returns**
- `ndarray`: Resulting matrix after applying the specified power operation.

::: tip
Current tests cover positive powers, zero power, negative powers, `float32`/`float64` precision, and empty-matrix inputs; a negative power of a singular matrix raises an exception, a behavior asserted by the tests.
:::

**See Also**
- [`numpy.linalg.matrix_power`](https://numpy.org/doc/stable/reference/generated/numpy.linalg.matrix_power.html)

**Examples**
```python
>>> import numpy as np
>>> import asnumpy as ap
>>> m = ap.ndarray.from_numpy(np.array([[1., 2.], [0., 1.]], dtype=np.float32))
>>> ap.linalg.matrix_power(m, 2).to_numpy()
array([[1., 4.],
       [0., 1.]], dtype=float32)
```
