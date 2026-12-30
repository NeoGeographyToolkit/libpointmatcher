# libpointmatcher for Ames Stereo Pipeline

This is a trimmed fork of libpointmatcher (https://github.com/norlab-ulaval/libpointmatcher),
an Iterative Closest Point (ICP) library by François Pomerleau and Stéphane Magnenat.
It is used by the pc_align tool of the Ames Stereo Pipeline
(https://github.com/NeoGeographyToolkit/StereoPipeline). Only the library is kept.
The examples, unit tests, documentation and packaging of the original are removed.

Changes relative to the original include:

- Additions used by pc_align, such as initRefTree and setParams in ICP.cpp.
- Point-to-plane uses the normals already in the reference cloud, if present.
- The point-to-point minimizers use all outlier weights (a fix from the original).
- No YAML or VTK code.

## Build

Dependencies: Eigen 3, Boost, libnabo (https://github.com/NeoGeographyToolkit/libnabo),
and OpenMP.

```
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install -DCMAKE_PREFIX_PATH=/path/to/deps
make -j8 install
```

## License

BSD-3-Clause, see LICENSE.
