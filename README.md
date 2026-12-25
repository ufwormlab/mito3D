# Mito 3D

Segment and measure mitochondria in 3D from Nikon `.nd2` z-stacks, in your web browser. Nothing to install, and images are never uploaded: all processing happens on your own computer.

**Open the app: https://ufwormlab.github.io/mito3D/**

## How to use

1. Drop one or more `.nd2` files onto the page. Regions to analyze are proposed automatically.
2. Correct the regions if needed: **Paint**, **Erase**, or **Draw new region**. Give the same part of the tissue the same name in every file.
3. Click **Analyze all**.
4. Step through z with **Single slice** and check the outlines (blue = round, orange = elongated).
5. Save the summary and per-object tables as CSV. Results are lost when the page is closed; edited regions are remembered by your browser.

To use it offline, download `index.html` and open it in a browser.

## Requirements

- A current desktop browser (developed in a Chromium-based browser)
- 16-bit `.nd2` files in the current (chunk-map) format, uncompressed or losslessly compressed. Older JPEG 2000 `.nd2` files and lossy compression are not supported.
- For time series, only the first time point is used. Only uncompressed, single-channel z-stacks have been tested with real files.

## Method

Designed for outer-membrane labels such as TOMM-70::GFP, where round mitochondria look like hollow rings.

1. Light smoothing and sliding-paraboloid background subtraction in each slice
2. Local threshold (a fraction of the neighbourhood peak), with a per-region lower limit from Otsu's method
3. Filling of small ring lumens
4. In-plane separation of touching mitochondria by a distance-map watershed
5. One-to-one linking of slices by best overlap, then cutting where the signal dips along z

Length, width and round/elongated (length/width of 2 or more) are measured in the xy plane.

## Limitations

- **Accuracy has not been validated against manual annotation.** Check the outlines on your own data.
- Total volume depends strongly on the threshold (about ±25% for thresholds of 0.35 to 0.55 in our test files), and blur along z inflates absolute volumes. Counts are much more stable.
- In dense areas several mitochondria can be merged into one, and out-of-focus blobs can be detected.
- Compare files only with identical settings, the same tissue region and the same number of z-slices (**Match z-slice count across files**).
- Branching and network analysis are not included.
