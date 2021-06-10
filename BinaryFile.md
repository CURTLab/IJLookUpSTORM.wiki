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
