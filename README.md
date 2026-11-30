# Efficient structure-preserving SAR-to-optical image translation via flow matching

This repository documents the dataset splits used in a manuscript currently under review. The complete implementation and model checkpoints are planned for public release after acceptance.

## Dataset split manifests

The manifests contain file references and split assignments of the sub-datasets.

Download the [SEN1-2 manifest](data/sen12.json) and [DDHRNet manifest](data/ddhrnet.json).

| Manifest | Paired images | Train | Validation | Test | Modalities |
| --- | ---: | ---: | ---: | ---: | --- |
| [SEN1-2](https://isprs-annals.copernicus.org/articles/IV-1/141/2018/isprs-annals-IV-1-141-2018.html) | 8,000 | 6,400 | 800 | 800 | SAR: `Sentinel-1`, optical: `Sentinel-2`  |
| [DDHRNet](https://www.sciencedirect.com/science/article/pii/S156984322200098X) | 7,831 | 6,265 | 783 | 783 | SAR: `GF3`, optical: `GF2`  |
