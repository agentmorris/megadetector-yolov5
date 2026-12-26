# megadetector-yolov5

This is a frozen snapshot of [YOLOv5](https://github.com/ultralytics/yolov5), used to run [MegaDetector](https://github.com/agentmorris/MegaDetector) and [SpeciesNet](https://github.com/google/cameratrapai). It is a fork of version 0.1.1 of the [ultralytics-yolov5](https://pypi.org/project/ultralytics-yolov5/) package (June 2022), with small changes to keep it installable alongside current Python packages. It is not maintained by or affiliated with Ultralytics.

The goal of this package is to *not* change. If you are looking for a general-purpose YOLO package, you want one of the packages maintained by Ultralytics.

## Installation

`pip install megadetector-yolov5`

You probably don't need to do this yourself; this package is installed along with MegaDetector and SpeciesNet.

## Conflicts with other packages

The importable package is called `yolov5`, just like the [ultralytics-yolov5](https://pypi.org/project/ultralytics-yolov5/) and [yolov5](https://pypi.org/project/yolov5/) packages, so all three install to the same folder. Only one of them should be installed in any environment, and pip will not warn you if you have more than one. If you are upgrading an environment that has either of the others, the safest approach is to create a new environment. If you would rather fix an existing environment, remove all of them before installing this one:

```bash
pip uninstall -y yolov5 ultralytics-yolov5 megadetector-yolov5
pip install megadetector-yolov5
```

## Changes from ultralytics-yolov5

See [CHANGES.md](https://github.com/agentmorris/megadetector-yolov5/blob/main/CHANGES.md). The original README is in [README-ultralytics.md](https://github.com/agentmorris/megadetector-yolov5/blob/main/README-ultralytics.md).

## Building

```bash
pip install build twine
python -m build
twine check dist/*
```

Always publish the wheel as well as the source archive, so users don't have to build anything. The version number is in `yolov5/version.py`.

## License

GPL-3.0; see [LICENSE](https://github.com/agentmorris/megadetector-yolov5/blob/main/LICENSE). YOLOv5 is copyright Ultralytics. This snapshot predates the change in the YOLOv5 license from GPL-3.0 to AGPL-3.0; do not copy code into this repo from later versions of YOLOv5.
