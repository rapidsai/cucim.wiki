# Version 21.06.00 (June 8, 2021)

## What's new?

1. Change version scheme from SemVer to CalVer ([#32](https://github.com/rapidsai/cucim/pull/32))
2. Implement cache mechanism ([#48](https://github.com/rapidsai/cucim/pull/48))
3. Support `__cuda_array_interface__` ([#48](https://github.com/rapidsai/cucim/pull/48))

### Cache Mechanism

cuCIM now supports the cache mechanism for the unaligned use case.

![image](https://user-images.githubusercontent.com/1928522/118344737-c07ea300-b4e4-11eb-9c95-15c2e5022274.png)
![image](https://user-images.githubusercontent.com/1928522/120849176-92601200-c52a-11eb-9c38-92e55c3d413a.png)

Please check [this notebook](https://nbviewer.jupyter.org/github/gigony/cucim/blob/v21.06.00/notebooks/Using_Cache.ipynb) to see how to use the feature.

### Support `__cuda_array_interface__`

In addition to the [`__array_interface__`](https://numpy.org/doc/stable/reference/arrays.interface.html), cuCIM now supports [`__cuda_array_interface__` protocol](https://numba.readthedocs.io/en/stable/cuda/cuda_array_interface.html).

Please check [this notebook](https://nbviewer.jupyter.org/github/gigony/cucim/blob/v21.06.00/notebooks/Basic_Usage.ipynb#__cuda_array_interface__-support) to see how to use the feature.

## Fixes

- Check compression method used in the image for SVS format ([#19](https://github.com/rapidsai/cucim/pull/19))
- Avoid use of deprecated cp.float, cp.int, cp.bool ([#29](https://github.com/rapidsai/cucim/pull/29))
- Fix a memory leak in Deflate decoder ([#48](https://github.com/rapidsai/cucim/pull/48))

## Improvements

- Use CuPy 9 ([#20](https://github.com/rapidsai/cucim/pull/20))
  - CuPy 9 is officially released so you don't need to install the release candidate (e.g., 9.0.0b3) anymore.