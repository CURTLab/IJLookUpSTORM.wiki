# LUT Binary File Format
The binary lookup table file format consists of two parts: a header and the LUT data. The header contains all the information nessessary to describe the contents of the LUT data. All data has to be little endian.

```cpp
struct HeaderLUT {
    char id[8];
    uint64 dataSize;
    uint64 indices;
    uint64 windowSize;
    float64 dLat;
    float64 dAx;
    float64 rangeLat;
    float64 rangeAx;
}
```

The id has to be `LUTDSMLM`.

The LUT data is a array of double (float64) where the data for each LUT template image is ordered the the following way:
* Template image: |PSF0|dPSF0dx|dPSF0dy|dPSF0dz|PSF1|dPSF1dx|dPSF1dy|dPSF1dz| ... |PSFn|dPSFndx|dPSFndy|dPSFndz| where n is windowSize*windowSize
* Indices is the number of lookup table template images. Each image is order by their xyz value during generation. |Tx0y0z0|Tx0y0z1|...|Tx0y1z0|Tx0y1z1|...|Tx0y2z0|Tx0y2z1|...|Tx1y0z0|Tx1y0z1|...
