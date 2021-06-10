# Usage

At the moment the plugin only supports 16-bit grayscale images from 3D localization microscopy experiment. In order to start an analysis run, drag the localization microscopy image stack into ImageJ. Run the LookUpSTORM plugin from the ImageJ menu `Plugins -> LookUpSTORM -> Analyse Experiment`. The first step is to create the lookup table (LUT) for analysis. 

## LUT Generation
During generation, the LUT is populated with template images of a selected PSF model at discrete lateral/axial positions. The PSF model's x- and y-positions are varied over a defined range at defined steps (see [Lateral Range](https://github.com/CURTLab/IJLookUpSTORM/wiki/Usage#lateral-range) and [Lateral Delta](https://github.com/CURTLab/IJLookUpSTORM/wiki/Usage#lateral-delta)). In addition to the variation in x- and y-position, z-positions are also varied over a defined range at a defined steps (see [Axial Range](https://github.com/CURTLab/IJLookUpSTORM/wiki/Usage#axial-range) and [Axial Delta](https://github.com/CURTLab/IJLookUpSTORM/wiki/Usage#axial-delta)), which influences the shape of the PSF model (based on the used model, see [Source](https://github.com/CURTLab/IJLookUpSTORM/wiki/Usage#source)). Each variantion of xyz is used to generate a 4-dimensional (PSF model and their derivatives in xyz) template image within the LUT.

[[images/page1.png]]

### Source
The field `Source` is used to select the LUT generation method/model. Currently supported sources are:
* `Astigmatism`: Generate LUT from a astigmatsim calibration file using 2D elliptical Gaussian model (see [Create Calibration using ThunderSTORM](https://github.com/CURTLab/IJLookUpSTORM/wiki/CreateCalibrationFile))
* `Astigmatism Integrated Gauss`: Generate LUT from a astigmatsim calibration file using 2D elliptical integrated Gaussian model (see [Create Calibration using ThunderSTORM](https://github.com/CURTLab/IJLookUpSTORM/wiki/CreateCalibrationFile))
* `From Binary File`: Load an already created LUT as binary (see [LUT Binary File Format](https://github.com/CURTLab/IJLookUpSTORM/wiki/BinaryFile))

### Window Size:
The window size in pixels describes the size of the to generate LUT template image width and height. This value is also used for fitting (window size around an emitter canidate).

### Lateral Delta:
This value sets the step size at which PSF models are positioned around the center of the window size in both x- and y-direction within a template image. (default is 0.1 pixels)

### Lateral Range:
This value sets the maximum range at which PSF models are positioned around the center of the window size in both x- and y-direction within a template image. (default is 4 pixels)

### Axial Delta:
This value sets the step size at which PSF models are varied in axial direction. (default is 25 nm)

### Axial Range:
This value sets the range at which PSF models are varied in axial direction. (default is 1000 nm)

### FileName:
File path to either the calibration file (YAML file format) or binary LUT file.

### RAM Usage:
This field shows the estimated RAM usage for LUT dependend on lateral/axial range and step size as well as the window size. 

### Generate:
Press this button to start generating the LUT.

## Image Setup

[[images/page2.png]]

## General

[[images/page3.png]]