# Create Calibration using ThunderSTORM

In order to analyse asigmatism 3D localization microscopy experiment a calibration for the shape change of the PSF depending on the axial positions is needed. LookUpSTORM only supports the fitting of single emitter signals by using a lookup table. However, for a calibration fitting methods with free parameters (for the covariance) is needed. Therefore, LookUpSTORM supports the usage of calibation files (YAML) created from [ThunderSTORM](https://github.com/zitmen/thunderstorm). In order to run the calibration, download and install the ThunderSTORM plugin and in the ImageJ menu select `Plugins -> ThunderSTORM -> 3D calibration -> Cylindrical lens calibration`.

## Example
Below an example of creating a calibration file using ThunderSTORM from beads (using the SMLMS challange [dataset](http://bigwww.epfl.ch/smlm/challenge2016/datasets/Beads/Data/data.html)) can be seen.

[[images/Settings_ThunderSTORM_Challange.PNG]]