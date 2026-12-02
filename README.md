# Glucose Monitor Interpolation App

An interactive MATLAB app that estimates blood glucose levels from continuous glucose monitor (CGM) data using **polynomial** and **cubic spline** interpolation, with a color-coded glucose gauge and clinical alert levels.

![App screenshot](cgm_image.png)

> **Disclaimer:** This is not a real glucose monitor or medical device. It was built for academic purposes only and must not be used for diagnosis, treatment, or any health-related decisions.

## Overview

Continuous glucose monitors take readings at discrete time points. Software has to estimate glucose levels between those readings. This app does that with two interpolation methods side by side, and shows a classic numerical modeling result: high-order polynomial fits oscillate near the ends of the data, while splines stay smooth and stable.

## Features

- **Editable data table:** edit CGM readings or add new ones with **Add Row** (rows sort by time automatically)
- **Polynomial vs. spline comparison:** plot either method or both
- **Adjustable polynomial order (1–9):** see how fit quality changes with model complexity
- **Glucose estimates** at any time point, in mg/dL or mmol/L
- **Glucose gauge** with color-coded zones (urgent low, low, in range, high, very high)
- **Clinical alert messages** based on standard CGM thresholds (54 / 70 / 180 / 250 mg/dL)
- **Extrapolation warning** when the requested time falls outside the measured data
- **Reading date** shown in the plot title and in exported file names
- **Excel export** of the interpolated curves
- **Help menu** explaining each method, with an About page

## How to Run

1. Download `app_cgm_rbc99.mlapp` and `glucose.jpg` into the same folder.
2. Open MATLAB, navigate to that folder, and run:
   ```matlab
   app_cgm_rbc99
   ```
   Or open `app_cgm_rbc99.mlapp` in App Designer and click **Run**.

Requires MATLAB with App Designer (R2020b or newer recommended).

## Tools & Methods

- MATLAB App Designer
- `polyfit` / `polyval`: polynomial interpolation
- `spline`: cubic spline interpolation
- `writetable`: spreadsheet export

## Context

Developed for BME 125:305 Numerical Modeling in Biomedical Systems at Rutgers University (Fall 2026).

**Author:** Ryan Chung
