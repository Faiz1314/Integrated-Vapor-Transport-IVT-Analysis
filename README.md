# Integrated Vapor Transport (IVT) Analysis

## Overview

This project visualizes and analyzes **Integrated Vapor Transport (IVT)** patterns across the Western United States. IVT is a key meteorological variable used to study **atmospheric rivers**, which are narrow corridors of strong water vapor transport responsible for extreme precipitation events.

Using meteorological datasets, this project generates spatial visualizations showing moisture transport magnitude and direction across multiple time periods.

---

## Project Objectives

* Analyze **moisture transport patterns** in the atmosphere
* Visualize **Integrated Vapor Transport (IVT)** across geographic regions
* Identify potential **atmospheric river events**
* Understand the evolution of IVT across different timestamps

---

## Dataset

The dataset contains meteorological fields used to compute IVT values across latitude and longitude grids.

Key variables used:

* **U component of wind**
* **V component of wind**
* **Specific humidity**
* **Pressure levels**

These variables are combined to calculate **Integrated Vapor Transport** which represents the horizontal movement of water vapor in the atmosphere.

---

## Visualizations

The project produces spatial maps showing:

* IVT magnitude (kg/m/s)
* Wind direction vectors
* Geographic boundaries
* Latitude and longitude gridlines

Each visualization represents a **specific timestamp**.

Example timestamps included in the analysis:

* 1991-03-07 (00z, 06z, 12z, 18z)
* 2011-05-23 (00z, 06z, 12z, 18z)
* 2014-12-23 (00z, 06z, 12z, 18z)

Color intensity represents **strength of moisture transport**, while arrows represent **wind direction**.

---

## Example Output

The generated plots show:

* High IVT regions indicating strong moisture transport
* Directional arrows showing atmospheric flow
* Potential atmospheric river structures over the Pacific Ocean and Western US

---

## Technologies Used

* Python
* NumPy
* Matplotlib
* Cartopy
* Xarray
* NetCDF4
* Jupyter Notebook

---

## Project Structure

```
IVT-Analysis
│
├── FinalDay0.ipynb
├── FinalDay1.ipynb
├── figures/
│   ├── ivt_19910307_00z.png
│   ├── ivt_19910307_06z.png
│   ├── ivt_20110523_00z.png
│   └── ivt_20141223_18z.png
│
└── README.md
```

---

## How to Run the Project

1. Clone the repository

```
git clone https://github.com/yourusername/ivt-analysis.git
```

2. Install required libraries

```
pip install numpy matplotlib xarray cartopy netcdf4
```

3. Open the notebooks

```
jupyter notebook
```

4. Run the notebooks to generate IVT visualizations.

---

## Applications

This analysis is useful for:

* Atmospheric river research
* Climate studies
* Extreme precipitation prediction
* Hydrological forecasting
* Weather visualization

---

## Author

**Ali Faiz Khan**

B.Tech Computer Science (Data Science)

GitHub: https://github.com/Faiz1314
LinkedIn: https://linkedin.com/in/ali-faiz-khan-44a50b30b
