# Version 21.10.01 (Nov 04, 2021)

This version would be only available through the PyPI package (https://pypi.org/project/cucim/21.10.1/).

## 🚀 New Features

1. Support Aperio SVS with CPU LZW and jpeg2k decoder ([#141](https://github.com/rapidsai/cucim/pull/141)) [@gigony](https://github.com/gigony)

### Support Aperio SVS (.svs)

cuCIM now supports Aperio SVS format with help of [OpenJpeg](https://www.openjpeg.org/) for decoding jpeg2k-compressed data.

Please check [this notebook](https://nbviewer.org/github/gigony/cucim/blob/supporting_svs_notebook/notebooks/Supporting_Aperio_SVS_Format.ipynb) to see how to use the feature.
