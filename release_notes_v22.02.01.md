# Version 22.02.01 (Mar 24, 2022)

This version would be only available through the PyPI package (https://pypi.org/project/cucim/22.2.1/).

## 🚨 Breaking Changes

## 🐛 Bug Fixes

## 📖 Documentation

## 🚀 New Features

1. Randomization of transforms per image per batch ([#231](https://github.com/rapidsai/cucim/pull/231)) [@shekhardw](https://github.com/shekhardw)

### 1. Randomization of transforms per image per batch

Random Color Jitter transform implemented. [Random Image Flip](https://github.com/rapidsai/cucim/blob/branch-22.04/python/cucim/src/cucim/core/operations/spatial/rotate_and_flip.py#L130), [Random Image Rotate90](https://github.com/rapidsai/cucim/blob/branch-22.04/python/cucim/src/cucim/core/operations/spatial/rotate_and_flip.py#L170) and [Random Zoom](https://github.com/rapidsai/cucim/blob/branch-22.04/python/cucim/src/cucim/core/operations/intensity/zoom.py#L193) transforms are updated to apply transforms per image per batch. Execution of these transforms on per image per batch basis will result in increase in runtime. 

## 🛠️ Improvements
