# Graph Digitizer

Graph Digitizer is a Julia/Gtk desktop tool for extracting numerical data from raster images of graphs. It supports manual point placement, axis calibration, color-based curve tracing, precision magnification, multiple datasets, and export to JSON or CSV.

[Source repository](https://github.com/mrhunsaker/Graph_Digitizer) · [Detailed README](https://github.com/mrhunsaker/Graph_Digitizer/blob/main/README.md)

## Installation

Requirements include Julia 1.6 or newer and a working GTK runtime. The repository pins Julia package dependencies in `Project.toml` and `Manifest.toml`.

From the repository root:

```bash
julia --project=@. -e 'using Pkg; Pkg.instantiate()'
julia --project=@. src/graph_digitizer.jl
```

Keep the launching terminal open while using the application so diagnostic messages remain available.

## Digitizing a graph

1. **Load an image.** Use the Load Image control to open a PNG or JPEG graph.
2. **Record calibration anchors.** Select Calibrate Clicks and click the graph in this order: x-axis minimum, x-axis maximum, y-axis minimum, y-axis maximum.
3. **Enter axis values.** Fill in X min, X max, Y min, and Y max, then apply calibration. Enable the X log or Y log option when that axis is logarithmic (base 10).
4. **Create a dataset.** Select the dataset to edit and set its name and color as appropriate.
5. **Place points.** Left-click to add a point. Select and drag an existing point to move it. Use right-click, Delete/Backspace, or the delete control to remove a selected point.
6. **Refine placement.** Alt+Z toggles a circular precision magnifier around the last pointer location. With the canvas focused, move the pointer and click to place a point at the magnifier center.
7. **Optionally auto-trace.** With an image loaded and calibration applied, select the target dataset and run Auto Trace. The algorithm scans image columns and selects pixels whose RGB color is closest to the dataset color; the active dataset's points are replaced by the trace result.
8. **Export.** Save JSON for metadata plus datasets, or CSV with one row per dataset point.

## Export formats

JSON includes graph metadata (title, axis labels and ranges, logarithmic-axis flags) and named, colored datasets containing coordinate pairs. CSV uses the columns `dataset`, `x`, and `y`.

If the native save dialog is unavailable in a particular Gtk environment, the application may fall back to a generated filename in Downloads or the system temporary directory. Check the status label for the actual saved path.

## Accuracy considerations

Calibration anchors determine the mapping between pixel coordinates and data coordinates. Select anchors carefully at the axis boundaries, and verify the direction and scale of each axis before collecting points. For logarithmic axes, enter the actual numeric axis limits and enable the corresponding log option. Auto-trace is color matching, not semantic curve recognition; overlapping curves, grid lines, anti-aliasing, and similar colors can affect the result. Inspect and correct the extracted points before analysis.

## Keyboard shortcuts

- Save JSON: Ctrl+S (Primary+S).
- Save CSV: Ctrl+Shift+S.
- Toggle precision magnifier: Alt+Z.
- Delete selected point: Delete or Backspace.
- Exit: Ctrl+Q.

See the repository README and [Snap X workflow](snap_workflow.md) for additional interface details.

## Technical documentation

- [API reference](API_REFERENCE.md)
- [Developer guide](developer.md)
- [Data transforms and drawing helpers](functions_data_transforms.md)
- [Data types](types.md)
- [Utilities](utilities.md)
- [Smoke tests](smoke_tests.md)
