# Graph Digitizer

Graph Digitizer is a Julia desktop application for extracting approximate data coordinates from plotted images. It supports image loading, axis calibration, multiple datasets, manual point placement, snapping, and data export.

[Source repository](https://github.com/mrhunsaker/Graph_Digitizer) · [Issue tracker](https://github.com/mrhunsaker/Graph_Digitizer/issues)

## Getting started

Install Julia, instantiate the project environment, and follow the setup guidance in the repository. The application uses GTK for its desktop interface; platform-specific GTK setup may be required.

```sh
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. src/graph_digitizer.jl
```

## User and developer guides

- [Worked digitization example](worked-digitization-example.md) — image preparation, calibration, auto-trace, review, and provenance.
- [Snap workflow](snap_workflow.md)
- [API reference](API_REFERENCE.md)
- [Data transformations](functions_data_transforms.md)
- [Types](types.md)
- [Utilities](utilities.md)
- [Developer guide](developer.md)
- [Smoke tests](smoke_tests.md)

## Accuracy and provenance

Digitized coordinates are estimates from a raster image, not the original data. Calibration, axis scale, image resolution, trace color, and manual corrections all affect the result. Preserve the source image and record calibration details and validation checks with exported data.
