---
layout: post
title:  "Mountain Lion Corridors: Santa Monica and San Gabriel"
date:   2026-12-03 19:11 -0400
categories: portfolio
image:  /assets/images/Analysis_Results_Layout.png
---

<style>
  @media (width >= 740px) {
    body {
      font-size: 120%;
    }
  }
  table {
    margin: 0px;
    margin-bottom: 4px;
    font-size: 80%
  }
  .float {
    float: right;
    width: calc(50% - 10px);
    margin: 4px;
  }
  .border {
    border: solid #e8e8e8 1px;
    padding: 4px;
  }
  .caption {
    margin-top: 0px;
    font-size: 80%;
  }
  .column {
    margin-left: 0px;
    margin-right: 0px;
  }
</style>

![Maps of Mountain Lion Corridors](/assets/images/Analysis_Results_Layout.png){: class="border" style="width: calc(100% - 10px); height: auto;"}
<span class="border caption" style="display: block; margin-top: 4px;"><strong>Figure 1.</strong> The corridor most likely for mountain lions to use passing between the Santa Monica and San Gabriel habitats is shown in green against a cost value gradient for traversal between the sites. Also shown are least cost paths between each of the four sites considered in the area and three areas of potential issues for mountain lions passing over major highways (US-101, SR-118, and I-5).</span>

## Skills Developed

- **Suitability Modeling:** I had to determine, working in a team, what factors and weights to apply for creating a suitability surface for traversal of terrain by mountain lions, which ultimately included ruggedness, land cover, protection status of the land, and distance to roads.
- **Corridor Cost Surfaces and Least Cost Paths:** I calculated a corridor cost surface for the corridor between Santa Monica and San Gabriel and least cost paths between each of the four mountain lion sites considered in the area using ArcGIS Pro's tools for least cost paths and corridor analysis.
- **Generating Recommendations:** I made recommendations based on the analysis I did of the Santa Monica and San Gabriel corridor, which can be seen below.

## Recommendations

![Map of Study Area](/assets/images/Study_Area_Layout.png){: class="float border"}
<span class="float border caption"><strong>Figure 2.</strong> The study area is shown as a black rectangle with the four considered mountain lion habitats in blue against satellite imagery of the surrounding area.</span>
The corridor displayed in Figure 1 should be protected and connected to ensure that the otherwise boxed-in Santa Monica, San Gabriel, and Santa Susana Mountain Lion habitats are connected. Protected passageways across road intersections should reduce the incidence of mountain lion hits on US-101, CA-118, and I-5. The area to the west within the corridor on the US-101 and CA-118 intersections are more suitable for mountain lions, and so it may make sense to provide protected passageways on that side. For the I-5 intersection, a passageway to the south would eliminate the need for multiple crossings, but would bring the mountain lions closer to San Fernando.

Additional data that could be included in further analysis include population density and traffic data. Traffic is a major threat to mountain lions, and avoiding higher-traffic but less major roads could be valuable. In addition, greater weight could be given to ruggedness, and more complex measures of ruggedness could be used.

## Model

![Model Used to Calculate Least Cost Paths](/assets/images/LCP_Model.png){: class="border" style="width: calc(100% - 10px); height: auto;"}
<span class="border caption" style="display: block; margin-top: 4px;"><strong>Figure 3.</strong> ArcGIS Pro Model used to calculate the least cost paths between habitats.</span>
