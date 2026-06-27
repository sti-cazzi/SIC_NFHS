# NFHS-5 India Health Indicators Analysis

## Overview

This project analyzes district-level health data from the National Family Health Survey Round 5 (NFHS-5) conducted across India. The analysis covers key public health indicators including obesity, anaemia, blood sugar levels, and hypertension across Indian states. The project is structured in three phases: data preparation, exploratory data analysis, and geographic visualization.

## Dataset

Source: Kaggle - India National Family Health Survey NFHS
The dataset contains district-level health indicators collected during NFHS-5 (2019-2021).

## Project Structure

Phase 1 - Data Setup and Aggregation
- Downloaded the NFHS-5 dataset using kagglehub
- Loaded and inspected raw district-level data
- Auto-detected and mapped relevant health indicator columns
- Converted string and placeholder values to numeric format using pd.to_numeric with errors set to coerce
- Aggregated district-level rows to state-level averages using groupby and mean
- Created a derived column Gender_Obesity_Gap by subtracting male obesity from female obesity percentages

Phase 2 - Exploratory Data Analysis
- Correlation Matrix: Computed Pearson correlation coefficients between all available health indicators to examine the double burden of malnutrition hypothesis, specifically the relationship between child anaemia and adult female obesity
- Bar Chart: Identified the top 10 states with the highest hypertension prevalence in men and plotted a horizontal bar chart with value labels
- Scatter Plot: Plotted anaemia prevalence in women against obesity prevalence in women for all states, with state abbreviation labels and regional color coding to distinguish North-East states from others

Phase 3 - Geographic Visualization
- Fetched a GeoJSON file of India's district boundaries from a public GitHub repository
- Dissolved district-level GeoJSON features into state-level MultiPolygon geometries
- Initialized a Folium map centered on India at zoom level 5
- Applied a Choropleth layer mapping obesity in women to a YlOrRd color scale
- Added CircleMarker layers at each state capital with interactive popup cards displaying blood sugar rates, anaemia rates, obesity rates, hypertension rates, and the gender obesity gap
- Exported the final map as an HTML file and downloaded it via Google Colab

## Health Indicators Analyzed

- Obesity in Women (waist-to-hip ratio proxy)
- Obesity in Men
- Anaemia in Children aged 6 to 59 months
- Anaemia in Women aged 15 to 49 years
- High Blood Sugar in Men
- Hypertension in Men
- Gender Obesity Gap (Women minus Men)

## Libraries Used

- pandas
- numpy
- matplotlib
- seaborn
- folium
- requests
- kagglehub
- IPython
