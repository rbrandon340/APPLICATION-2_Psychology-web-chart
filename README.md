# Psychological Intelligence — Interactive Web Chart

**Developer and original content proprietor:** Brandon Roach  
**Status:** Local JavaScript prototype

## Overview

A standalone browser application for organizing observational indicators, comparing individual profiles, and visualizing numerical similarities across situations, environments and personal psychology. It is an educational and exploratory tool, not a clinical diagnostic instrument.

## Features

- Four analysis views: overall, situational, environmental and personal psychology.
- Radial web chart with nine foundational indicator nodes (three per category).
- Dynamic animated similarity clustering and automatic node repositioning.
- Static snapshot, circular, grid and cluster layouts.
- Manual node dragging, pinning and double-click release.
- Add and remove individuals; load demonstration data; clear records.
- Editable indicator scores from 0 to 100, with blank values representing unknown information.
- Expanded reference library of 194 indicators: 66 situational, 64 environmental and 64 personal.
- Positive, negative and neutral indicator classifications.
- Indicator search and classification filters.
- Synchronized graph, indicator table and pairwise similarity matrix selection.
- Color-coded indicator and relationship highlighting.
- Adjustable similarity threshold (50–100%; default 85%).
- Configurable minimum cluster size (default two individuals).
- Optional weak links, animation and foundational indicator visibility.
- Similarity matrix with individual-pair and threshold filters.
- Local browser storage of individual records.
- CSV and JSON exports.
- Responsive dark interface with native SVG graphics.
- No external libraries, API keys or network services required.

## Getting started

1. Keep `psychology-web-chart.html` alongside this README.
2. Open the HTML file in a modern browser.
3. Select **Load demo** to explore synthetic profiles, or add an individual.
4. Enter observational scores in the indicator table.
5. Choose an analysis mode and graph layout.
6. Select an indicator or similarity row to inspect the graph.
7. Export records before clearing browser data.

## Similarity and clustering

For each analytical category, similarity equals 100 minus the mean absolute difference between shared numeric indicator scores, rounded to the nearest integer. At least three shared scores and 20% of the category's indicators (rounded up) are required. Otherwise, the result is N/A. Overall similarity is the equally weighted mean of the three category scores, available only when all three are available.

Complete-linkage clustering groups profiles only when all cross-group comparisons meet the selected threshold. Similarity is a numerical comparison, not evidence of affiliation, shared intent, causation or diagnosis.

## Technology

HTML5, CSS3, vanilla JavaScript, SVG, requestAnimationFrame and localStorage.

## Privacy and limitations

- Use consented, relevant observations and avoid unnecessary identifying information.
- Browser storage is not encrypted by the application; exports may contain sensitive data.
- No clinical validation, automated evidence extraction, authentication or server-side storage is implemented.
- The indicator taxonomy and similarity thresholds are provisional design choices, not validated psychological measures.
- Local storage behavior for file URLs may vary by browser. Graph layout persistence is not guaranteed.
- This README was prepared from inspection of the current HTML source; full browser interaction testing was not performed.

## Intellectual property

All applicable intellectual property rights are reserved by Brandon Roach, the sole proprietor of his original content, subject to the legitimate rights of OpenAI under its applicable Terms of Use and applicable law.
