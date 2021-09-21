# Version 21.08.02 (September 20, 2021)

## 💡 What's New?

### Add high-performance transforms for Digital Pathology ([#100](https://github.com/rapidsai/cucim/pull/100))

We have implemented the following methods in this release.

- `cucim.core.operations.color` module
  - color_jitter
- `cucim.core.operations.intensity` module
  - rand_zoom
  - scale_intensity_range
  - zoom
- `cucim.core.operations.spatial` module
  - image_flip
  - image_rotate_90
  - rand_image_flip
  - rand_image_rotate_90

The above methods are exposed to MONAI (CuCIM Transforms [#2932](https://github.com/Project-MONAI/MONAI/pull/2932)) through `cucim.core.operations.expose.transform` module

- color_jitter
- image_flip
- image_rotate_90
- scale_intensity_range
- zoom
- rand_zoom
- rand_image_flip
- rand_image_rotate_90


## 🐛 Bug Fixes

## 📖 Documentation

## 🚀 New Features

- Add transforms for Digital Pathology ([#100](https://github.com/rapidsai/cucim/pull/100)) [@shekhardw](https://github.com/shekhardw)

## 🛠️ Improvements
