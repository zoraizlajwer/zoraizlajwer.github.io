---
description: Large-format (A0) reference map of Iran, digitized from atlas photographs and designed in ArcGIS Pro.
hide:
  - toc
  - navigation
---

# Map of Iran (A0)

![Map of Iran: A0 reference map](../assets/images/iran-map-a4.webp)

<div class="tech-badges" markdown>
<span class="badge">ArcGIS Pro</span>
<span class="badge">Cartography</span>
<span class="badge">Georeferencing</span>
<span class="badge">Digitizing</span>
<span class="badge">Annotation</span>
<span class="badge">Large-format Design</span>
</div>

## Overview

A reference map of Iran built from scratch for a university semester project. Our only data was a set of phone photos of printed atlas pages, so we georeferenced and stitched them, digitized every feature ourselves, designed custom symbology and typography, and laid the map out at A0 for print. It was my first large-format map.

**Study Area:** Iran and surrounding countries  
**Duration:** One semester  
**Role:** Team project (4 people). I led the map design, digitized the boundaries and other features, and produced the final visualization  
**Status:** Completed and printed

!!! info "Data note"
    The map was digitized from pages of the National Geographic Atlas for an academic project. It is not an official or authoritative map.

---

## Map Specifications

| | |
|---|---|
| **Print size** | A0 |
| **Scale** | 1:2,500,000 (1 cm = 25 km) |
| **Coordinate system** | WGS 1984 Web Mercator Auxiliary Sphere |
| **Relief** | ArcGIS Pro basemap |
| **Content** | Settlements, roads, water bodies, dry areas, sea and gulf, international boundaries |

---

## Methods & Tools

**Processing Steps**

1. Photographed the atlas pages with phones, since these were our only source data.
2. Georeferenced the images and stitched them into one continuous base.
3. Digitized the boundary of Iran and its neighbours, roads, cities, water bodies and other features, entering attributes (city and country names) while digitizing.
4. Built custom symbology for each layer.
5. Converted labels to annotation, then placed and aligned them by hand.
6. Designed the A0 layout as soon as the data was ready, to see the result early.
7. Printed a test copy, fixed the inconsistencies, then reprinted and submitted the final version.

**Tools Used**

- **ArcGIS Pro:** georeferencing, digitizing, symbology, annotation and layout

---

## Key Outcomes

- A finished A0 print built from phone photos of an atlas, with every feature digitized by the team
- Custom symbology, typography and colour hierarchy designed to stay readable at large format
- A print-test-and-revise cycle that caught problems invisible on screen
- The post about this map got the most engagement of anything I've shared on LinkedIn

---

## Challenges & Lessons

- **Georeferencing drift:** after georeferencing, the stitched map had shifted into the ocean, so we had to correct the control points.
- **Topology errors:** digitized boundaries needed careful cleanup.
- **Labelling:** dense areas required a lot of manual annotation work to avoid overlaps.
- **Designing for A0:** details that look fine on screen change at print size, so I learned to print and check early.

<!-- Optional, add if you want it:
- **Projection:** I used Web Mercator, which distorts scale at higher latitudes. Next time I'd use a conic projection suited to Iran's extent.
-->

---

## Team

Designed and led by **Zoraiz Lajwer**, with Maheen Sajjad, Talha Imam and Syed Bilal Gillani.

---

## Links

[Back to all projects :material-arrow-left:](index.md){ .md-button }
[View on GitHub :material-github:](https://github.com/zoraizlajwer/map-of-iran-a0){ .md-button }
