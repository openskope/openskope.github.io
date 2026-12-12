---
title: SKOPE User Guide — v2026.12
linkTitle: v2026.12
type: docs
toc_hide: false
url: /users-guide/v2026.12/
aliases: [/users-guide/next/]
guide_version: v2026.12
weight: 20
lastmod: 2026-12-11
---

{{< guide-version >}}

## Introduction {#introduction}

Use SKOPE to explore paleoenvironmental data for a point or region. This guide
follows the workflow from selecting a dataset to downloading an analysis. The
map illustrations show the Chaco example from the November 2026 staging build.

## Using the App {#using-the-app}

Open [app.openskope.org](https://app.openskope.org/) and review the terms
on your first visit. On a wide screen, use the **Select Dataset → Select Area →
Visualize → Analyze** step bar. Steps become available as you choose a dataset
and study area. On a narrow screen, open the workflow menu beside the SKOPE title.

**User Guide**, **Contact** and **Report a bug** provide help. Some controls move
into menus on narrower screens. **Load saved analysis** restores an exported
analysis request. See [Analyze Data](#analyze-data).

## Select Dataset {#select-dataset}

Use **Filter by variable category**, **Keyword search**, **Start Year** and
**End Year** to narrow the dataset cards. Expand a variable group to see its
variables, or select a dataset title to choose a study area.

Open **Dataset details**, the information button beside a dataset title, to
review its metadata, uncertainty and provenance before interpreting results.
The screenshot example below uses **PaleoCAR: SW USA Paleoclimate Reconstruction
(V3)**.

## Select Area {#select-area}

### Draw or import a study area {#create-area-of-interest-geometry}

The initial map shows the dataset's full extent. Choose **Point**, **Circle**,
**Rectangle** or **Polygon** from the map toolbar. A rectangle uses two corner
clicks. For a circle, click the center and then a point on its edge. For a polygon, click its
corners, then click the first corner again to finish. Follow the tool's pointer
instructions.

{{< skope-figure src="images/screenshots/paleocar-v3-extent-select-area-2026-11-25.png" alt="Current Select Area page showing the full PaleoCAR V3 dataset extent over the southwestern United States before a study area is selected." caption="**PaleoCAR V3:** the full dataset extent before selecting a study area." >}}

To import a study area, select **Upload GeoJSON** and choose a study-area file. The Chaco
example was imported from `chaco.geojson`. Upload a Point, Polygon or MultiPolygon geometry, either on its own, in a
Feature, or in a FeatureCollection containing exactly one Feature.

{{< skope-figure src="images/screenshots/paleocar-v3-chaco-select-area-2026-11-25.png" alt="Current Select Area page with PaleoCAR V3, the imported Chaco study area, and the GeoJSON and map editing controls." caption="**Chaco example:** the study-area polygon imported from `chaco.geojson`." >}}

Use **Drag**, **Change**, **Rotate** or **Delete** to edit the selected shape.
**Zoom to shape** brings it back into view. Drawing a new shape replaces the
current selection. **Download GeoJSON** saves the selected geometry.

### Navigate the map {#move-the-map}

Drag to pan and use the zoom controls to change scale. Use **Base map**, the layers button near the zoom controls, to choose a background
map. Select **Visualize Data** when the study area is ready.

### Study area size limits {#study-area-size-limits}

For high spatial resolution datasets such as PaleoCAR, SKOPE responds more
quickly for smaller study areas. Some areas may be too large to process
interactively. The amount of work depends mainly on the size of the smallest
rectangle, oriented east–west and north–south, that encloses the selected area.

SKOPE allows up to **250,000 grid cells** in that rectangle. For PaleoCAR near
Chaco Canyon (36° N), this corresponds to about **170,000 km²**. For example,
a **square about 400 km on a side**, aligned east–west and north–south, or a
**circle with a 200 km radius** fits within a 400 × 400 km rectangle. If a
request times out, try a smaller study area. For a lower resolution dataset
such as the Living Blended Drought Atlas, even the full dataset extent fits
within the cell limit.

### Grid cell sizes {#grid-cell-sizes}

PaleoCAR cells span 30 arc-seconds in each direction. Their east–west width
decreases toward the north, so the maximum ground area varies with latitude.
Living Blended Drought Atlas cells span half a degree in each direction.

## Visualize Data {#visualize-data}

Select a variable beside the dataset title. Use the plot's **From** and **To**
fields, then **Apply**, to change the interval. **Reset** restores the available
range. **Current year**, labeled **Shown on map**, controls the map's displayed
time step. Use **Dataset opacity** to adjust how much of the base map shows through. The animation controls beneath the map provide first/previous,
play/pause and next/last time-step actions. Clicking the time-series plot also
selects a time step.

The map and plot appear side by side on wider screens and stack on narrower
screens. If a request fails and **Retry time series** is
shown, use it to retry. **Edit study area** returns to area selection, and
**Analyze Data** opens the analysis controls.

## Analyze Data {#analyze-data}

Use **For each time step, summarize selected area as**, **Select a transformation
option** and **Select a smoothing option** to configure the analysis. Additional
interval/window fields appear for options that need them. Select **Update** to
apply the settings. **Clear** clears the transformed series. Use the plot's
**From/To**, **Apply** and **Reset** controls for its temporal range.

The statistics panel is titled **Statistics for the Temporal Interval**.
Area/cell readouts become available after a time-series response. **Edit study
area** returns to the map. **Back to visualize** returns to visualization.

Once a request completes and the plot is ready, **Download** exports a ZIP with
`time-series.csv`, `time-series.json`, `summary-statistics.json`, `plot.png`,
`plot.svg`, `study-area.geojson`, `skope-request.json` and `README.md`. To restore
an analysis later, extract **skope-request.json** from the ZIP and choose it with
**Load saved analysis**. A GeoJSON study-area file and a saved analysis request
use separate upload controls.

SKOPE checks the dataset release recorded in the saved request. If it differs
from the current release, the import stops. For older requests without release
information, SKOPE displays a warning and uses the current release.

## PaleoCAR methods and uncertainty {#paleocar}

PaleoCAR values are reconstructions. Uncertainty varies by location and year,
and neighboring cells can use different tree-ring records. Review **Dataset
details** for the selected release before interpreting local differences.
The [PaleoCAR methods discussion]({{< relref "/guide-versions/v2023.10" >}}#paleocar)
describes the calibration, spatial smoothing and differences between V2 and V3.

### References {#references}

See the [PaleoCAR references]({{< relref "/guide-versions/v2023.10" >}}#references)
for the underlying studies.
