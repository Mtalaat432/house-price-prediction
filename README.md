# House Sales Data Analysis

## Overview
This project analyzes house sales data from King County, Washington using Python and data analysis libraries. The analysis explores various factors that influence house prices and provides insights into the real estate market.

## Dataset
The project uses the `kc_house_data.csv` dataset which contains information about house sales in King County, Washington. The dataset includes 21 columns and over 21,000 records.

### Key Features
- **id**: Unique identifier for each house
- **date**: Date of house sale
- **price**: Sale price of the house
- **bedrooms**: Number of bedrooms
- **bathrooms**: Number of bathrooms
- **sqft_living**: Square footage of living space
- **sqft_lot**: Square footage of lot
- **floors**: Number of floors
- **waterfront**: Whether the house has a waterfront view
- **view**: Quality of view
- **condition**: Overall condition of the house
- **grade**: Construction quality grade
- **sqft_above**: Square footage above ground
- **sqft_basement**: Square footage of basement
- **yr_built**: Year built
- **yr_renovated**: Year renovated
- **zipcode**: ZIP code
- **lat**: Latitude
- **long**: Longitude
- **sqft_living15**: Average living space of 15 nearest neighbors
- **sqft_lot15**: Average lot space of 15 nearest neighbors

## Project Structure
The analysis is contained in a Jupyter notebook (`housesales.ipynb`) with the following structure:

1. **Data Loading and Initial Exploration**
   - Import necessary libraries
   - Load the dataset
   - Display basic information and statistics

2. **Data Visualization**
   - Distribution of bedrooms
   - Exploratory data analysis using various plots

## Technologies Used
- **Python 3**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib**: Data visualization
- **Seaborn**: Statistical data visualization
- **Jupyter Notebook**: Interactive development environment

## Installation and Setup

### Prerequisites
- Python 3.7+
- Jupyter Notebook

### Required Libraries
```bash
pip install pandas numpy matplotlib seaborn jupyter