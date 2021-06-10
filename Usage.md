# Usage

At the moment the plugin only supports 16 bit grayscale images from 3D localization microscopy experiment. In order to start an analysis run drag the localization microscopy image stack into ImageJ. Run the LookUpSTORM plugin from the ImageJ menu `Plugins -> LookUpSTORM -> Analyse Experiment`. The first step is to create the lookup table (LUT) for analysis.

## LUT Generation
[[images/page1.png]]

### Source
In the combo box `Source` the LUT generation method/model is selected. Currently supported sources are:
* `Astigmatism`: Generate LUT from a astigmatsim calibration file using 2D elliptical Gaussian model (see [Create Calibration using ThunderSTORM](https://github.com/CURTLab/IJLookUpSTORM/wiki/CreateCalibrationFile))
* `Astigmatism Integrated Gauss`: Generate LUT from a astigmatsim calibration file using 2D elliptical integrated Gaussian model (see [Create Calibration using ThunderSTORM](https://github.com/CURTLab/IJLookUpSTORM/wiki/CreateCalibrationFile))
* `From Binary File`: Load an already created LUT as binary (see [LUT Binary File Format](https://github.com/CURTLab/IJLookUpSTORM/wiki/BinaryFile))