# Changes

This package is a modified version of [ultralytics-yolov5](https://pypi.org/project/ultralytics-yolov5/) 0.1.1, which was published by Ultralytics under the GPL-3.0 license. All changes from that package are listed here.

## 0.1.3 (2026-12-25)

This version only includes the dependencies needed for inference. Other parts of the package (training, validation, export, some plotting functions) are still here, but they are not supported, and may fail unless you install other packages yourself.

Packaging:

- Removed the requirements for `fire`, `ipython`, `psutil`, `seaborn`, `tensorboard`, and `thop`.
- Removed the `yolov5` command-line tool, and `yolov5/__main__.py`.
- The version number is now specified in `pyproject.toml`; removed `yolov5/version.py`.

Code:

- `yolov5/__init__.py`: importing the package no longer imports the training, validation, detection, export, and benchmarking modules (these can still be imported explicitly, e.g. `import yolov5.val`). This also makes the package faster to import.
- `yolov5/utils/plots.py`: `seaborn` is now only imported by the function that uses it.

## 0.1.2 (2026-12-25)

Packaging:

- Renamed the package from `ultralytics-yolov5` to `megadetector-yolov5`. The import name is still `yolov5`.
- Removed the `protobuf<=3.20.1` requirement, which conflicts with every version of `onnx` after 1.12.0.
- Added a requirement for `packaging`, which replaces `pkg_resources`.
- The build no longer downloads a README from GitHub.
- Corrected the license metadata from Apache to GPL-3.0, to match the license file and the source headers.
- The minimum Python version is now 3.9.
- Replaced `setup.py`, `setup.cfg`, `requirements.txt`, and `dev-requirements.txt` with `pyproject.toml`. The `dev` extra is gone.
- Renamed the original README to `README-ultralytics.md`.

Code:

- `yolov5/utils/general.py`, `yolov5/utils/loggers/__init__.py`: replaced `pkg_resources`, which was removed in setuptools 82, with `packaging` and `importlib.metadata`. One small difference: `check_requirements()` used to also check the dependencies of each package it was asked about, now it only checks the package itself.
- `yolov5/utils/general.py`, `yolov5/utils/dataloaders.py`, `yolov5/models/common.py`: replaced `np.int` and `np.float`, which were removed in NumPy 1.24, with `int` and `float`. These were aliases, so behavior is the same.
- `yolov5/version.py`: changed the version number, and simplified the file so the version can be read without importing the package.
