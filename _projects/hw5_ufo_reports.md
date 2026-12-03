---
name: When and how long are UFOs reported?
tools: [Python, Altair, vega-lite]
image: assets/pngs/ufo_heatmap.png
description: Two vega-lite charts of ~65,000 U.S. UFO reports, made with Altair (IS445 HW5).
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# When and how long are UFOs reported?

This page looks at about 65,000 UFO sighting reports from the United States in the National UFO Reporting Center
(NUFORC) data, using the course copy of the dataset. These are *reports* of something people saw in the sky,
not confirmed events.

## 1. Reports by month and hour of day

Use the **UFO shape** dropdown below the chart to switch between all reports and one reported shape.
Hover over a cell to see the exact number of reports.

<vegachart schema-url="{{ site.baseurl }}/assets/json/ufo_heatmap.json" style="width: 100%"></vegachart>

**What it shows.** Each rectangle represents the number of reports for one month and one local hour. Reports cluster in the evening, with 57% between 7 p.m. and midnight. Across all shapes, the busiest cell is July at 10 p.m., with 1,692 reports. In a separate tally by calendar date, July 4 had the most reports across all years: 1,083, about six times the daily average.
**Encodings and color.** I used a `rect` heatmap with ordinal hours on the x-axis and ordinal months in calendar order on the y-axis. Color shows the quantitative count. I chose sequential `viridis` because counts have no meaningful midpoint, and the steady change in lightness makes higher counts appear brighter.
**Transformations.** In pandas, I corrected `24:00` times and kept U.S. reports with valid dates. I counted reports by month and hour for all shapes together and for each of the eight most common named shapes. I filled combinations with no reports with zero.

## 2. How long sightings last, by shape

<vegachart schema-url="{{ site.baseurl }}/assets/json/ufo_durations.json" style="width: 100%"></vegachart>

**What it shows.** For each of the eight most common shapes, the thin line runs from the 5th to the 95th percentile of reported durations, the blue bar covers the middle 50%, and the black tick marks the median. Most medians are around three minutes. Fireballs have the shortest median at two minutes, and the middle half of their reported durations runs from 10 seconds to five minutes. Disks have the longest median at four minutes.
**Encodings and color.** The y-axis shows shape as a nominal category, sorted by median duration. The x-axis shows quantitative duration on a log scale so reports lasting seconds and reports lasting much longer can be compared on the same chart. I used the same blue for each shape because the axis already identifies it. The black tick makes the median easy to pick out.
**Transformations.** I kept positive durations for the eight shapes, converted seconds to minutes, and calculated the percentiles in pandas. The chart uses one summary row per shape, reducing roughly 45,000 reports to eight rows for plotting.

## Interactivity

The heatmap dropdown is bound to a Vega-Lite parameter that lets readers switch between all reports and a single shape. Lights are the most common category, so the filter helps readers see whether a pattern in the combined view also appears in less common categories. For example, July at 10 p.m. is the busiest cell for lights, fireballs, and disks when viewed separately. Hovering over the charts reveals exact counts or duration percentiles.


## The Data & The Analysis

<div class="left">
{% include elements/button.html link="https://github.com/UIUC-iSchool-DataViz/is445_data/blob/main/ufo-scrubbed-geocoded-time-standardized-00.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/YanxinChen0729/YanxinChen0729.github.io/blob/main/python_notebooks/hw5_ufo_reports.ipynb" text="The Analysis" %}
</div>
