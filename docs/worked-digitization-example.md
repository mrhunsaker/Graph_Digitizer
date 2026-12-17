# Worked digitization example

This guide walks through a reproducible digitization workflow using the repository's `examples/demo_autotrace.jl` script and the interactive application. The example script is a demonstration helper; it is not a substitute for checking the extracted points against the original graph.

## 1. Prepare the source graph

Use a clear, high-resolution image with visible axis lines, legible tick labels, and a trace color that contrasts with the background. Crop unnecessary margins, but retain enough of the axes and tick marks to identify the plotting rectangle.

Before tracing, record:

- the source publication or file and retrieval date;
- the graph panel being digitized;
- the X and Y axis labels and units;
- the numeric minimum and maximum on each axis;
- whether either axis is logarithmic;
- the plotted series and its visual encoding.

Do not infer missing axis values from the trace itself.

## 2. Set up the Julia project

From the repository root, instantiate the project environment:

```sh
julia --project=. -e 'using Pkg; Pkg.instantiate()'
```

Use the Julia dependencies declared in `Project.toml`. The example loads the image with FileIO/ImageIO and uses the headless coordinate-transform core in `src/graph_digitizer_core.jl`.

## 3. Run the automated-trace demonstration

The checked-in script accepts an image path followed by optional axis bounds, a trace color, and a title. The documented invocation pattern is:

```sh
julia --project=. examples/demo_autotrace.jl path/to/plot.png 0 10 0 100 "#E69F00" "Demo Plot"
```

The four numeric values are interpreted as `xmin xmax ymin ymax`. Replace them with the actual axis endpoints from the source graph. The color is a hex RGB value and should match the plotted series. Quote the color and title so the shell passes each as one argument.

If axis bounds are omitted or cannot be parsed, the script falls back to pixel-based ranges. Those coordinates are useful for demonstrating the scan but are not meaningful scientific units. Do not report them as the graph's original X/Y measurements.

The script maps the image extents to the supplied data extents using a simple linear calibration. This assumes the plot fills the image and that the axes are linear. For publication-quality work, use the GUI calibration workflow and anchor the actual axis locations rather than assuming the image boundaries coincide with the plotting area.

## 4. Review and correct the trace

Automated color scanning can include gridlines, antialiasing, labels, markers, or background pixels that resemble the target series. Inspect the extracted points against the source image.

Check especially:

- the first and last visible data points;
- steep slopes, crossings, and closely spaced series;
- marker centers versus connecting lines;
- gaps or occlusions;
- points near axes, legends, and annotations;
- whether the trace has been assigned to the intended dataset.

Use manual point placement or correction tools where the automatic scan is incomplete or ambiguous. Keep separate series in separate datasets and use distinct, recorded colors.

## 5. Validate calibration

Calibration errors propagate to every extracted coordinate. Confirm several known tick locations across the full X and Y ranges, not just one point near the origin.

For linear axes, check that equal pixel distances correspond to equal data increments. For logarithmic axes, confirm the appropriate log-axis setting and validate at multiple decades; a linear pixel-to-value mapping is incorrect for a logarithmic scale.

Remember that image coordinates usually increase downward vertically, while graph Y values increase upward. Confirm that the digitized series has the correct vertical orientation.

## 6. Export and preserve provenance

The demo script writes machine-readable outputs as described in its source. Preserve the generated CSV/JSON files with the source image, calibration bounds, series color, and a note describing any manual corrections. Inspect the exported values before importing them into another analysis tool.

A useful provenance record includes:

| Item | Record |
|---|---|
| Source image | File name, publication citation, retrieval date |
| Panel | Figure and panel identifier |
| Axes | Labels, units, bounds, linear/log status |
| Calibration | Anchor locations and numeric values |
| Series | Legend label and trace color |
| Extraction | Automatic/manual method and software revision |
| Quality review | Tick checks, excluded artifacts, corrections |

## Limitations

Digitized points are estimates reconstructed from a raster image. They are not the original observations and inherit uncertainty from image resolution, line thickness, calibration, occlusion, and manual placement. Report them as digitized estimates, retain the source figure, and avoid implying more precision than the graphic supports.
