# Plant_Biodiversity_Project
Reproducible biological data analysis project using Python and Jupyter
# Plant Biodiversity Analysis

## 1. Project Description

This project focuses on the analysis of plant biodiversity using Python.

The main objective is to explore biological data, clean the dataset, perform descriptive statistical analysis, investigate relationships between plant characteristics, and visualize the results.

The project follows a reproducible research approach using Jupyter Notebook and Git/GitHub for version control.

## 2. Dataset Description

The original dataset contains 240 observations and seven variables:

| Variable | Description | Type |
|---|---|---|
| Species | Plant species | Categorical |
| Site | Observation site | Categorical |
| Temperature | Temperature measurements | Numerical |
| Rainfall | Rainfall measurements | Numerical |
| Height | Plant height | Numerical |
| Leaf_area | Leaf area | Numerical |
| Biomass | Plant biomass | Numerical |

The dataset includes five plant species observed across four different sites.

## 3. Technologies and Libraries

The project uses:

- **Python** – Programming language.
- **Pandas** – Data manipulation and cleaning.
- **NumPy** – Numerical computations and correlation analysis.
- **Matplotlib** – Data visualization.
- **Jupyter Notebook** – Interactive and reproducible analysis.
- **Git and GitHub** – Version control and project hosting.

## 4. Project Structure

```text
Plant_Biodiversity_Project/
│
├── data/
│   └── plant_data.csv
│
├── notebooks/
│   └── anlyse.ipynb
│
├── results/
│
├── figures/
│   ├── average_biomass_by_species.png
│   ├── average_biomass_by_site.png
│   ├── temperature_vs_height.png
│   ├── rainfall_vs_biomass.png
│   └── leaf_area_vs_biomass.png
│
└── README.md
```

## 5. Methodology

The project follows these main steps:

1. Create and organize the GitHub repository.
2. Import and inspect the biological dataset.
3. Clean the dataset by removing duplicate observations.
4. Remove observations with missing biomass values.
5. Calculate average measurements by plant species and observation site.
6. Investigate the relationships between:
   - Temperature and plant height.
   - Rainfall and biomass.
   - Leaf area and biomass.
7. Calculate correlation coefficients using NumPy.
8. Create and save graphical visualizations.
9. Document the analysis in a Jupyter Notebook.

**Data cleaning note:** The original dataset contains 240 observations. After removing observations with missing biomass values, 237 observations remain. Missing values in other variables were not imputed.

## 6. Statistical Analysis and Main Results

### 6.1 Average Measurements by Species

The average biomass for each species is:

| Species | Average Biomass |
|---|---:|
| Cedrus atlantica | 2.74 |
| Juniperus oxycedrus | 1.37 |
| Olea europaea | 2.83 |
| Pinus halepensis | 3.38 |
| Quercus ilex | 5.29 |

*Quercus ilex* presents the highest average biomass (5.29), while *Juniperus oxycedrus* presents the lowest (1.37).

Regarding plant height, *Quercus ilex* also has the highest average (52.38).

### 6.2 Average Measurements by Site

The average biomass by observation site is:

| Site | Average Biomass |
|---|---:|
| Site A | 2.48 |
| Site B | 3.63 |
| Site C | 3.73 |
| Site D | 2.61 |

Site C presents the highest average biomass (3.73), while Site A presents the lowest (2.48).

### 6.3 Correlation Analysis

The following correlation coefficients were obtained:

| Variables | Correlation Coefficient | Interpretation |
|---|---:|---|
| Temperature and Height | 0.104 | Very weak positive correlation |
| Rainfall and Biomass | -0.054 | Very weak negative correlation |
| Leaf Area and Biomass | 0.857 | Strong positive correlation |

**Main observations:**

- Temperature and plant height show a very weak positive linear relationship.
- Rainfall and biomass show a very weak negative linear relationship.
- Leaf area and biomass show a strong positive linear relationship.

These results suggest that leaf area has the strongest linear association with biomass among the relationships investigated.

Correlation indicates association, not causation.

## 7. Data Visualizations

Five graphical representations were generated and saved in the `figures/` directory:

1. **average_biomass_by_species.png** – Bar chart comparing average biomass across plant species.
2. **average_biomass_by_site.png** – Bar chart comparing average biomass across observation sites.
3. **temperature_vs_height.png** – Scatter plot showing the relationship between temperature and plant height.
4. **rainfall_vs_biomass.png** – Scatter plot showing the relationship between rainfall and biomass.
5. **leaf_area_vs_biomass.png** – Scatter plot showing the relationship between leaf area and biomass.

## 8. How to Run the Project

### Requirements

Python and the following libraries are required:

```bash
pip install pandas numpy matplotlib jupyter
```

### Execution

1. Clone the repository.
2. Open the project directory.
3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `notebooks/anlyse.ipynb`.
5. Execute all cells from beginning to end to reproduce the analysis and visualizations.

## 9. Reproducibility and Version Control

Git and GitHub are used to track the development of the project.

The repository contains multiple commits documenting the different stages of development, including data importation, cleaning, statistical analysis, visualization, and documentation.

The Jupyter Notebook provides the code and explanations necessary to reproduce the analysis.

## 10. Conclusion

This project demonstrates the application of Python tools for biological data analysis.

The statistical analysis revealed differences in plant characteristics across species and observation sites. Among the investigated relationships, leaf area and biomass showed the strongest positive correlation.

The visualizations provide a clearer understanding of the dataset and help identify patterns and relationships between biological and environmental variables.

