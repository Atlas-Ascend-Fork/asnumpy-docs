# Mathematical Functions

This module provides mathematical functions including trigonometric, hyperbolic, exponential, logarithmic, and other mathematical operations.

## Trigonometric Functions

### asnumpy.sin

```python
asnumpy.sin(x: ArrayLike) -> ndarray
```

Calculate the sine of each element.

This function computes the sine for every element in the input array `x`. Input values are assumed to be in radians.

The current implementation promotes non-floating input before evaluation: `bool`, `int8`, `int16`, `uint8`, and `uint16` become `float32`, while wider integers such as `int32` become `float64`. The int32 case is covered by the tests and is no longer marked as an expected failure; numerical behavior should be validated against your installed CANN and AsNumpy versions.

**Arguments**
- `x` (ArrayLike): Input array containing angles in radians.

**Returns**
- `ndarray`: The sine of each element in `x`.

**See Also**
- [`numpy.sin`](https://numpy.org/doc/stable/reference/generated/numpy.sin.html)
- [`asnumpy.cos`](#asnumpy-cos)
- [`asnumpy.tan`](#asnumpy-tan)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.sin(ap.ndarray.from_numpy(np.array([0, np.pi/6, np.pi/2], dtype=np.float32))).to_numpy()
array([0. , 0.5, 1. ], dtype=float32)
```

### asnumpy.cos

```python
asnumpy.cos(x: ArrayLike) -> ndarray
```

Calculate the cosine of each element.

This function computes the cosine for every element in the input array `x`. Input values are assumed to be in radians.

The current implementation promotes bool input to float32 before evaluating cosine. The bool regression uses a float32 NumPy reference to avoid float16 rounding differences; numerical behavior should be validated against your installed CANN and AsNumpy versions.

**Arguments**
- `x` (ArrayLike): Input array containing angles in radians.

**Returns**
- `ndarray`: The cosine of each element in `x`.

**See Also**
- [`numpy.cos`](https://numpy.org/doc/stable/reference/generated/numpy.cos.html)
- [`asnumpy.sin`](#asnumpy-sin)
- [`asnumpy.tan`](#asnumpy-tan)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.cos(ap.ndarray.from_numpy(np.array([0, np.pi], dtype=np.float32))).to_numpy()
array([ 1., -1.], dtype=float32)
```

### asnumpy.tan

```python
asnumpy.tan(x: ArrayLike) -> ndarray
```

Calculate the tangent of each element.

This function computes the tangent for every element in the input array `x`. Input values are assumed to be in radians.

**Arguments**
- `x` (ArrayLike): Input array containing angles in radians.

**Returns**
- `ndarray`: The tangent of each element in `x`.

**See Also**
- [`numpy.tan`](https://numpy.org/doc/stable/reference/generated/numpy.tan.html)
- [`asnumpy.sin`](#asnumpy-sin)
- [`asnumpy.cos`](#asnumpy-cos)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.tan(ap.ndarray.from_numpy(np.array([-np.pi/4, 0, np.pi/4], dtype=np.float32))).to_numpy()
array([-1.,  0.,  1.], dtype=float32)
```

### asnumpy.arcsin

```python
asnumpy.arcsin(x: ArrayLike) -> ndarray
```

Calculate the inverse sine of each element.

This function computes the inverse sine (arcsine) for every element in `x`. The domain is defined on [-1, 1]. The returned values are in radians, ranging from -pi/2 to pi/2.

**Arguments**
- `x` (ArrayLike): Input array. Elements must be within [-1, 1].

**Returns**
- `ndarray`: The inverse sine of each element in `x`.

**See Also**
- [`numpy.arcsin`](https://numpy.org/doc/stable/reference/generated/numpy.arcsin.html)
- [`asnumpy.sin`](#asnumpy-sin)
- [`asnumpy.arccos`](#asnumpy-arccos)
- [`asnumpy.arctan`](#asnumpy-arctan)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.arcsin(ap.ndarray.from_numpy(np.array([0, 0.5, 1], dtype=np.float32))).to_numpy()
array([0.       , 0.5235988, 1.5707964], dtype=float32)
```

### asnumpy.arccos

```python
asnumpy.arccos(x: ArrayLike) -> ndarray
```

Calculate the inverse cosine of each element.

This function computes the inverse cosine (arccosine) for every element in `x`. The domain is defined on [-1, 1]. The returned values are in radians, ranging from 0 to pi.

Out-of-domain input (|x| > 1) produces `NaN`, matching NumPy; a runtime warning may be emitted.

**Arguments**
- `x` (ArrayLike): Input array. Elements outside [-1, 1] produce `NaN` (see the note above).

**Returns**
- `ndarray`: The inverse cosine of each element in `x`.

**See Also**
- [`numpy.arccos`](https://numpy.org/doc/stable/reference/generated/numpy.arccos.html)
- [`asnumpy.cos`](#asnumpy-cos)
- [`asnumpy.arcsin`](#asnumpy-arcsin)
- [`asnumpy.arctan`](#asnumpy-arctan)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.arccos(ap.ndarray.from_numpy(np.array([1, 0.5, 0], dtype=np.float32))).to_numpy()
array([0.       , 1.0471976, 1.5707964], dtype=float32)
```

### asnumpy.arctan

```python
asnumpy.arctan(x: ArrayLike) -> ndarray
```

Calculate the inverse tangent of each element.

This function computes the inverse tangent (arctangent) for every element in `x`. The returned values are in radians, ranging from -pi/2 to pi/2.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: The inverse tangent of each element in `x`.

**See Also**
- [`numpy.arctan`](https://numpy.org/doc/stable/reference/generated/numpy.arctan.html)
- [`asnumpy.tan`](#asnumpy-tan)
- [`asnumpy.arcsin`](#asnumpy-arcsin)
- [`asnumpy.arccos`](#asnumpy-arccos)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.arctan(ap.ndarray.from_numpy(np.array([0, 1], dtype=np.float32))).to_numpy()
array([0.       , 0.7853982], dtype=float32)
```

### asnumpy.arctan2

```python
asnumpy.arctan2(x1: ArrayLike, x2: ArrayLike) -> ndarray
```

Calculate the element-wise inverse tangent of the quotient `x1/x2`, adjusting for the quadrant.

This function computes the inverse tangent of `x1/x2`, using the signs of both arguments to determine the correct quadrant of the result. The returned values are in radians, ranging from -pi to pi.

**Arguments**
- `x1` (ArrayLike): Y-coordinates.
- `x2` (ArrayLike): X-coordinates.

**Returns**
- `ndarray`: Angles in radians.

**See Also**
- [`numpy.arctan2`](https://numpy.org/doc/stable/reference/generated/numpy.arctan2.html)
- [`asnumpy.arctan`](#asnumpy-arctan)
- [`asnumpy.tan`](#asnumpy-tan)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> y = ap.ndarray.from_numpy(np.array([0, 1], dtype=np.float32))
>>> x = ap.ndarray.from_numpy(np.array([-1, 1], dtype=np.float32))
>>> ap.arctan2(y, x).to_numpy()
array([3.1415927, 0.7853982], dtype=float32)
```

### asnumpy.hypot

```python
asnumpy.hypot(x1: ArrayLike, x2: ArrayLike) -> ndarray
```

Calculate the hypotenuse given two sides of a right triangle.

This function computes the hypotenuse for the legs `x1` and `x2`. It is mathematically equivalent to `sqrt(x1**2 + x2**2)`.

**Arguments**
- `x1` (ArrayLike): First leg.
- `x2` (ArrayLike): Second leg.

**Returns**
- `ndarray`: The hypotenuse.

**See Also**
- [`numpy.hypot`](https://numpy.org/doc/stable/reference/generated/numpy.hypot.html)
- [`asnumpy.sqrt`](#asnumpy-sqrt)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([3.0, 4.0], dtype=np.float32))
>>> b = ap.ndarray.from_numpy(np.array([4.0, 3.0], dtype=np.float32))
>>> ap.hypot(a, b).to_numpy()
array([5., 5.], dtype=float32)
```

### asnumpy.radians

```python
asnumpy.radians(x: ArrayLike) -> ndarray
```

Convert angles from degrees to radians.

This function converts each element in the input array `x` from degrees to radians. The operation is performed element-wise.

The current implementation accepts only floating-point input (`float16`, `float32`, or `float64`); integer input raises `ValueError`.

**Arguments**
- `x` (ArrayLike): Input array in degrees.

**Returns**
- `ndarray`: Output array in radians.

**See Also**
- [`numpy.radians`](https://numpy.org/doc/stable/reference/generated/numpy.radians.html)
- [`asnumpy.degrees`](#asnumpy-degrees)
- [`asnumpy.deg2rad`](#asnumpy-deg2rad)
- [`asnumpy.rad2deg`](#asnumpy-rad2deg)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.radians(ap.ndarray.from_numpy(np.array([0, 90, 180], dtype=np.float32))).to_numpy()
array([0.       , 1.5707964, 3.1415927], dtype=float32)
```

### asnumpy.deg2rad

```python
asnumpy.deg2rad(x: ArrayLike) -> ndarray
```

Convert angles from degrees to radians.

This function converts input angles from degrees to radians element-wise. It is an alias for `radians`.

The current implementation accepts only floating-point input (`float16`, `float32`, or `float64`); integer input raises `ValueError`.

**Arguments**
- `x` (ArrayLike): Input array in degrees.

**Returns**
- `ndarray`: Output array in radians.

**See Also**
- [`numpy.deg2rad`](https://numpy.org/doc/stable/reference/generated/numpy.deg2rad.html)
- [`asnumpy.radians`](#asnumpy-radians)
- [`asnumpy.degrees`](#asnumpy-degrees)
- [`asnumpy.rad2deg`](#asnumpy-rad2deg)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.deg2rad(ap.ndarray.from_numpy(np.array([0, 90, 180], dtype=np.float32))).to_numpy()
array([0.       , 1.5707964, 3.1415927], dtype=float32)
```

### asnumpy.degrees

```python
asnumpy.degrees(x: ArrayLike) -> ndarray
```

Convert angles from radians to degrees.

This function converts each element in the input array `x` from radians to degrees. The operation is performed element-wise.

Integer input is promoted to `float64`, a behavior covered by the tests.

**Arguments**
- `x` (ArrayLike): Input array in radians.

**Returns**
- `ndarray`: Output array in degrees.

**See Also**
- [`numpy.degrees`](https://numpy.org/doc/stable/reference/generated/numpy.degrees.html)
- [`asnumpy.radians`](#asnumpy-radians)
- [`asnumpy.rad2deg`](#asnumpy-rad2deg)
- [`asnumpy.deg2rad`](#asnumpy-deg2rad)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.degrees(ap.ndarray.from_numpy(np.array([0, np.pi/2, np.pi], dtype=np.float32))).to_numpy()
array([  0.,  90., 180.], dtype=float32)
```

### asnumpy.rad2deg

```python
asnumpy.rad2deg(x: ArrayLike) -> ndarray
```

Convert angles from radians to degrees.

This function converts each element in the input array `x` from radians to degrees. It is an alias for `degrees`.

**Arguments**
- `x` (ArrayLike): Input array in radians.

**Returns**
- `ndarray`: Output array in degrees.

**See Also**
- [`numpy.rad2deg`](https://numpy.org/doc/stable/reference/generated/numpy.rad2deg.html)
- [`asnumpy.degrees`](#asnumpy-degrees)
- [`asnumpy.radians`](#asnumpy-radians)
- [`asnumpy.deg2rad`](#asnumpy-deg2rad)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.rad2deg(ap.ndarray.from_numpy(np.array([0, np.pi/2, np.pi], dtype=np.float32))).to_numpy()
array([  0.,  90., 180.], dtype=float32)
```

## Hyperbolic Functions

### asnumpy.sinh

```python
asnumpy.sinh(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the hyperbolic sine of each element.

This function computes the hyperbolic sine for every element in the input array `x`.

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: An array containing the hyperbolic sine of each element in `x`.

**See Also**
- [`numpy.sinh`](https://numpy.org/doc/stable/reference/generated/numpy.sinh.html)
- [`asnumpy.cosh`](#asnumpy-cosh)
- [`asnumpy.tanh`](#asnumpy-tanh)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.sinh(ap.ndarray.from_numpy(np.array([0., 1.], dtype=np.float64))).to_numpy()
array([0.        , 1.17520119])
```

### asnumpy.cosh

```python
asnumpy.cosh(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the hyperbolic cosine of each element.

This function computes the hyperbolic cosine for every element in the input array `x`.

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: An array containing the hyperbolic cosine of each element in `x`.

**See Also**
- [`numpy.cosh`](https://numpy.org/doc/stable/reference/generated/numpy.cosh.html)
- [`asnumpy.sinh`](#asnumpy-sinh)
- [`asnumpy.tanh`](#asnumpy-tanh)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.cosh(ap.ndarray.from_numpy(np.array([0., 1.], dtype=np.float64))).to_numpy()
array([1.        , 1.54308063])
```

### asnumpy.tanh

```python
asnumpy.tanh(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the hyperbolic tangent of each element.

This function computes the hyperbolic tangent for every element in the input array `x`.

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: An array containing the hyperbolic tangent of each element in `x`.

**See Also**
- [`numpy.tanh`](https://numpy.org/doc/stable/reference/generated/numpy.tanh.html)
- [`asnumpy.sinh`](#asnumpy-sinh)
- [`asnumpy.cosh`](#asnumpy-cosh)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.tanh(ap.ndarray.from_numpy(np.array([0., 1.], dtype=np.float64))).to_numpy()
array([0.        , 0.76159416])
```

### asnumpy.arcsinh

```python
asnumpy.arcsinh(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the inverse hyperbolic sine of each element.

This function computes the inverse hyperbolic sine for every element in the input array `x`.

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: An array containing the inverse hyperbolic sine of each element in `x`.

**See Also**
- [`numpy.arcsinh`](https://numpy.org/doc/stable/reference/generated/numpy.arcsinh.html)
- [`asnumpy.sinh`](#asnumpy-sinh)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.arcsinh(ap.ndarray.from_numpy(np.array([0., 1.17520119], dtype=np.float64))).to_numpy()
array([0., 1.])
```

### asnumpy.arccosh

```python
asnumpy.arccosh(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the inverse hyperbolic cosine of each element.

This function computes the inverse hyperbolic cosine for every element in the input array `x`.

Input values below 1 produce `NaN`, matching NumPy (covered by the tests).

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: An array containing the inverse hyperbolic cosine of each element in `x`.

**See Also**
- [`numpy.arccosh`](https://numpy.org/doc/stable/reference/generated/numpy.arccosh.html)
- [`asnumpy.cosh`](#asnumpy-cosh)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.arccosh(ap.ndarray.from_numpy(np.array([1., 1.54308063], dtype=np.float64))).to_numpy()
array([0., 1.])
```

### asnumpy.arctanh

```python
asnumpy.arctanh(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the inverse hyperbolic tangent of each element.

This function computes the inverse hyperbolic tangent for every element in the input array `x`.

Inputs with |x| = 1 return `inf`, while |x| > 1 returns `NaN`, matching NumPy (covered by the tests).

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: An array containing the inverse hyperbolic tangent of each element in `x`.

**See Also**
- [`numpy.arctanh`](https://numpy.org/doc/stable/reference/generated/numpy.arctanh.html)
- [`asnumpy.tanh`](#asnumpy-tanh)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.arctanh(ap.ndarray.from_numpy(np.array([0., 0.76159416], dtype=np.float64))).to_numpy()
array([0.        , 1.00000001])
```

## Arithmetic Operations

### asnumpy.add

```python
asnumpy.add(x1: ArrayLike, x2: ArrayLike) -> ndarray
```

Calculate the sum of two inputs element-wise.

This function adds `x1` and `x2` element by element.

As a ufunc, the float32/float64 kernels do not accept a `dtype` argument (passing one raises `TypeError`); other input dtypes fall back to the native implementation, which does accept `dtype`.

**Arguments**
- `x1` (ArrayLike): First input array or scalar.
- `x2` (ArrayLike): Second input array or scalar.

**Returns**
- `ndarray`: The sum of `x1` and `x2`.

**See Also**
- [`numpy.add`](https://numpy.org/doc/stable/reference/generated/numpy.add.html)
- [`asnumpy.subtract`](#asnumpy-subtract)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.add(ap.ndarray.from_numpy(np.array([10, 20], dtype=np.int32)), ap.ndarray.from_numpy(np.array([5, 5], dtype=np.int32))).to_numpy()
array([15, 25], dtype=int32)
```

### asnumpy.subtract

```python
asnumpy.subtract(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the difference between two inputs element-wise.

This function subtracts `x2` from `x1` element by element.

**Arguments**
- `x1` (ArrayLike): The array to subtract from.
- `x2` (ArrayLike): The array to subtract.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The difference `x1 - x2`.

**See Also**
- [`numpy.subtract`](https://numpy.org/doc/stable/reference/generated/numpy.subtract.html)
- [`asnumpy.add`](#asnumpy-add)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.subtract(ap.ndarray.from_numpy(np.array([10, 5], dtype=np.float32)), ap.ndarray.from_numpy(np.array([2, 2], dtype=np.float32))).to_numpy()
array([8., 3.], dtype=float32)
```

### asnumpy.multiply

```python
asnumpy.multiply(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the product of two inputs element-wise.

This function multiplies `x1` and `x2` element by element.

**Arguments**
- `x1` (ArrayLike): First input array or scalar.
- `x2` (ArrayLike): Second input array or scalar.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The product of `x1` and `x2`.

**See Also**
- [`numpy.multiply`](https://numpy.org/doc/stable/reference/generated/numpy.multiply.html)
- [`asnumpy.divide`](#asnumpy-divide)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.multiply(ap.ndarray.from_numpy(np.array([2.0, 4.0], dtype=np.float32)), ap.ndarray.from_numpy(np.array([3.0, 0.5], dtype=np.float32))).to_numpy()
array([6., 2.], dtype=float32)
```

### asnumpy.divide

```python
asnumpy.divide(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the division of two inputs element-wise.

This function divides `x1` by `x2` element by element, performing true division.

**Arguments**
- `x1` (ArrayLike): The dividend.
- `x2` (ArrayLike): The divisor.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The quotient of `x1` divided by `x2`.

**See Also**
- [`numpy.divide`](https://numpy.org/doc/stable/reference/generated/numpy.divide.html)
- [`asnumpy.multiply`](#asnumpy-multiply)
- [`asnumpy.floor_divide`](#asnumpy-floor-divide)
- [`asnumpy.true_divide`](#asnumpy-true-divide)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.divide(ap.ndarray.from_numpy(np.array([6, 12], dtype=np.float32)), ap.ndarray.from_numpy(np.array([3, 4], dtype=np.float32))).to_numpy()
array([2., 3.], dtype=float32)
```

### asnumpy.true_divide

```python
asnumpy.true_divide(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the true division of two inputs element-wise.

This function divides `x1` by `x2` element by element. It is an alias for `divide`.

**Arguments**
- `x1` (ArrayLike): The dividend.
- `x2` (ArrayLike): The divisor.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The quotient of `x1` divided by `x2`.

**See Also**
- [`numpy.true_divide`](https://numpy.org/doc/stable/reference/generated/numpy.true_divide.html)
- [`asnumpy.divide`](#asnumpy-divide)
- [`asnumpy.floor_divide`](#asnumpy-floor-divide)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.true_divide(ap.ndarray.from_numpy(np.array([6, 12], dtype=np.int32)), ap.ndarray.from_numpy(np.array([3, 4], dtype=np.int32))).to_numpy()
array([2., 3.])
```

### asnumpy.floor_divide

```python
asnumpy.floor_divide(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the floor division of two inputs element-wise.

This function divides `x1` by `x2` and rounds the quotient down to the nearest integer. It corresponds to the `//` operator.

**Arguments**
- `x1` (ArrayLike): The dividend.
- `x2` (ArrayLike): The divisor.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The result of floor division.

**See Also**
- [`numpy.floor_divide`](https://numpy.org/doc/stable/reference/generated/numpy.floor_divide.html)
- [`asnumpy.divide`](#asnumpy-divide)
- [`asnumpy.floor`](#asnumpy-floor)
- [`asnumpy.true_divide`](#asnumpy-true-divide)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.floor_divide(ap.ndarray.from_numpy(np.array([10, 10], dtype=np.float32)), ap.ndarray.from_numpy(np.array([3, 4], dtype=np.float32))).to_numpy()
array([3., 2.], dtype=float32)
```

### asnumpy.power

```python
asnumpy.power(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the power of bases raised to exponents.

This function raises elements of `x1` to the power of elements of `x2`.

**Arguments**
- `x1` (ArrayLike): The bases.
- `x2` (ArrayLike): The exponents.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The result of `x1 ** x2`.

**See Also**
- [`numpy.power`](https://numpy.org/doc/stable/reference/generated/numpy.power.html)
- [`asnumpy.float_power`](#asnumpy-float-power)
- [`asnumpy.square`](#asnumpy-square)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.power(ap.ndarray.from_numpy(np.array([2, 5], dtype=np.int32)), ap.ndarray.from_numpy(np.array([3, 2], dtype=np.int32))).to_numpy()
array([ 8, 25], dtype=int32)
```

### asnumpy.float_power

```python
asnumpy.float_power(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the power of bases raised to exponents, promoting to float.

This function raises elements of `x1` to the power of elements of `x2`, casting the inputs to floating point first. Unlike NumPy, a float32 input returns a float32 result when `dtype` is omitted; pass `dtype=float64` to get a float64 result (the no-dtype difference is tracked as a known failing case).

**Arguments**
- `x1` (ArrayLike): The bases.
- `x2` (ArrayLike): The exponents.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The result of `x1 ** x2`.

**See Also**
- [`numpy.float_power`](https://numpy.org/doc/stable/reference/generated/numpy.float_power.html)
- [`asnumpy.power`](#asnumpy-power)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([2, 5], dtype=np.float32))
>>> b = ap.ndarray.from_numpy(np.array([3, 2], dtype=np.float32))
>>> ap.float_power(a, b, dtype=ap.float64).to_numpy()
array([ 8., 25.])
```

### asnumpy.negative

```python
asnumpy.negative(x: ArrayLike) -> ndarray
```

Calculate the numerical negative element-wise.

This function negates each element in the input array, returning `-x`.

As a ufunc, the float32/float64/int32 kernels do not accept a `dtype` argument (passing one raises `TypeError`); other input dtypes fall back to the native implementation, which does accept `dtype`.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: The negative of the input array.

**See Also**
- [`numpy.negative`](https://numpy.org/doc/stable/reference/generated/numpy.negative.html)
- [`asnumpy.positive`](#asnumpy-positive)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.negative(ap.ndarray.from_numpy(np.array([10, -10], dtype=np.int32))).to_numpy()
array([-10,  10], dtype=int32)
```

### asnumpy.positive

```python
asnumpy.positive(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Apply the unary positive operator element-wise.

This function returns `+x` for each element. It effectively returns a copy of the array.

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The input array with the positive unary operator applied.

**See Also**
- [`numpy.positive`](https://numpy.org/doc/stable/reference/generated/numpy.positive.html)
- [`asnumpy.negative`](#asnumpy-negative)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.positive(ap.ndarray.from_numpy(np.array([-5, 5], dtype=np.float32))).to_numpy()
array([-5.,  5.], dtype=float32)
```

### asnumpy.reciprocal

```python
asnumpy.reciprocal(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the reciprocal of each element.

This function computes the multiplicative inverse, `1 / x`, for every element in the input array.

Integer input is not supported by the current native kernel (tracked as a known failing case); use a floating-point array.

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The reciprocal of each element in `x`.

**See Also**
- [`numpy.reciprocal`](https://numpy.org/doc/stable/reference/generated/numpy.reciprocal.html)
- [`asnumpy.divide`](#asnumpy-divide)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.reciprocal(ap.ndarray.from_numpy(np.array([1., 2., 4.], dtype=np.float32))).to_numpy()
array([1.  , 0.5 , 0.25], dtype=float32)
```

### asnumpy.mod

```python
asnumpy.mod(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the remainder of division element-wise.

This function computes the remainder of `x1` divided by `x2`. It behaves like the Python `%` operator, where the result takes the sign of the divisor `x2`.

**Arguments**
- `x1` (ArrayLike): The dividend.
- `x2` (ArrayLike): The divisor.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The remainder of the division.

**See Also**
- [`numpy.mod`](https://numpy.org/doc/stable/reference/generated/numpy.mod.html)
- [`asnumpy.remainder`](#asnumpy-remainder)
- [`asnumpy.fmod`](#asnumpy-fmod)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.mod(ap.ndarray.from_numpy(np.array([-4, -4, 4, 4], dtype=np.int32)), ap.ndarray.from_numpy(np.array([3, -3, 3, -3], dtype=np.int32))).to_numpy()
array([ 2, -1,  1, -2], dtype=int32)
```

### asnumpy.remainder

```python
asnumpy.remainder(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the remainder of division element-wise.

This function computes the remainder of `x1` divided by `x2`. It is an alias for `mod`, and the result takes the sign of the divisor `x2`.

**Arguments**
- `x1` (ArrayLike): The dividend.
- `x2` (ArrayLike): The divisor.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The remainder of the division.

**See Also**
- [`numpy.remainder`](https://numpy.org/doc/stable/reference/generated/numpy.remainder.html)
- [`asnumpy.mod`](#asnumpy-mod)
- [`asnumpy.fmod`](#asnumpy-fmod)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.remainder(ap.ndarray.from_numpy(np.array([5, -5], dtype=np.int32)), ap.ndarray.from_numpy(np.array([3, 3], dtype=np.int32))).to_numpy()
array([2, 1], dtype=int32)
```

### asnumpy.fmod

```python
asnumpy.fmod(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the floating-point remainder of division.

This function computes the remainder of `x1` divided by `x2`. The result carries the sign of the dividend `x1`, consistent with the C `fmod` function.

**Arguments**
- `x1` (ArrayLike): The dividend.
- `x2` (ArrayLike): The divisor.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `ndarray`: The remainder of the division.

**See Also**
- [`numpy.fmod`](https://numpy.org/doc/stable/reference/generated/numpy.fmod.html)
- [`asnumpy.mod`](#asnumpy-mod)
- [`asnumpy.remainder`](#asnumpy-remainder)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.fmod(ap.ndarray.from_numpy(np.array([-4, -4, 4, 4], dtype=np.float32)), ap.ndarray.from_numpy(np.array([3, -3, 3, -3], dtype=np.float32))).to_numpy()
array([-1., -1.,  1.,  1.], dtype=float32)
```

### asnumpy.modf

```python
asnumpy.modf(x: ArrayLike) -> tuple
```

Separate the fractional and integral parts of elements.

This function splits each element of `x` into its fractional and integral components and returns them as `(fractional, integral)`. Negative inputs currently round toward negative infinity instead of toward zero, which differs from NumPy (tracked as a known failing case); `float16` and integer inputs are not supported.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `tuple of ndarray`: A tuple containing the fractional parts of `x` and the integral parts of `x`.

**See Also**
- [`numpy.modf`](https://numpy.org/doc/stable/reference/generated/numpy.modf.html)
- [`asnumpy.divmod`](#asnumpy-divmod)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> frac, integral = ap.modf(ap.ndarray.from_numpy(np.array([1.5, 2.5], dtype=np.float32)))
>>> frac.to_numpy()
array([0.5, 0.5], dtype=float32)
>>> integral.to_numpy()
array([1., 2.], dtype=float32)
```

### asnumpy.divmod

```python
asnumpy.divmod(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> tuple
```

Calculate both the quotient and the remainder.

This function performs floor division and modulus simultaneously. It returns the pair `(x1 // x2, x1 % x2)`.

**Arguments**
- `x1` (ArrayLike): The dividend.
- `x2` (ArrayLike): The divisor.
- `dtype` (DTypeLike, optional): Desired data type for the output array.

**Returns**
- `tuple of ndarray`: A tuple containing the element-wise floor quotient and the element-wise remainder.

**See Also**
- [`numpy.divmod`](https://numpy.org/doc/stable/reference/generated/numpy.divmod.html)
- [`asnumpy.floor_divide`](#asnumpy-floor-divide)
- [`asnumpy.remainder`](#asnumpy-remainder)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> quotient, rem = ap.divmod(ap.ndarray.from_numpy(np.array([10, 11], dtype=np.float32)), ap.ndarray.from_numpy(np.array([3, 3], dtype=np.float32)))
>>> quotient.to_numpy()
array([3., 3.], dtype=float32)
>>> rem.to_numpy()
array([1., 2.], dtype=float32)
```

## Exponents and Logarithms

### asnumpy.exp

```python
asnumpy.exp(x: ArrayLike) -> ndarray
```

Calculate the exponential of each element.

This function computes `e` raised to the power of each element in `x`, where `e` is the base of the natural logarithm.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: Element-wise exponential of `x`.

**See Also**
- [`numpy.exp`](https://numpy.org/doc/stable/reference/generated/numpy.exp.html)
- [`asnumpy.expm1`](#asnumpy-expm1)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.exp(ap.ndarray.from_numpy(np.array([1., 2.], dtype=np.float64))).to_numpy()
array([2.71828183, 7.3890561 ])
```

### asnumpy.exp2

```python
asnumpy.exp2(x: ArrayLike) -> ndarray
```

Calculate 2 raised to the power of each element.

This function computes the base-2 exponential for every element in the input array `x`.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: Element-wise 2 to the power `x`.

**See Also**
- [`numpy.exp2`](https://numpy.org/doc/stable/reference/generated/numpy.exp2.html)
- [`asnumpy.power`](#asnumpy-power)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.exp2(ap.ndarray.from_numpy(np.array([3], dtype=np.int32))).to_numpy()
array([8.])
```

### asnumpy.expm1

```python
asnumpy.expm1(x: ArrayLike) -> ndarray
```

Calculate `exp(x) - 1` for each element.

This function computes the exponential of each element minus one. It is designed to be more accurate than `exp(x) - 1` for values of `x` close to zero.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: Element-wise exponential minus one.

**See Also**
- [`numpy.expm1`](https://numpy.org/doc/stable/reference/generated/numpy.expm1.html)
- [`asnumpy.exp`](#asnumpy-exp)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.expm1(ap.ndarray.from_numpy(np.array([1e-10], dtype=np.float64))).to_numpy()
array([1.e-10])
```

### asnumpy.log

```python
asnumpy.log(x: ArrayLike) -> ndarray
```

Calculate the natural logarithm of each element.

This function computes the logarithm to the base `e` for every element in the input array `x`.

Input 0 returns `-inf` and negative input returns `NaN`, matching NumPy (covered by the tests).

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: The natural logarithm of `x`, element-wise.

**See Also**
- [`numpy.log`](https://numpy.org/doc/stable/reference/generated/numpy.log.html)
- [`asnumpy.log10`](#asnumpy-log10)
- [`asnumpy.log2`](#asnumpy-log2)
- [`asnumpy.log1p`](#asnumpy-log1p)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.log(ap.ndarray.from_numpy(np.array([np.e], dtype=np.float64))).to_numpy()
array([1.])
```

### asnumpy.log2

```python
asnumpy.log2(x: ArrayLike) -> ndarray
```

Calculate the base-2 logarithm of each element.

This function computes the binary logarithm (base 2) for every element in the input array `x`.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: Base-2 logarithm of `x`.

**See Also**
- [`numpy.log2`](https://numpy.org/doc/stable/reference/generated/numpy.log2.html)
- [`asnumpy.log`](#asnumpy-log)
- [`asnumpy.log10`](#asnumpy-log10)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.log2(ap.ndarray.from_numpy(np.array([8.], dtype=np.float64))).to_numpy()
array([3.])
```

### asnumpy.log10

```python
asnumpy.log10(x: ArrayLike) -> ndarray
```

Calculate the base-10 logarithm of each element.

This function computes the common logarithm (base 10) for every element in the input array `x`.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: The base 10 logarithm of `x`, element-wise.

**See Also**
- [`numpy.log10`](https://numpy.org/doc/stable/reference/generated/numpy.log10.html)
- [`asnumpy.log`](#asnumpy-log)
- [`asnumpy.log2`](#asnumpy-log2)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.log10(ap.ndarray.from_numpy(np.array([100.], dtype=np.float64))).to_numpy()
array([2.])
```

### asnumpy.log1p

```python
asnumpy.log1p(x: ArrayLike) -> ndarray
```

Calculate the natural logarithm of `1 + x` for each element.

This function computes `log(1 + x)` element-wise. It is designed to provide better precision than `log(1 + x)` when `x` is close to zero.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: Natural logarithm of `1 + x`, element-wise.

**See Also**
- [`numpy.log1p`](https://numpy.org/doc/stable/reference/generated/numpy.log1p.html)
- [`asnumpy.log`](#asnumpy-log)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.log1p(ap.ndarray.from_numpy(np.array([1e-99], dtype=np.float64))).to_numpy()
array([1.e-99])
```

### asnumpy.logaddexp

```python
asnumpy.logaddexp(x1: ArrayLike, x2: ArrayLike) -> ndarray
```

Calculate the logarithm of the sum of exponentials of the inputs.

This function computes `log(exp(x1) + exp(x2))`. It is numerically stable and useful for operations involving probabilities in log-space.

**Arguments**
- `x1` (ArrayLike): Input array.
- `x2` (ArrayLike): Input array.

**Returns**
- `ndarray`: Logarithm of `exp(x1) + exp(x2)`.

**See Also**
- [`numpy.logaddexp`](https://numpy.org/doc/stable/reference/generated/numpy.logaddexp.html)
- [`asnumpy.logaddexp2`](#asnumpy-logaddexp2)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.logaddexp(ap.ndarray.from_numpy(np.array([0], dtype=np.int32)), ap.ndarray.from_numpy(np.array([0], dtype=np.int32))).to_numpy()
array([0.69314718])
```

### asnumpy.logaddexp2

```python
asnumpy.logaddexp2(x1: ArrayLike, x2: ArrayLike) -> ndarray
```

Calculate the base-2 logarithm of the sum of base-2 exponentials of the inputs.

This function computes `log2(2**x1 + 2**x2)`. It is a base-2 analog of `logaddexp`.

**Arguments**
- `x1` (ArrayLike): Input array.
- `x2` (ArrayLike): Input array.

**Returns**
- `ndarray`: Base-2 logarithm of `2**x1 + 2**x2`.

**See Also**
- [`numpy.logaddexp2`](https://numpy.org/doc/stable/reference/generated/numpy.logaddexp2.html)
- [`asnumpy.logaddexp`](#asnumpy-logaddexp)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.logaddexp2(ap.ndarray.from_numpy(np.array([1], dtype=np.int32)), ap.ndarray.from_numpy(np.array([1], dtype=np.int32))).to_numpy()
array([2.])
```

## Miscellaneous Functions

### asnumpy.absolute

```python
asnumpy.absolute(x: ArrayLike) -> ndarray
```

Calculate the absolute value of each element.

This function computes the absolute value for every element in the input array `x`.

Complex input is not supported by the current native kernel (tracked as a known failing case).

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: An array containing the absolute value of each element in `x`.

**See Also**
- [`numpy.absolute`](https://numpy.org/doc/stable/reference/generated/numpy.absolute.html)
- [`asnumpy.fabs`](#asnumpy-fabs)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.absolute(ap.ndarray.from_numpy(np.array([-2.5, 2.5], dtype=np.float32))).to_numpy()
array([2.5, 2.5], dtype=float32)
```

### asnumpy.fabs

```python
asnumpy.fabs(x: ArrayLike) -> ndarray
```

Calculate the absolute value for real-valued elements.

This function computes the absolute value of each element in `x`. It is designed for real numbers and does not handle complex conjugation.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: An array containing the absolute values of `x`.

**See Also**
- [`numpy.fabs`](https://numpy.org/doc/stable/reference/generated/numpy.fabs.html)
- [`asnumpy.absolute`](#asnumpy-absolute)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.fabs(ap.ndarray.from_numpy(np.array([-2.5, 2.5], dtype=np.float32))).to_numpy()
array([2.5, 2.5], dtype=float32)
```

### asnumpy.sign

```python
asnumpy.sign(x: ArrayLike) -> ndarray
```

Determine the sign of each element.

This function returns an element-wise indication of the sign of a number: -1 for negative, 0 for zero, and 1 for positive.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: The sign of each element in `x`.

**See Also**
- [`numpy.sign`](https://numpy.org/doc/stable/reference/generated/numpy.sign.html)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.sign(ap.ndarray.from_numpy(np.array([-5, 0, 5], dtype=np.float32))).to_numpy()
array([-1.,  0.,  1.], dtype=float32)
```

### asnumpy.heaviside

```python
asnumpy.heaviside(x1: ArrayLike, x2: ArrayLike) -> ndarray
```

Compute the Heaviside step function.

This function calculates the Heaviside step function for each element in `x1`. The value is 0 for negative inputs, 1 for positive inputs, and `x2` when the input is zero.

**Arguments**
- `x1` (ArrayLike): Input array.
- `x2` (ArrayLike): Value to use when `x1` is 0.

**Returns**
- `ndarray`: The result of the Heaviside step function.

**See Also**
- [`numpy.heaviside`](https://numpy.org/doc/stable/reference/generated/numpy.heaviside.html)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> x1 = ap.ndarray.from_numpy(np.array([-1.5, 0, 1.5], dtype=np.float32))
>>> x2 = ap.ndarray.from_numpy(np.array([0.5, 0.5, 0.5], dtype=np.float32))
>>> ap.heaviside(x1, x2).to_numpy()
array([0. , 0.5, 1. ], dtype=float32)
```

### asnumpy.sqrt

```python
asnumpy.sqrt(x: ArrayLike) -> ndarray
```

Calculate the non-negative square root of each element.

This function computes the square root for every element in the input array `x`.

**Arguments**
- `x` (ArrayLike): The values whose square-roots are required.

**Returns**
- `ndarray`: An array of the same shape as `x`, containing the positive square-root of each element.

**See Also**
- [`numpy.sqrt`](https://numpy.org/doc/stable/reference/generated/numpy.sqrt.html)
- [`asnumpy.square`](#asnumpy-square)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.sqrt(ap.ndarray.from_numpy(np.array([1, 4, 16], dtype=np.int32))).to_numpy()
array([1., 2., 4.])
```

### asnumpy.square

```python
asnumpy.square(x: ArrayLike) -> ndarray
```

Calculate the square of each element.

This function computes the square of the input `x` element-wise.

**Arguments**
- `x` (ArrayLike): Input data.

**Returns**
- `ndarray`: Element-wise `x*x`, of the same shape and dtype as `x`.

**See Also**
- [`numpy.square`](https://numpy.org/doc/stable/reference/generated/numpy.square.html)
- [`asnumpy.sqrt`](#asnumpy-sqrt)
- [`asnumpy.power`](#asnumpy-power)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.square(ap.ndarray.from_numpy(np.array([2, 3, 4], dtype=np.int32))).to_numpy()
array([ 4,  9, 16], dtype=int32)
```

### asnumpy.clip

```python
asnumpy.clip(a: ArrayLike, a_min: Union[ArrayLike, float], a_max: Union[ArrayLike, float]) -> ndarray
```

Constrain array values to a given range.

This function limits the values in `a` to be within the interval [`a_min`, `a_max`]. Any value less than `a_min` is set to `a_min`, and any value greater than `a_max` is set to `a_max`.

**Arguments**
- `a` (ArrayLike): Array containing elements to clip.
- `a_min` (ArrayLike or float): Minimum value.
- `a_max` (ArrayLike or float): Maximum value.

**Returns**
- `ndarray`: An array with the elements of `a` clipped to the specified range.

**See Also**
- [`numpy.clip`](https://numpy.org/doc/stable/reference/generated/numpy.clip.html)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1, 5, 10], dtype=np.float32))
>>> ap.clip(a, 3, 8).to_numpy()
array([3., 5., 8.], dtype=float32)
```

### asnumpy.nan_to_num

```python
asnumpy.nan_to_num(x: ArrayLike, nan: float = 0.0, posinf: Optional[float] = None, neginf: Optional[float] = None) -> ndarray
```

Replace NaN and infinity with finite values.

This function replaces NaN with zero (or a specified value) and infinity with large finite numbers (or specified values).

The current native implementation always uses the float32 maximum/minimum as the default `posinf`/`neginf` replacements, regardless of the input dtype; pass explicit values when a different replacement is required.

**Arguments**
- `x` (ArrayLike): Input data.
- `nan` (float, optional): Value to be used to fill NaN values. Default is 0.0.
- `posinf` (float, optional): Value to be used to fill positive infinity values. Default is a very large number.
- `neginf` (float, optional): Value to be used to fill negative infinity values. Default is a very small (negative) number.

**Returns**
- `ndarray`: Array with the same shape as `x` and the same dtype, with replacements applied.

**See Also**
- [`numpy.nan_to_num`](https://numpy.org/doc/stable/reference/generated/numpy.nan_to_num.html)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.nan_to_num(ap.ndarray.from_numpy(np.array([np.inf, -np.inf, np.nan], dtype=np.float32))).to_numpy()
array([ 3.4028235e+38, -3.4028235e+38,  0.0000000e+00], dtype=float32)
```

### asnumpy.relu

```python
asnumpy.relu(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the Rectified Linear Unit (ReLU) activation.

This function applies the ReLU operation element-wise, returning `x` if positive and 0 otherwise.

`float32` and integer inputs are covered by the tests; `float64` is not supported by the current native kernel (tracked as a known failing case).

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: An array with the same shape as `x`, with negative values replaced by 0.

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.relu(ap.ndarray.from_numpy(np.array([-2, 0, 2], dtype=np.int32))).to_numpy()
array([0, 0, 2], dtype=int32)
```

### asnumpy.gelu

```python
asnumpy.gelu(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the Gaussian Error Linear Unit (GELU) activation.

This function applies the GELU operation, which weights inputs by their probability under a Gaussian distribution.

Only `float32` is supported by the current native kernel; `float64` and integer inputs are not (tracked as known failing cases).

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The result of the GELU function applied to `x`.

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.gelu(ap.ndarray.from_numpy(np.array([-1.0, 0.0, 1.0], dtype=np.float32))).to_numpy()
array([-0.15865526,  0.        ,  0.8413447 ], dtype=float32)
```

### asnumpy.sinc

```python
asnumpy.sinc(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the normalized sinc function of each element.

This function computes the normalized sinc function, `sin(pi * x) / (pi * x)`, for every element in the input array `x`.

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The normalized sinc function evaluated at `x`.

**See Also**
- [`numpy.sinc`](https://numpy.org/doc/stable/reference/generated/numpy.sinc.html)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.sinc(ap.ndarray.from_numpy(np.array([0., 0.5], dtype=np.float64))).to_numpy()
array([1.        , 0.63661977])
```

## Rounding

### asnumpy.around

```python
asnumpy.around(x: ArrayLike, decimals: int = 0, dtype: DTypeLike = None) -> ndarray
```

Round elements to a specified number of decimal places.

This function rounds each element in `x` to the given number of decimals.

**Arguments**
- `x` (ArrayLike): Input data.
- `decimals` (int, optional): Number of decimal places to round to (default: 0). If decimals is negative, it specifies the number of positions to the left of the decimal point.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: An array of the same type as `x`, containing the rounded values.

**See Also**
- [`numpy.around`](https://numpy.org/doc/stable/reference/generated/numpy.around.html)
- [`asnumpy.round_`](#asnumpy-round-)
- [`asnumpy.ceil`](#asnumpy-ceil)
- [`asnumpy.floor`](#asnumpy-floor)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.around(ap.ndarray.from_numpy(np.array([0.55, 1.55], dtype=np.float64)), decimals=1).to_numpy()
array([0.6, 1.6])
```

### asnumpy.round_

```python
asnumpy.round_(x: ArrayLike, decimals: int = 0, dtype: DTypeLike = None) -> ndarray
```

Round elements to a specified number of decimal places.

This function rounds each element in `x` to the given number of decimals. It is an alias for `around`.

**Arguments**
- `x` (ArrayLike): Input data.
- `decimals` (int, optional): Number of decimal places to round to (default: 0). If decimals is negative, it specifies the number of positions to the left of the decimal point.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: An array of the same type as `x`, containing the rounded values.

**See Also**
- [`numpy.round_`](https://numpy.org/doc/stable/reference/generated/numpy.round_.html)
- [`asnumpy.around`](#asnumpy-around)
- [`asnumpy.ceil`](#asnumpy-ceil)
- [`asnumpy.floor`](#asnumpy-floor)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.round_(ap.ndarray.from_numpy(np.array([0.55, 1.55], dtype=np.float64)), decimals=1).to_numpy()
array([0.6, 1.6])
```

### asnumpy.rint

```python
asnumpy.rint(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Round elements to the nearest integer.

This function rounds each element in the input array `x` to the closest integer value.

**Arguments**
- `x` (ArrayLike): Input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: Output array with the same shape and type as `x`.

**See Also**
- [`numpy.rint`](https://numpy.org/doc/stable/reference/generated/numpy.rint.html)
- [`asnumpy.floor`](#asnumpy-floor)
- [`asnumpy.ceil`](#asnumpy-ceil)
- [`asnumpy.trunc`](#asnumpy-trunc)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.rint(ap.ndarray.from_numpy(np.array([-1.2, 1.2], dtype=np.float64))).to_numpy()
array([-1.,  1.])
```

### asnumpy.fix

```python
asnumpy.fix(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Round elements towards zero.

This function rounds each floating-point element to the nearest integer closer to zero.

**Arguments**
- `x` (ArrayLike): An array of floats to be rounded.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The array of rounded numbers.

**See Also**
- [`numpy.fix`](https://numpy.org/doc/stable/reference/generated/numpy.fix.html)
- [`asnumpy.trunc`](#asnumpy-trunc)
- [`asnumpy.floor`](#asnumpy-floor)
- [`asnumpy.ceil`](#asnumpy-ceil)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.fix(ap.ndarray.from_numpy(np.array([2.9, -2.9], dtype=np.float64))).to_numpy()
array([ 2., -2.])
```

### asnumpy.floor

```python
asnumpy.floor(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the floor of each element.

This function returns the largest integer less than or equal to each element in `x`.

`float16` and complex inputs are not supported by the current native kernel (tracked as known failing cases).

**Arguments**
- `x` (ArrayLike): Input data.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The floor of each element in `x`.

**See Also**
- [`numpy.floor`](https://numpy.org/doc/stable/reference/generated/numpy.floor.html)
- [`asnumpy.ceil`](#asnumpy-ceil)
- [`asnumpy.trunc`](#asnumpy-trunc)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.floor(ap.ndarray.from_numpy(np.array([-1.5, 1.5], dtype=np.float64))).to_numpy()
array([-2.,  1.])
```

### asnumpy.ceil

```python
asnumpy.ceil(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the ceiling of each element.

This function returns the smallest integer greater than or equal to each element in `x`.

**Arguments**
- `x` (ArrayLike): Input data.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The ceiling of each element in `x`.

**See Also**
- [`numpy.ceil`](https://numpy.org/doc/stable/reference/generated/numpy.ceil.html)
- [`asnumpy.floor`](#asnumpy-floor)
- [`asnumpy.trunc`](#asnumpy-trunc)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.ceil(ap.ndarray.from_numpy(np.array([-1.5, 1.5], dtype=np.float64))).to_numpy()
array([-1.,  2.])
```

### asnumpy.trunc

```python
asnumpy.trunc(x: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Truncate elements to their integer part.

This function returns the integer portion of each element in `x`, effectively discarding the fractional part.

**Arguments**
- `x` (ArrayLike): Input data.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The truncated value of each element in `x`.

**See Also**
- [`numpy.trunc`](https://numpy.org/doc/stable/reference/generated/numpy.trunc.html)
- [`asnumpy.floor`](#asnumpy-floor)
- [`asnumpy.ceil`](#asnumpy-ceil)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.trunc(ap.ndarray.from_numpy(np.array([-1.5, 1.5], dtype=np.float64))).to_numpy()
array([-1.,  1.])
```

## Sums, Products, Differences

### asnumpy.prod

```python
asnumpy.prod(a: ArrayLike, axis: AxisOptional = None, keepdims: bool = False, dtype: DTypeLike = None) -> Union[ndarray, float]
```

Calculate the product of elements.

This function multiplies elements in the input array `a`. If an `axis` is provided, the multiplication is performed along that axis.

Tests cover the `axis` reduction, and a no-axis global product is also exercised with float64 input. Integer input keeps the input dtype instead of NumPy's promotion, and `float16`, wide unsigned integers and complex inputs are not supported (tracked as known failing cases).

**Arguments**
- `a` (ArrayLike): Input array.
- `axis` (int or sequence of ints, optional): Axis or axes along which to operate. By default, the product of the flattened array is returned.
- `keepdims` (bool, optional): If True, the axes which are reduced are left in the result as dimensions with size one.
- `dtype` (DTypeLike, optional): The type of the returned array and of the accumulator in which the elements are multiplied.

**Returns**
- `ndarray or scalar`: The product of the elements.

**See Also**
- [`numpy.prod`](https://numpy.org/doc/stable/reference/generated/numpy.prod.html)
- [`asnumpy.sum`](#asnumpy-sum)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([[1., 2.], [3., 4.]], dtype=np.float32))
>>> ap.prod(a, axis=0).to_numpy()
array([3., 8.], dtype=float32)
```

### asnumpy.sum

```python
asnumpy.sum(a: ArrayLike, axis: AxisOptional = None, keepdims: bool = False, dtype: DTypeLike = None) -> Union[ndarray, float]
```

Calculate the sum of elements.

This function adds up elements in the input array `a`. If an `axis` is provided, the summation is performed along that axis.

Current test coverage requires explicitly specifying the `axis` parameter. Integer input keeps the input dtype instead of NumPy's promotion; `float16`, unsigned integers wider than 8 bits and complex inputs are not supported (tracked as known failing cases).

**Arguments**
- `a` (ArrayLike): Input array.
- `axis` (int or sequence of ints, optional): Axis or axes along which to operate. By default, the sum of the flattened array is returned.
- `keepdims` (bool, optional): If True, the axes which are reduced are left in the result as dimensions with size one.
- `dtype` (DTypeLike, optional): The type of the returned array and of the accumulator in which the elements are summed.

**Returns**
- `ndarray or scalar`: The sum of the elements.

**See Also**
- [`numpy.sum`](https://numpy.org/doc/stable/reference/generated/numpy.sum.html)
- [`asnumpy.prod`](#asnumpy-prod)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([[0.5, 1.5], [2., 3.]], dtype=np.float32))
>>> ap.sum(a, axis=0).to_numpy()
array([2.5, 4.5], dtype=float32)
```

### asnumpy.nanprod

```python
asnumpy.nanprod(a: ArrayLike, axis: AxisOptional = None, keepdims: bool = False, dtype: DTypeLike = None) -> Union[ndarray, float]
```

Calculate the product of elements, replacing NaNs with one.

This function multiplies elements in the input array `a`, treating any NaN values as 1. This ensures that NaNs do not propagate into the result.

`float16`, `float64`, unsigned integers and complex inputs are not supported by the current native kernel (tracked as known failing cases).

**Arguments**
- `a` (ArrayLike): Input array.
- `axis` (int or sequence of ints, optional): Axis or axes along which to operate. By default, the product of the flattened array is returned.
- `keepdims` (bool, optional): If True, the axes which are reduced are left in the result as dimensions with size one.
- `dtype` (DTypeLike, optional): The type of the returned array and of the accumulator.

**Returns**
- `ndarray or scalar`: The product of the elements, with NaNs treated as 1.

**See Also**
- [`numpy.nanprod`](https://numpy.org/doc/stable/reference/generated/numpy.nanprod.html)
- [`asnumpy.prod`](#asnumpy-prod)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([[1.0, np.nan], [3.0, 4.0]], dtype=np.float32))
>>> ap.nanprod(a, axis=0).to_numpy()
array([3., 4.], dtype=float32)
```

### asnumpy.nansum

```python
asnumpy.nansum(a: ArrayLike, axis: AxisOptional = None, keepdims: bool = False, dtype: DTypeLike = None) -> Union[ndarray, float]
```

Calculate the sum of elements, replacing NaNs with zero.

This function adds up elements in the input array `a`, treating any NaN values as 0. This ensures that NaNs do not propagate into the result.

`float16`, `float64`, unsigned integers and complex inputs are not supported by the current native kernel (tracked as known failing cases).

**Arguments**
- `a` (ArrayLike): Input array.
- `axis` (int or sequence of ints, optional): Axis or axes along which to operate. By default, the sum of the flattened array is returned.
- `keepdims` (bool, optional): If True, the axes which are reduced are left in the result as dimensions with size one.
- `dtype` (DTypeLike, optional): The type of the returned array and of the accumulator.

**Returns**
- `ndarray or scalar`: The sum of the elements, with NaNs treated as 0.

**See Also**
- [`numpy.nansum`](https://numpy.org/doc/stable/reference/generated/numpy.nansum.html)
- [`asnumpy.sum`](#asnumpy-sum)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([[1.0, np.nan], [3.0, 4.0]], dtype=np.float32))
>>> ap.nansum(a, axis=0).to_numpy()
array([4., 4.], dtype=float32)
```

### asnumpy.cumprod

```python
asnumpy.cumprod(a: ArrayLike, axis: AxisOptional = None, dtype: DTypeLike = None) -> ndarray
```

Calculate the cumulative product of elements.

This function computes the running product of elements along the specified axis.

Current test coverage requires explicitly specifying the `axis` parameter. Integer input keeps the input dtype instead of NumPy's promotion, and `float16`, unsigned integers and complex inputs are not supported (tracked as known failing cases).

**Arguments**
- `a` (ArrayLike): Input array.
- `axis` (int, required for the current implementation): Axis along which the cumulative operation is computed. Although the Python signature defaults to `None`, the wrapper forwards that value to an integer-only native binding; omitting `axis` or passing `None` does not flatten the input and is not supported. Pass an explicit integer axis. For a flattened cumulative operation on the Host, use the corresponding NumPy function on `a.to_numpy()`.
- `dtype` (DTypeLike, optional): Type of the returned array and of the accumulator.

**Returns**
- `ndarray`: A new array containing the cumulative product.

**See Also**
- [`numpy.cumprod`](https://numpy.org/doc/stable/reference/generated/numpy.cumprod.html)
- [`asnumpy.prod`](#asnumpy-prod)
- [`asnumpy.cumsum`](#asnumpy-cumsum)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1, 2, 3], dtype=np.int32))
>>> ap.cumprod(a, axis=0).to_numpy()
array([1, 2, 6], dtype=int32)
```

### asnumpy.cumsum

```python
asnumpy.cumsum(a: ArrayLike, axis: AxisOptional = None, dtype: DTypeLike = None) -> ndarray
```

Calculate the cumulative sum of elements.

This function computes the running total of elements along the specified axis.

Current test coverage requires explicitly specifying the `axis` parameter. Integer input keeps the input dtype instead of NumPy's promotion, and `float16`, unsigned integers and complex inputs are not supported (tracked as known failing cases).

**Arguments**
- `a` (ArrayLike): Input array.
- `axis` (int, required for the current implementation): Axis along which the cumulative operation is computed. Although the Python signature defaults to `None`, the wrapper forwards that value to an integer-only native binding; omitting `axis` or passing `None` does not flatten the input and is not supported. Pass an explicit integer axis. For a flattened cumulative operation on the Host, use the corresponding NumPy function on `a.to_numpy()`.
- `dtype` (DTypeLike, optional): Type of the returned array and of the accumulator.

**Returns**
- `ndarray`: A new array containing the cumulative sum.

**See Also**
- [`numpy.cumsum`](https://numpy.org/doc/stable/reference/generated/numpy.cumsum.html)
- [`asnumpy.sum`](#asnumpy-sum)
- [`asnumpy.cumprod`](#asnumpy-cumprod)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1, 2, 3], dtype=np.int32))
>>> ap.cumsum(a, axis=0).to_numpy()
array([1, 3, 6], dtype=int32)
```

### asnumpy.nancumprod

```python
asnumpy.nancumprod(a: ArrayLike, axis: AxisOptional = None, dtype: DTypeLike = None) -> ndarray
```

Calculate the cumulative product of elements, treating NaNs as one.

This function computes the running product of elements along the specified axis. Any NaN values encountered are treated as 1.

`float64`, unsigned integers and complex inputs are not supported by the current native kernel (tracked as known failing cases).

**Arguments**
- `a` (ArrayLike): Input array.
- `axis` (int, required for the current implementation): Axis along which the cumulative operation is computed. Although the Python signature defaults to `None`, the wrapper forwards that value to an integer-only native binding; omitting `axis` or passing `None` does not flatten the input and is not supported. Pass an explicit integer axis. For a flattened cumulative operation on the Host, use the corresponding NumPy function on `a.to_numpy()`.
- `dtype` (DTypeLike, optional): Type of the returned array and of the accumulator.

**Returns**
- `ndarray`: A new array containing the cumulative product.

**See Also**
- [`numpy.nancumprod`](https://numpy.org/doc/stable/reference/generated/numpy.nancumprod.html)
- [`asnumpy.cumprod`](#asnumpy-cumprod)
- [`asnumpy.nanprod`](#asnumpy-nanprod)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1.0, np.nan], dtype=np.float32))
>>> ap.nancumprod(a, axis=0).to_numpy()
array([1., 1.], dtype=float32)
```

### asnumpy.nancumsum

```python
asnumpy.nancumsum(a: ArrayLike, axis: AxisOptional = None, dtype: DTypeLike = None) -> ndarray
```

Calculate the cumulative sum of elements, treating NaNs as zero.

This function computes the running total of elements along the specified axis. Any NaN values encountered are treated as 0.

`float64`, unsigned integers and complex inputs are not supported by the current native kernel (tracked as known failing cases).

**Arguments**
- `a` (ArrayLike): Input array.
- `axis` (int, required for the current implementation): Axis along which the cumulative operation is computed. Although the Python signature defaults to `None`, the wrapper forwards that value to an integer-only native binding; omitting `axis` or passing `None` does not flatten the input and is not supported. Pass an explicit integer axis. For a flattened cumulative operation on the Host, use the corresponding NumPy function on `a.to_numpy()`.
- `dtype` (DTypeLike, optional): Type of the returned array and of the accumulator.

**Returns**
- `ndarray`: A new array containing the cumulative sum.

**See Also**
- [`numpy.nancumsum`](https://numpy.org/doc/stable/reference/generated/numpy.nancumsum.html)
- [`asnumpy.cumsum`](#asnumpy-cumsum)
- [`asnumpy.nansum`](#asnumpy-nansum)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1.0, np.nan], dtype=np.float32))
>>> ap.nancumsum(a, axis=0).to_numpy()
array([1., 1.], dtype=float32)
```

### asnumpy.cross

```python
asnumpy.cross(a: ArrayLike, b: ArrayLike, axis: AxisOptional = None) -> ndarray
```

Calculate the cross product of two vectors.

The vector axis must have length 3 after broadcasting. For an array of shape `(2, 3)`, use `axis=-1` for two vectors. For shape `(3, 2)`, use `axis=0`. Two-component vectors are unsupported.

**Arguments**
- `a` (ArrayLike): Components of the first vector(s).
- `b` (ArrayLike): Components of the second vector(s).
- `axis` (int, required for the current implementation): Axis that defines the vector(s). The native binding requires an explicit integer axis; pass `-1` for the last axis.

**Returns**
- `ndarray`: Vector cross product(s).

**See Also**
- [`numpy.cross`](https://numpy.org/doc/stable/reference/generated/numpy.cross.html)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> x = ap.ndarray.from_numpy(np.array([1, 2, 3], dtype=np.int32))
>>> y = ap.ndarray.from_numpy(np.array([4, 5, 6], dtype=np.int32))
>>> ap.cross(x, y, axis=-1).to_numpy()
array([-3,  6, -3], dtype=int32)
>>> a = ap.ndarray.from_numpy(np.array([[1, 0], [0, 1], [0, 0]], dtype=np.float32))
>>> b = ap.ndarray.from_numpy(np.array([[0, 0], [1, 0], [0, 1]], dtype=np.float32))
>>> ap.cross(a, b, axis=0).to_numpy()
array([[0., 1.],
       [0., 0.],
       [1., 0.]], dtype=float32)
```

## Extrema Finding

### asnumpy.maximum

```python
asnumpy.maximum(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the element-wise maximum of the inputs.

This function compares `x1` and `x2` and returns the larger value for each element.

**Arguments**
- `x1` (ArrayLike): The first input array.
- `x2` (ArrayLike): The second input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The maximum of `x1` and `x2`, element-wise.

**See Also**
- [`numpy.maximum`](https://numpy.org/doc/stable/reference/generated/numpy.maximum.html)
- [`asnumpy.minimum`](#asnumpy-minimum)
- [`asnumpy.fmax`](#asnumpy-fmax)
- [`asnumpy.amax`](#asnumpy-amax)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.maximum(ap.ndarray.from_numpy(np.array([2, 3], dtype=np.int32)), ap.ndarray.from_numpy(np.array([1, 5], dtype=np.int32))).to_numpy()
array([2, 5], dtype=int32)
```

### asnumpy.minimum

```python
asnumpy.minimum(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the element-wise minimum of the inputs.

This function compares `x1` and `x2` and returns the smaller value for each element.

**Arguments**
- `x1` (ArrayLike): The first input array.
- `x2` (ArrayLike): The second input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The minimum of `x1` and `x2`, element-wise.

**See Also**
- [`numpy.minimum`](https://numpy.org/doc/stable/reference/generated/numpy.minimum.html)
- [`asnumpy.maximum`](#asnumpy-maximum)
- [`asnumpy.fmin`](#asnumpy-fmin)
- [`asnumpy.amin`](#asnumpy-amin)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.minimum(ap.ndarray.from_numpy(np.array([2, 3], dtype=np.int32)), ap.ndarray.from_numpy(np.array([1, 5], dtype=np.int32))).to_numpy()
array([1, 3], dtype=int32)
```

### asnumpy.fmax

```python
asnumpy.fmax(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the element-wise maximum of the inputs, ignoring NaNs.

This function compares `x1` and `x2` and returns the larger value. If a NaN is encountered, the other value is returned.

**Arguments**
- `x1` (ArrayLike): The first input array.
- `x2` (ArrayLike): The second input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The maximum of `x1` and `x2`, element-wise.

**See Also**
- [`numpy.fmax`](https://numpy.org/doc/stable/reference/generated/numpy.fmax.html)
- [`asnumpy.fmin`](#asnumpy-fmin)
- [`asnumpy.maximum`](#asnumpy-maximum)
- [`asnumpy.amax`](#asnumpy-amax)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.fmax(ap.ndarray.from_numpy(np.array([np.nan, 2], dtype=np.float64)), ap.ndarray.from_numpy(np.array([1, np.nan], dtype=np.float64))).to_numpy()
array([1., 2.])
```

### asnumpy.fmin

```python
asnumpy.fmin(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the element-wise minimum of the inputs, ignoring NaNs.

This function compares `x1` and `x2` and returns the smaller value. If a NaN is encountered, the other value is returned.

**Arguments**
- `x1` (ArrayLike): The first input array.
- `x2` (ArrayLike): The second input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The minimum of `x1` and `x2`, element-wise.

**See Also**
- [`numpy.fmin`](https://numpy.org/doc/stable/reference/generated/numpy.fmin.html)
- [`asnumpy.fmax`](#asnumpy-fmax)
- [`asnumpy.minimum`](#asnumpy-minimum)
- [`asnumpy.amin`](#asnumpy-amin)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.fmin(ap.ndarray.from_numpy(np.array([np.nan, 2], dtype=np.float64)), ap.ndarray.from_numpy(np.array([1, np.nan], dtype=np.float64))).to_numpy()
array([1., 2.])
```

### asnumpy.max

```python
asnumpy.max(a: ArrayLike, axis: AxisOptional = None, keepdims: bool = False) -> Union[ndarray, float]
```

Calculate the maximum value of the array.

This function finds the largest value in the array `a`. If an `axis` is provided, the maximum is computed along that axis.

The float32 global reduction (`axis=None`) is excluded from the tests because the returned dtype differs from NumPy's.

**Arguments**
- `a` (ArrayLike): Input data.
- `axis` (int, optional): Axis along which to operate. The native binding accepts a single integer axis; by default the flattened input is reduced.
- `keepdims` (bool, optional): If this is set to True, the axes which are reduced are left in the result as dimensions with size one.

**Returns**
- `ndarray or scalar`: Maximum of `a`.

**See Also**
- [`numpy.max`](https://numpy.org/doc/stable/reference/generated/numpy.max.html)
- [`asnumpy.min`](#asnumpy-min)
- [`asnumpy.maximum`](#asnumpy-maximum)
- [`asnumpy.amax`](#asnumpy-amax)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1, 2, 3], dtype=np.int64))
>>> ap.max(a)
np.int64(3)
```

### asnumpy.amax

```python
asnumpy.amax(a: ArrayLike, axis: AxisOptional = None, keepdims: bool = False) -> Union[ndarray, float]
```

Calculate the maximum value of the array.

This function finds the largest value in the array `a`. It is an alias for `max`.

The int64 global reduction is marked xfail for the `amax`/`amin` entries (it works through `max`/`min`); the float32 global reduction differs in dtype from NumPy.

**Arguments**
- `a` (ArrayLike): Input data.
- `axis` (int, optional): Axis along which to operate. The native binding accepts a single integer axis; by default the flattened input is reduced.
- `keepdims` (bool, optional): If this is set to True, the axes which are reduced are left in the result as dimensions with size one.

**Returns**
- `ndarray or scalar`: Maximum of `a`.

**See Also**
- [`numpy.amax`](https://numpy.org/doc/stable/reference/generated/numpy.amax.html)
- [`asnumpy.amin`](#asnumpy-amin)
- [`asnumpy.maximum`](#asnumpy-maximum)
- [`asnumpy.max`](#asnumpy-max)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1.0, 2.0, 3.0], dtype=np.float64))
>>> ap.amax(a)
np.float64(3.0)
```

### asnumpy.nanmax

```python
asnumpy.nanmax(a: ArrayLike, axis: AxisOptional = None, keepdims: bool = False) -> Union[ndarray, float]
```

Calculate the maximum value of the array, ignoring NaNs.

This function finds the largest value in the array `a`, skipping any NaN values. If an `axis` is provided, the maximum is computed along that axis.

`float64` input is not supported (tracked as xfail), and an all-NaN slice returns `-inf` instead of `NaN` (also tracked as xfail).

**Arguments**
- `a` (ArrayLike): Input data.
- `axis` (int, optional): Axis along which to operate. The native binding accepts a single integer axis; by default the flattened input is reduced.
- `keepdims` (bool, optional): If this is set to True, the axes which are reduced are left in the result as dimensions with size one.

**Returns**
- `ndarray or scalar`: Maximum of `a`.

**See Also**
- [`numpy.nanmax`](https://numpy.org/doc/stable/reference/generated/numpy.nanmax.html)
- [`asnumpy.max`](#asnumpy-max)
- [`asnumpy.amax`](#asnumpy-amax)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1.0, np.nan, 3.0], dtype=np.float32))
>>> ap.nanmax(a)
np.float32(3.0)
```

### asnumpy.nanmin

```python
asnumpy.nanmin(a: ArrayLike, axis: AxisOptional = None, keepdims: bool = False) -> Union[ndarray, float]
```

Calculate the minimum value of the array, ignoring NaNs.

This function finds the smallest value in the array `a`, skipping any NaN values. If an `axis` is provided, the minimum is computed along that axis.

**Arguments**
- `a` (ArrayLike): Input data.
- `axis` (int, optional): Axis along which to operate. The native binding accepts a single integer axis; by default the flattened input is reduced.
- `keepdims` (bool, optional): If this is set to True, the axes which are reduced are left in the result as dimensions with size one.

**Returns**
- `ndarray or scalar`: Minimum of `a`.

**See Also**
- [`numpy.nanmin`](https://numpy.org/doc/stable/reference/generated/numpy.nanmin.html)
- [`asnumpy.min`](#asnumpy-min)
- [`asnumpy.nanmax`](#asnumpy-nanmax)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1.0, np.nan, 3.0], dtype=np.float32))
>>> ap.nanmin(a)
np.float32(1.0)
```

### asnumpy.min

```python
asnumpy.min(a: ArrayLike, axis: AxisOptional = None, keepdims: bool = False) -> Union[ndarray, float]
```

Calculate the minimum value of the array.

This function finds the smallest value in the array `a`. If an `axis` is provided, the minimum is computed along that axis.

The float32 global reduction (`axis=None`) is excluded from the tests because the returned dtype differs from NumPy's.

**Arguments**
- `a` (ArrayLike): Input data.
- `axis` (int, optional): Axis along which to operate. The native binding accepts a single integer axis; by default the flattened input is reduced.
- `keepdims` (bool, optional): If this is set to True, the axes which are reduced are left in the result as dimensions with size one.

**Returns**
- `ndarray or scalar`: Minimum of `a`.

**See Also**
- [`numpy.min`](https://numpy.org/doc/stable/reference/generated/numpy.min.html)
- [`asnumpy.max`](#asnumpy-max)
- [`asnumpy.minimum`](#asnumpy-minimum)
- [`asnumpy.amin`](#asnumpy-amin)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1, 2, 3], dtype=np.int64))
>>> ap.min(a)
np.int64(1)
```

### asnumpy.amin

```python
asnumpy.amin(a: ArrayLike, axis: AxisOptional = None, keepdims: bool = False) -> Union[ndarray, float]
```

Calculate the minimum value of the array.

This function finds the smallest value in the array `a`. It is an alias for `min`.

The int64 global reduction is marked xfail for the `amax`/`amin` entries (it works through `max`/`min`).

**Arguments**
- `a` (ArrayLike): Input data.
- `axis` (int, optional): Axis along which to operate. The native binding accepts a single integer axis; by default the flattened input is reduced.
- `keepdims` (bool, optional): If this is set to True, the axes which are reduced are left in the result as dimensions with size one.

**Returns**
- `ndarray or scalar`: Minimum of `a`.

**See Also**
- [`numpy.amin`](https://numpy.org/doc/stable/reference/generated/numpy.amin.html)
- [`asnumpy.amax`](#asnumpy-amax)
- [`asnumpy.minimum`](#asnumpy-minimum)
- [`asnumpy.min`](#asnumpy-min)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> a = ap.ndarray.from_numpy(np.array([1.0, 2.0, 3.0], dtype=np.float64))
>>> ap.amin(a)
np.float64(1.0)
```

## Floating Point Routines

### asnumpy.signbit

```python
asnumpy.signbit(x: ArrayLike) -> ndarray
```

Check if the sign bit is set for each element.

This function returns True where the sign bit is set (indicating a negative number) and False otherwise.

**Arguments**
- `x` (ArrayLike): The input array.

**Returns**
- `ndarray`: Boolean array with the same shape as `x`.

**See Also**
- [`numpy.signbit`](https://numpy.org/doc/stable/reference/generated/numpy.signbit.html)
- [`asnumpy.sign`](#asnumpy-sign)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.signbit(ap.ndarray.from_numpy(np.array([-2.5, 3.5], dtype=np.float32))).to_numpy()
array([ True, False])
```

### asnumpy.copysign

```python
asnumpy.copysign(x1: ArrayLike, x2: ArrayLike) -> ndarray
```

Change the sign of `x1` to that of `x2` element-wise.

This function returns a value with the magnitude of `x1` and the sign of `x2`.

**Arguments**
- `x1` (ArrayLike): Values to change the sign of.
- `x2` (ArrayLike): The sign of `x2` is copied to `x1`.

**Returns**
- `ndarray`: The values of `x1` with the sign of `x2`.

**See Also**
- [`numpy.copysign`](https://numpy.org/doc/stable/reference/generated/numpy.copysign.html)
- [`asnumpy.sign`](#asnumpy-sign)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.copysign(ap.ndarray.from_numpy(np.array([1.5], dtype=np.float32)), ap.ndarray.from_numpy(np.array([-1.0], dtype=np.float32))).to_numpy()
array([-1.5], dtype=float32)
```

### asnumpy.ldexp

```python
asnumpy.ldexp(x1: ArrayLike, x2: ArrayLike) -> ndarray
```

Calculate `x1 * (2**x2)` element-wise.

This function computes the product of `x1` and 2 raised to the power of `x2`.

**Arguments**
- `x1` (ArrayLike): Array of multipliers.
- `x2` (ArrayLike): Array of exponents.

**Returns**
- `ndarray`: The result of `x1 * 2**x2`.

**See Also**
- [`numpy.ldexp`](https://numpy.org/doc/stable/reference/generated/numpy.ldexp.html)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.ldexp(ap.ndarray.from_numpy(np.array([3.0], dtype=np.float32)), ap.ndarray.from_numpy(np.array([2], dtype=np.int32))).to_numpy()
array([12.], dtype=float32)
```

## Handling Complex Numbers

### asnumpy.real

```python
asnumpy.real(x: ArrayLike) -> ndarray
```

Return the real part of the complex argument.

This function extracts the real component of the elements in `x`. The current native implementation always produces `float32` output, so `complex128` input loses precision.

**Arguments**
- `x` (ArrayLike): Input array.

**Returns**
- `ndarray`: The real part of the complex argument.

**See Also**
- [`numpy.real`](https://numpy.org/doc/stable/reference/generated/numpy.real.html)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.real(ap.ndarray.from_numpy(np.array([1+5j], dtype=np.complex64))).to_numpy()
array([1.], dtype=float32)
```

## Rational Routines

### asnumpy.gcd

```python
asnumpy.gcd(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the greatest common divisor of the inputs.

This function computes the greatest common divisor (GCD) element-wise. Only `int32`/`int64` inputs are supported; `int8`/`int16` and floating-point inputs are not (tracked as known failing cases), and negative-input handling currently differs from NumPy.

**Arguments**
- `x1` (ArrayLike): First input array.
- `x2` (ArrayLike): Second input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The greatest common divisor of the inputs.

**See Also**
- [`numpy.gcd`](https://numpy.org/doc/stable/reference/generated/numpy.gcd.html)
- [`asnumpy.lcm`](#asnumpy-lcm)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.gcd(ap.ndarray.from_numpy(np.array([10], dtype=np.int32)), ap.ndarray.from_numpy(np.array([25], dtype=np.int32))).to_numpy()
array([5], dtype=int32)
```

### asnumpy.lcm

```python
asnumpy.lcm(x1: ArrayLike, x2: ArrayLike, dtype: DTypeLike = None) -> ndarray
```

Calculate the least common multiple of the inputs.

This function computes the least common multiple (LCM) element-wise. Only `int32`/`int64` inputs are supported; `int8`/`int16` and floating-point inputs are not (tracked as known failing cases).

**Arguments**
- `x1` (ArrayLike): First input array.
- `x2` (ArrayLike): Second input array.
- `dtype` (DTypeLike, optional): The desired data type for the output array.

**Returns**
- `ndarray`: The least common multiple of the inputs.

**See Also**
- [`numpy.lcm`](https://numpy.org/doc/stable/reference/generated/numpy.lcm.html)
- [`asnumpy.gcd`](#asnumpy-gcd)

**Examples**
```python
>>> import asnumpy as ap
>>> import numpy as np
>>> ap.lcm(ap.ndarray.from_numpy(np.array([4], dtype=np.int32)), ap.ndarray.from_numpy(np.array([6], dtype=np.int32))).to_numpy()
array([12], dtype=int32)
```
