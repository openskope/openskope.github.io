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

SKOPE is a web application for mapping and analyzing paleoenvironmental data.
You can examine values for a single location or summarize them for a study
area. For example, you can use PaleoCAR to examine how estimated annual
precipitation varied near Chaco Canyon. The maps in this guide show the Chaco
example in a November 2026 test version of SKOPE.

The values in SKOPE’s paleoenvironmental reconstructions are estimates from
models. The uncertainty in those estimates can vary from year to year and
from cell to cell. Before interpreting a map or graph, consult **Dataset
details** for information about the sources, methods, and uncertainties of
the dataset you are using.

## Using the App {#using-the-app}

You can start the [SKOPE application](https://app.openskope.org/) from the
website and review the terms on your first visit. On a wide screen, the top of
the app shows the four steps you can use to move between pages.
**Select Dataset** and **Select Area** let you define what to study.
**Visualize** and **Analyze** become available as you make those selections.
On a narrow screen, you can find the same steps in the menu beside the SKOPE
title.

If you have questions or suggestions, please use **Contact**. You can use
**Report a bug** to tell the SKOPE team about a problem. On narrower screens,
**Help and contact** opens the **User Guide** and **Contact** links. If you
downloaded an analysis during an earlier session, you can reopen it with
**Load saved analysis**. The steps are described under
[Analyze Data](#analyze-data).

## Select Dataset {#select-dataset}

SKOPE opens to the **Select Dataset** page. If you are looking for a particular
kind of data or period, you can narrow the list with **Filter by variable
category**, **Keyword search**, **Start Year**, and **End Year**. Expand a
variable group to see what it contains. The information button beside the
dataset title opens **Dataset details**.

Click the dataset title when you are ready to choose a study area. The maps
below use **PaleoCAR: SW USA Paleoclimate Reconstruction (V3)**.

## Select Area {#select-area}

Each dataset divides the map into a grid of cells, each representing an area
on the ground. Your selection determines which cells SKOPE uses to calculate
the values shown in the graph and the summary statistics. You can select a
point, draw an area on the map, or upload an area you have already saved.

### Draw or import a study area {#create-area-of-interest-geometry}

The map starts by showing the full area covered by the dataset. Choose **Point**,
**Circle**, **Rectangle** or **Polygon** from the map toolbar. For a rectangle,
click two opposite corners. For a circle, click the center and then a point on
its edge. For a polygon, click each corner, then click the first corner again
to finish.

{{< skope-figure src="images/screenshots/paleocar-v3-extent-select-area-2026-11-25.png" alt="Select Area map showing PaleoCAR V3 coverage across the southwestern United States." caption="PaleoCAR V3 coverage before you select a study area." >}}

If you have a study area saved as a GeoJSON file, you can open it with
**Upload GeoJSON**. The file can contain a Point, Polygon, or MultiPolygon on
its own or inside a Feature. A FeatureCollection must contain exactly one
Feature.

{{< skope-figure src="images/screenshots/paleocar-v3-chaco-select-area-2026-11-25.png" alt="Select Area map showing the Chaco study area and the tools to edit it." caption="The Chaco study area after uploading `chaco.geojson`." >}}

You can edit the selected shape using **Drag**, **Change**, **Rotate**, or
**Delete**. If you move away from the study area on the map, **Zoom to shape**
brings it back into view. Drawing a new shape replaces the previous one. To
use the same selection in a later session, save it with **Download GeoJSON**.

### Navigate the map {#move-the-map}

You can move the map by dragging it and change the scale with the zoom
controls. If a different background helps you locate your study area, you can
choose one with **Base map**, the layers button near the zoom controls. When
you have selected your area, click **Visualize Data**.

### Study area size limits {#study-area-size-limits}

SKOPE generally responds faster for smaller study areas, especially in
datasets with a fine spatial resolution such as PaleoCAR. To determine
whether a selection is within the size limit, SKOPE counts the cells in the
smallest rectangle that encloses the study area, with sides running east–west
and north–south.

SKOPE allows up to **250,000 grid cells** in that rectangle. For PaleoCAR near
Chaco Canyon (36° N), this corresponds to about **170,000 km²**. For example,
a **square about 400 km on a side**, aligned east–west and north–south, or a
**circle with a 200 km radius** fits within a 400 × 400 km rectangle. If a
request times out, try a smaller study area. The same cell limit covers more
ground in datasets with larger cells. For example, the entire area covered by
the Living Blended Drought Atlas fits within the limit.

### Grid cell sizes {#grid-cell-sizes}

PaleoCAR cells span 30 arc-seconds in each direction. Their east–west width
decreases toward the north, so the maximum ground area varies with latitude.
Living Blended Drought Atlas cells span half a degree in each direction.

## Visualize Data {#visualize-data}

The **Visualize Data** page shows a map and a graph. The colors on the map
show how the selected variable varies across the landscape at a particular
time. The graph shows how the mean for the study area changes over time. If
you selected a point, the graph shows the values for the cell containing that
point. On a narrow screen, the graph is below the map.

If the dataset has more than one variable, you can choose one beside the
dataset title. To examine a particular period, enter the first and last
years in **From** and **To** and click **Apply**. **Reset** returns the graph
to the full range of years available for the dataset.

You can choose the year shown on the map by changing **Current year** or by
clicking a year on the graph. The buttons below the map let you play or pause
the animation, move a step at a time, or go to the beginning or end of the
interval. Adjust **Dataset opacity** if you want to see more of the base map
through the colored data layer.

If SKOPE displays **Retry time series**, you can request the data again. You
can also return to **Edit study area** or continue to **Analyze Data**.

## Analyze Data {#analyze-data}

On the **Analyze Data** page, you can change how SKOPE summarizes the cells in
the study area and how it displays those summaries over time. For example, to
compare wet and dry years near Chaco Canyon, you might graph the mean annual
precipitation across the study area. A running average can help you examine
changes over several years.

Choose the statistic under **For each time step, summarize selected area as**.
Use **Select a transformation option** to choose whether to display the modeled
values or express them as Z-scores relative to a reference period. Use
**Select a smoothing option** to choose whether to average values over several
time steps. Where an option calls for a period or a window size, enter it before
clicking **Update**. **Clear** resets the transformation and smoothing options.
You can change the years shown in the graph with **From**, **To**, **Apply**,
and **Reset**.

Once the graph appears, you can see how much of the study area lies within the
dataset and how many cells it covers. If a cell has no modeled value for a
given year, it is left out of the calculation for that year. The panel labeled
**Statistics for the Temporal Interval** summarizes the values for the period
in the graph. Use **Edit study area** to change the selection or **Back to
visualize** to return to the map.

When the graph is ready, you can save it and the data behind it with
**Download**. The ZIP contains the graph (`plot.png` and `plot.svg`), the values
plotted over time (`time-series.csv` and `time-series.json`), and the summary
statistics (`summary-statistics.json`). It also contains the study area
(`study-area.geojson`), the analysis settings (`skope-request.json`), and a
`README.md` file.

If you want to continue the analysis in another session, first extract
`skope-request.json` from the ZIP, then open it in SKOPE with **Load saved
analysis**. To reuse only the study area, open `study-area.geojson` with
**Upload GeoJSON** on the **Select Area** page. SKOPE checks the dataset release
when you reopen an analysis and stops if the saved release differs from the
current one. If an older file has no release information, SKOPE warns you and
uses the current release.

## PaleoCAR methods and uncertainty {#paleocar}

PaleoCAR can use different tree-ring records to estimate conditions in
neighboring cells. Keep this in mind when interpreting differences within a
small study area. **Dataset details** describes the dataset you have selected.
For further discussion of how PaleoCAR was calibrated, what spatial smoothing
does, and how V2 and V3 differ, see the
[PaleoCAR methods in the 2023 guide]({{< relref "/guide-versions/v2023.10" >}}#paleocar).

### References {#references}

See the [PaleoCAR references]({{< relref "/guide-versions/v2023.10" >}}#references)
for the underlying studies.
