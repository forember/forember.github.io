---
layout: post
title:  "Farming Resilience in the Colca Valley"
date:   2026-12-03 19:10 -0400
categories: portfolio
image:  /assets/images/FarmingResilience_McKinney.png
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

![Maps of Crop Suitability Change](/assets/images/FarmingResilience_McKinney.png){: class="border" style="width: calc(100% - 10px); height: auto;"}
<span class="border caption" style="display: block; margin-top: 4px;"><strong>Figure 1.</strong> Projections of crop suitability in the growing season of the Colca Valley in Peru based on the MIROC6 weather model for Shared Socioeconomic Pathway SSP2-4.5, an intermediate-emissions climate scenario. Lower areas of the valley are irrigated and thus are assumed to have ideal water supply for crops, which does not consider climate-based interruptions to the irrigation water supply.</span>

## Skills Developed

- **Suitability Modeling:** We did research on ideal and suitable growing conditions for each of the crops considered, and determined how to classify and overlay conditions for each crop, with a lot of back-and-forth on details of thresholds.
- **Raster Calculator:** The suitabilities were calculated using ArcGIS Pro's Raster Calculator tool, which has quite a few intricacies to learn.
- **Working with Large Datasets:** The accessible packaging of MIROC6 outputs are global and quite large, and I had to learn how to deal with importing such large datasets.
- **Handling Unforeseen Results:** The results of this project were quite different than I expected when starting out, and interpreting unexpected results and coming to understand the reasons for these discrepancies without trying to "fix" the results is a key lesson for an investigator of any type.

## Model

![Model Used to Calculate Crop Suitability](/assets/images/CropSuitabilityModel_McKinney.png){: class="border" style="width: calc(100% - 10px); height: auto;"}
<span class="border caption" style="display: block; margin-top: 4px;"><strong>Figure 2.</strong> The model used to calculate suitability for the five crops considered. The tool nodes use the Raster Calculator tool.</span>
