---
title: SKOPE December 2026 release
date: 2026-12-12
type: docs
toc_hide: true
summary: You can now analyze a PaleoCAR study area about 400 km on a side near Chaco Canyon. To explore how precipitation varied over time at one location, try the Chaco example in Jupyter or Marimo.
---

## Analyze a larger study area

Near Chaco Canyon, you can now analyze PaleoCAR data for a square about 400 km on a side if its edges run east–west and north–south. The 2023 guide gave a practical limit of about 100 km on a side, or 10,000 km².

The limit depends on how many grid cells SKOPE has to read. SKOPE counts every cell in the smallest east–west and north–south rectangle that encloses your selection, including cells outside the boundary you drew. That rectangle can contain up to 250,000 cells. For PaleoCAR near Chaco Canyon, they cover about 170,000 km². [2023 study-area limits]({{< relref "/guide-versions/v2023.10#study-area-size-limits" >}}) · [December study-area limits]({{< relref "/guide-versions/v2026.12#study-area-size-limits" >}})

In CyberSW, choose **View in SKOPE** to open a ready-made study area. Its boundary can contain up to 10,000 coordinate pairs in total. A detailed watershed boundary, such as the San Juan, can exceed that limit even when the area fits within the grid-cell limit.

We thank Manuela Vanegas Ferro for making these larger analyses practical. She improved how SKOPE finds the grid cells in your study area and calculates statistics for them. She also improved how the app opens boundaries from CyberSW and fixed how it saves your changes when you drag or rotate an area. [Study-area calculations](https://github.com/openskope/skope-api/pull/89) · [Map and CyberSW changes](https://github.com/openskope/skopeui/pull/234)

## Compare precipitation near Chaco Canyon

Use either Python notebook to plot PaleoCAR V3 estimates of annual precipitation for one grid cell near Chaco Canyon from 1100 through 1200 CE. The notebooks compare mean precipitation before, during, and after the 1130–1180 CE drought. The final Jupyter cell writes `chaco-precipitation.csv`. In Marimo, choose **Download series and provenance** to save the CSV. Both exports include the annual estimates, their units, the request parameters, and the dataset release used.

- [Open the Jupyter notebook](https://github.com/openskope/skope-api/blob/main/docs/notebooks/chaco-extraction.ipynb)
- [Open the Marimo notebook](https://github.com/openskope/skope-api/blob/main/docs/notebooks/chaco_marimo.py)
- [Set up and run either notebook](https://github.com/openskope/skope-api/blob/main/docs/notebooks/README.md)

## Run the example with a coding agent

To repeat the Chaco example, copy the prompt from the quickstart into a coding agent that can run Python and make HTTP requests. The prompt asks the agent to retrieve the same annual series, select the drought years, and show you the code it ran and the dataset release it used. To examine a different location or time period, change the coordinates or the years in the prompt. [Coding-agent quickstart](https://github.com/openskope/skope-api/blob/main/docs/extraction-quickstart.md#run-the-example-with-a-coding-agent)

{{< skope-actions >}}
