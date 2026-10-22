---
description: Sample project — flood extent mapping from Sentinel-1 SAR imagery.
hide:
  - toc
  - navigation
---

# SAR Flood Extent Mapping

!!! warning "Sample project"
    This is a **dummy page** showing the layout for a finished project. Replace the text, image and links with your own work.

![Sample cover: flood extent](../assets/images/project-sample-flood.webp){ .project-cover }

<div class="tech-badges" markdown>
<span class="badge">Sentinel-1 SAR</span>
<span class="badge">Change Detection</span>
<span class="badge">SNAP</span>
<span class="badge">QGIS</span>
</div>

## Overview

Sample description: detect flood water from radar imagery, which sees through cloud, by comparing pre-flood and flood-time scenes.

**Study Area:** [River basin or district]  
**Duration:** [Start – End]  
**Role:** [Solo project / Team]  
**Status:** Sample

---

## Methods & Tools

**Processing Steps**

1. Download pre-flood and flood-time Sentinel-1 scenes.
2. Apply orbit correction, calibration, speckle filtering and terrain correction.
3. Threshold backscatter change to extract open water.
4. Clean the mask and compute flooded area per administrative unit.

**Tools Used**

- **SNAP** — SAR pre-processing
- **QGIS** — mask clean-up and mapping

---

## Key Findings

- [Finding one — add a number or metric]
- [Finding two]
- [Finding three]

---

## Links

[Back to all projects :material-arrow-left:](index.md){ .md-button }
[View code :material-github:](https://github.com/zoraizlajwer){ .md-button }
