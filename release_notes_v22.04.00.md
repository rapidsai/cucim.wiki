# Version 22.04.00 (Apr 02, 2022)

This version would be available through both Conda (https://anaconda.org/rapidsai/cucim) and PyPI package (https://pypi.org/project/cucim/22.04.00/).

cuCIM's GPUDirectStorage (GDS) API was introduced at GTC 2022 Spring "[Accelerating Storage IO to GPUs with Magnum IO [S41347]](https://events.rainfocus.com/widget/nvidia/gtcspring2022/sessioncatalog/session/1634960000577001Etxp)" session on March 24.

cuCIM's GDS API examples are available at <https://github.com/NVIDIA/MagnumIO/tree/main/gds/readers/cucim-gds>.

<a href="https://user-images.githubusercontent.com/1928522/160081926-04e0d485-0cdf-460a-9231-2ab50a53c9b1.png"><img src="https://user-images.githubusercontent.com/1928522/160081926-04e0d485-0cdf-460a-9231-2ab50a53c9b1.png" width="400" ></a> <a href="https://user-images.githubusercontent.com/1928522/160082017-09763d09-8879-4cdd-8e9b-e88b675c4bb8.png"><img src="https://user-images.githubusercontent.com/1928522/160082017-09763d09-8879-4cdd-8e9b-e88b675c4bb8.png" width="400" ></a>

In the below sections, ✨ means that the item is a new change in cuCIM's PyPI package, compared with the previous release (v22.02.01).

## 🚨 Breaking Changes

- Apply fixes to skimage.transform scheduled for scikit-image 0.19.2 ([#208](https://github.com/rapidsai/cucim/pull/208)) [@grlee77](https://github.com/grlee77)

## 🐛 Bug Fixes

- ✨ Fix ImportError from vendored code ([#252](https://github.com/rapidsai/cucim/pull/252)) [@grlee77](https://github.com/grlee77)
- ✨ Fix wrong dimension in metadata ([#248](https://github.com/rapidsai/cucim/pull/248)) [@gigony](https://github.com/gigony)
- Handle file descriptor ownership and update documents for GDS ([#234](https://github.com/rapidsai/cucim/pull/234)) [@gigony](https://github.com/gigony)
- Check nullptr of handler in CuFileDriver::close() ([#229](https://github.com/rapidsai/cucim/pull/229)) [@gigony](https://github.com/gigony)
- Fix docs builds ([#218](https://github.com/rapidsai/cucim/pull/218)) [@ajschmidt8](https://github.com/ajschmidt8)
- Apply fixes to skimage.transform scheduled for scikit-image 0.19.2 ([#208](https://github.com/rapidsai/cucim/pull/208)) [@grlee77](https://github.com/grlee77)

## 🚀 New Features

1. Randomization of transforms per image per batch ([#231](https://github.com/rapidsai/cucim/pull/231)) [@shekhardw](https://github.com/shekhardw)

2. Expose data type of CuImage object for interoperability with NumPy ([#246](https://github.com/rapidsai/cucim/pull/246)) [@gigony](https://github.com/gigony)

### 1. Randomization of transforms per image per batch

Random Color Jitter transform implemented. [Random Image Flip](https://github.com/rapidsai/cucim/blob/branch-22.04/python/cucim/src/cucim/core/operations/spatial/rotate_and_flip.py#L130), [Random Image Rotate90](https://github.com/rapidsai/cucim/blob/branch-22.04/python/cucim/src/cucim/core/operations/spatial/rotate_and_flip.py#L170) and [Random Zoom](https://github.com/rapidsai/cucim/blob/branch-22.04/python/cucim/src/cucim/core/operations/intensity/zoom.py#L193) transforms are updated to apply transforms per image per batch. Execution of these transforms on per image per batch basis may result in increase in runtime. 

### 2. Expose data type of CuImage object for interoperability with NumPy

- `CuImage` object exposes `typestr` property.
- `DLDataType` and `DLDataTypeCode` type is available under `cucim.clara`.

Prior to this change, it was not easy to convert CuImage's `dtype` (DLDataType) to NumPy's `dtype` and had to use the below workaround.

```python
>>> from cucim import CuImage
>>> a = CuImage("notebooks/input/image.tif")
>>> b = a.read_region((0,0), (10,10))
>>> import numpy as np
>>> np.dtype(b.__array_interface__["typestr"]) # b would expose `__cuda_array_interface__` if memory is in GPU.
dtype('uint8')
```

With this change, we can convert the data type of CuImage to NumPy's `dtype` easily, and also can access cuCIM's DLDataType.

```python
>>> from cucim import CuImage
>>> a = CuImage("notebooks/input/image.tif")
>>> b = a.read_region((0,0), (10,10))
>>> import numpy as np
>>> b.typestr
'|u1'
>>> np.dtype(b.typestr) == np.uint8
True
>>> from cucim.clara import DLDataType, DLDataTypeCode
>>> b.dtype == DLDataType(DLDataTypeCode.DLUInt, 8, 1)
True
```

## 🛠️ Improvements

- Remove verbose plugin messages temporarily (only available in the PyPI package)
  - Address [#109](https://github.com/rapidsai/cucim/issues/109) ([BUG] - Info messages appearing as warnings in Jupyter notebooks)
  - Will support log level configuration later with the official PR.
- Temporarily disable new `ops-bot` functionality ([#239](https://github.com/rapidsai/cucim/pull/239)) [@ajschmidt8](https://github.com/ajschmidt8)
- Add `.github/ops-bot.yaml` config file ([#236](https://github.com/rapidsai/cucim/pull/236)) [@ajschmidt8](https://github.com/ajschmidt8)

## 📖 Documentation

- Update PyPI cuCIM v22.02.01 CHANGELOG.md ([#249](https://github.com/rapidsai/cucim/pull/249)) [@gigony](https://github.com/gigony)
- Update GTC 2021 Spring video links ([#227](https://github.com/rapidsai/cucim/pull/227)) [@gigony](https://github.com/gigony)
- Update documents for v22.02.00 ([#226](https://github.com/rapidsai/cucim/pull/226)) [@gigony](https://github.com/gigony)
- Merge branch-22.02 into branch-22.04 ([#220](https://github.com/rapidsai/cucim/pull/220)) [@jakirkham](https://github.com/jakirkham)
