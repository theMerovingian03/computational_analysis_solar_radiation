# Solar Radiation Variability Analysis (NASA POWER Data)

## Overview
This project performs a computational analysis of **direct solar radiation (DNI)** and **diffuse solar radiation (DIF)** across multiple climatic regions using long-term satellite data from the **NASA POWER dataset**. The study examines how geographic location, atmospheric conditions, and seasonal patterns influence solar radiation distribution.

The analysis focuses on four distinct regions:
- Sahara Desert (Algeria)
- Amazon Rainforest (Brazil)
- Gold Coast (Australia)
- Denmark

The dataset spans **2003–2023**, allowing the observation of long-term spatial and temporal variability in solar radiation. :contentReference[oaicite:0]{index=0}

---

## Dataset
The data was obtained from the **NASA POWER (Prediction Of Worldwide Energy Resources)** dataset and contains daily solar radiation measurements including:

- **Direct Normal Irradiance (DNI)**
- **Diffuse Horizontal Irradiance (DIF)**
- Date information (Year, Month, Day)

Each dataset corresponds to one geographic location.

---

## Project Objectives
- Analyze **temporal and spatial variability** of solar radiation.
- Compare **direct vs diffuse radiation** across different climates.
- Identify patterns related to **cloud cover, latitude, and atmospheric conditions**.
- Provide insights useful for **solar energy system planning and optimization**.

---

## Methodology
The project uses **Python-based data analysis and visualization**:

**Libraries used**
- pandas
- numpy
- matplotlib
- seaborn

Key analysis steps include:
1. Loading and merging radiation datasets for all locations.
2. Creating a combined time-series dataset.
3. Computing monthly averages.
4. Visualizing radiation patterns using statistical plots.

---

## Visualizations Generated
The script produces multiple visual analyses:

- **Time series plots** of DNI and DIF across locations
- **Monthly average comparisons**
- **Scatter plots** showing relationships between DNI and DIF
- **Histograms** for radiation distribution
- **Boxplots** to analyze variability and outliers

These visualizations help highlight differences in solar radiation patterns across climates.

---

## Key Observations
- The **Sahara Desert** shows the highest **direct radiation (DNI)** due to clear skies.
- The **Amazon Rainforest** has higher **diffuse radiation** because of persistent cloud cover and humidity.
- **Denmark** exhibits strong seasonal variability due to its high latitude.
- The **Gold Coast** maintains relatively stable solar radiation throughout the year.

---

## Applications
This analysis can support:

- Solar energy resource assessment
- Photovoltaic system planning
- Climate and atmospheric studies
- Renewable energy policy research

---

## Running the Project

Install dependencies:

```bash
pip install -r requirements.txt