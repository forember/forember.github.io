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

- **Suitability Modeling:** I did research on ideal and suitable growing conditions for each of the crops considered, and worked in a team to determine how to classify and overlay conditions for each crop and work out the details of thresholds.
- **Raster Calculator:** I learned the microlanguage for ArcGIS Pro's Raster Calculator tool to calculate the suitability for each crop considered.
- **Working with Large Datasets:** I learned how to handle and import large datasets, since the accessible packaging of MIROC6 outputs are global and quite large.

## Interpreting Unforeseen Results

I expected the climate projection to result in smaller areas of suitable area for crops, but the result from this project were the opposite. After getting this result, I did research into the ways that the rainy season is changing in the Colca Valley, with results shown in Figure 2 below (English explanation in figure caption), finding that the rainy season is spreading out and potentially requiring farmers to change when crops are being planted, integrating this result showing the impacts of climate change affecting the area in which crops can be planted with local knowledge that crops are needing to be planted at different times than in previous years. It seems likely that the projected future changes shown here will continue to also affect the rainy season in the Colca Valley.

![Change in the Rainy Season in the Colca Valley since 1982](/assets/images/Change-RainySeason.png){: class="border" style="width: calc(100% - 10px); height: auto;"}
<span class="border caption" style="display: block; margin-top: 4px;"><strong>Figure 2.</strong> Change in the rainy season in the Colca Valley since 1982. The top chart shows the total annual precipitation in millimeters per solar year (May - April), as well as an exponential moving average with α = 0.25. The moving average shows an upward trend since 1982. The bottom chart shows monthly rainfall for each solar year since 1982, with darker blue representing more rainfall. The chart also shows mean weighted distance of rainfall events September-August from February 20, which is the date calculated as the mean of peak rainfall in each solar year. The chart shows that, with the exception of this year and 2015, December rainfall has been higher and more consistent since the early 2010s, and May rainfall has also been moderately increasing, perhaps indicating the rainy season is running longer than previously.</span>

## Model

![Model Used to Calculate Crop Suitability](/assets/images/CropSuitabilityModel_McKinney.png){: class="border" style="width: calc(100% - 10px); height: auto;"}
<span class="border caption" style="display: block; margin-top: 4px;"><strong>Figure 3.</strong> The model used to calculate suitability for the five crops considered. The tool nodes use the Raster Calculator tool.</span>
