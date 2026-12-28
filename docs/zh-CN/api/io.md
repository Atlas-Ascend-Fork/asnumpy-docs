# 输入输出操作

## asnumpy.save

```python
asnumpy.save(file, arr, allow_pickle=False)
```

使用 NumPy 的二进制文件规范将数组数据持久化到磁盘。

此函数将数组数据从设备（NPU）传输到主机（CPU）并将其写入二进制文件。

**参数**
- `file` (str 或类文件对象): 保存数据的文件路径或文件对象。
- `arr` (asnumpy.ndarray 或 numpy.ndarray): 要保存的数组。`asnumpy.ndarray` 对象在保存前会自动转换为 numpy 数组。
- `allow_pickle` (bool, 默认 False): 是否允许使用 pickle 保存对象数组。

**参见**
- [`numpy.save`](https://numpy.org/doc/stable/reference/generated/numpy.save.html)

**示例**
```python
>>> import asnumpy as ap
>>> x = ap.ones(10, dtype=ap.float32)
>>> ap.save('output.npy', x)
```

## asnumpy.savez

```python
asnumpy.savez(file, *args, **kwargs)
```

将多个数组存储到单个未压缩的存档文件中。

位置参数使用自动生成的名称保存：arr_0, arr_1, ...
关键字参数使用指定的名称保存。

**参数**
- `file` (str 或类文件对象): 保存数据的文件路径或文件对象。
- `*args` (array): 使用自动生成键（arr_0, arr_1, ...）保存的数组。
- `**kwargs` (array): 使用显式命名键保存的数组。

**参见**
- [`numpy.savez`](https://numpy.org/doc/stable/reference/generated/numpy.savez.html)
- [`asnumpy.save`](#asnumpy-save): 保存单个数组。
- [`asnumpy.savez_compressed`](#asnumpy-savez-compressed): 压缩保存。

**示例**
```python
>>> import asnumpy as ap
>>> x = ap.ones(5, dtype=ap.float32)
>>> y = ap.ones(5, dtype=ap.float32)
>>> ap.savez('data.npz', x, y)  # 保存为 arr_0, arr_1
>>> ap.savez('data.npz', a=x, b=y)  # 保存为 a, b
```

## asnumpy.savez_compressed

```python
asnumpy.savez_compressed(file, *args, **kwargs)
```

将多个数组存储到单个压缩存档文件中。

位置参数使用自动生成的名称保存：arr_0, arr_1, ...
关键字参数使用指定的名称保存。

**参数**
- `file` (str 或类文件对象): 保存数据的文件路径或文件对象。
- `*args` (array): 使用自动生成键（arr_0, arr_1, ...）保存的数组。
- `**kwargs` (array): 使用显式命名键保存的数组。

**参见**
- [`asnumpy.savez`](#asnumpy-savez): 不压缩保存。
- [`numpy.savez_compressed`](https://numpy.org/doc/stable/reference/generated/numpy.savez_compressed.html)

**示例**
```python
>>> import asnumpy as ap
>>> x = ap.ones(100, dtype=ap.float32)
>>> y = ap.ones(100, dtype=ap.float32)
>>> ap.savez_compressed('compressed.npz', a=x, b=y)
```

## asnumpy.load

```python
asnumpy.load(file, mmap_mode=None, allow_pickle=False, **kwargs)
```

从先前保存的二进制文件读取数组数据。

对于 `.npy` 文件，返回设备上的数组（核心 `ndarray` 类的实例）。
对于 `.npz` 文件，返回类似字典的延迟加载容器。

**参数**
- `file` (str 或类文件对象): 加载的文件路径。
- `mmap_mode` ({None, 'r+', 'r', 'w+', 'c'}, 可选): 内存映射模式。如果不为 None，文件在主机端进行内存映射。注意内存映射操作在主机内存上，而非设备内存。
- `allow_pickle` (bool, 默认 False): 传给 `numpy.load`，控制主机端的 pickle 读取。对象数组无法复制到设备，即使设置了 `allow_pickle=True`。`.npy` 在加载时受此限制，`.npz` 在访问各个数组时受此限制。参见[支持的数据类型](dtype.md)。
- `**kwargs`: 传递给 numpy.load 的额外关键字参数。

**返回值**
- `asnumpy._core.ndarray`: 加载 `.npy` 文件时，返回设备上的数组。它是绑定的核心 `ndarray` 类实例（不是公开的 `asnumpy.ndarray` 子类）；可用 `to_numpy()` 复制到主机。
- `_AsnpNpz`: 加载 `.npz` 文件时，返回类似字典的容器，在访问时延迟加载数组到设备；容器返回的每个值同样是核心 `ndarray`。

**参见**
- [`numpy.load`](https://numpy.org/doc/stable/reference/generated/numpy.load.html)
- [`asnumpy.save`](#asnumpy-save): 保存单个数组。

**示例**

从 .npy 文件加载单个数组：
```python
>>> import asnumpy as ap
>>> x = ap.load('output.npy')
>>> type(x)
<class 'asnumpy._core.ndarray'>
```

从 .npz 文件加载多个数组：
```python
>>> import asnumpy as ap
>>> with ap.load('data.npz') as data:
...     a = data['a']
...     b = data['b']
>>> type(a)
<class 'asnumpy._core.ndarray'>
```
