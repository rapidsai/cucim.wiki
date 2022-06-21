# Version 22.06.00 (June 08, 2022)

The 22.06.00 release adds a new function `cucim.skimage.segmentation.clear_border` that [can be used to remove any labels touching the image/volume border](https://scikit-image.org/docs/stable/auto_examples/segmentation/plot_label.html#sphx-glr-auto-examples-segmentation-plot-label-py). There are also new functions for stain extraction and normalization of digital pathology slides stained with hematoxyling and eosin: `cucim.core.operations.color.stain_extraction_pca` and `cucim.core.operations.color.normalize_colors_pca`.

Aside from this, there are also a number of performance improvements. Specifically, edge detection with `cucim.skimage.feature.canny` should be 3-4x faster than previously. Binary and grayscale morphological operations can now be performed much faster for large footprint sizes. To take advantage of this, set the `decomposition` kwarg of the footprint-generation functions to `'series'`, `'separable'` or `'crosses'`, as available. This provides a sequence of small footprints (structuring elements) that can be passed to the `footprint` argument of any morphology function, enabling identical output in a much shorter run time. The specific functions in `cucim.skimage.morphology` that support this new feature are `square`, `rectangle`, `diamond`, `disk`, `ellipse`, `octagon`, `cube`, `ball` and `octahedron`. 

One backward incompatible change was made to the dtype used when casting 8 and 16-bit signed and unsigned integer data types to floating point. Specifically when functions convert these types to floating point, 32-bit precision will now be used. Previously these were promoted to 64-bit floating point as in upstream scikit-image. This change was made to improve performance and reduce memory consumption.

Although not new to this release, we would like to encourage users to [set the CUPY_ACCELERATORS environment variable to "cub,cutensor"](https://docs.cupy.dev/en/stable/reference/environment.html#envvar-CUPY_ACCELERATORS). This improves the performance of many functions involving histograms (e.g. `cucim.skimage.filters.threshold_otsu`) or reduction operations (e.g. `cucim.skimage.transform.integral_image`). 

Additional details of the changes in this release are given below.

## 🚨 Breaking Changes

- Promote small integer types to single rather than double precision ([#278](https://github.com/rapidsai/cucim/pull/278)) [@grlee77](https://github.com/grlee77)

## 🐛 Bug Fixes

- Populate correct channel names for RGBA image ([#294](https://github.com/rapidsai/cucim/pull/294)) [@gigony](https://github.com/gigony)
- Merge branch-22.04 into branch-22.06 ([#258](https://github.com/rapidsai/cucim/pull/258)) [@jakirkham](https://github.com/jakirkham)
- Fix: return object-typed properties as NumPy arrays in `skimage.measure.regionprops_table` ([#272](https://github.com/rapidsai/cucim/pull/272)) [@alxndrkalinin](https://github.com/alxndrkalinin)

## 🚀 New Features

1. add missing `cucim.skimage.segmentation.clear_border` function ([#267](https://github.com/rapidsai/cucim/pull/267)) [@grlee77](https://github.com/grlee77)
2. add `cucim.core.operations.color.stain_extraction_pca` and `cucim.core.operations.color.normalize_colors_pca` for digital pathology H&E stain extraction and normalization ([#273](https://github.com/rapidsai/cucim/pull/273)) [@grlee77](https://github.com/grlee77), [@drbeh](https://github.com/drbeh)

## 🛠️ Improvements

- Update to use DLPack v0.6 ([#295](https://github.com/rapidsai/cucim/pull/295)) [@gigony](https://github.com/gigony)
- Remove plugin-related messages temporarily ([#291](https://github.com/rapidsai/cucim/pull/291)) [@gigony](https://github.com/gigony)
- Simplify recipes ([#286](https://github.com/rapidsai/cucim/pull/286)) [@Ethyling](https://github.com/Ethyling)
- Use cupy.fuse to improve efficiency hessian_matrix_eigvals ([#280](https://github.com/rapidsai/cucim/pull/280)) [@grlee77](https://github.com/grlee77)
- Promote small integer types to single rather than double precision ([#278](https://github.com/rapidsai/cucim/pull/278)) [@grlee77](https://github.com/grlee77)
- improve efficiency of histogram-based thresholding functions ([#276](https://github.com/rapidsai/cucim/pull/276)) [@grlee77](https://github.com/grlee77)
- Remove unused dependencies in GPU tests job ([#268](https://github.com/rapidsai/cucim/pull/268)) [@Ethyling](https://github.com/Ethyling)
- Enable footprint decomposition for morphology ([#274](https://github.com/rapidsai/cucim/pull/274)) [@grlee77](https://github.com/grlee77)
- Use conda compilers ([#232](https://github.com/rapidsai/cucim/pull/232)) [@Ethyling](https://github.com/Ethyling)
- Build packages using mambabuild ([#216](https://github.com/rapidsai/cucim/pull/216)) [@Ethyling](https://github.com/Ethyling)

## 📖 Documentation

- update outdated links to example data ([#289](https://github.com/rapidsai/cucim/pull/289)) [@grlee77](https://github.com/grlee77)
- Add missing API docs ([#275](https://github.com/rapidsai/cucim/pull/275)) [@grlee77](https://github.com/grlee77)

## New Contributors
* Alexandr Kalinin (@alxndrkalinin) made their first contribution in https://github.com/rapidsai/cucim/pull/272
* Behrooz Hashemian (@drbeh) made their first contribution in https://github.com/rapidsai/cucim/pull/273
