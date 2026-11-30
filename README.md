## Project Contributors

| Student ID | Name                        | GitHub username |
|------------|-----------------------------|-----------------|
| s254137    | Lily-Rose Borgne            | Razorgaist      |
| s263753    | Shirley Lois Gundugollu     | Shirleylois256  |
| s263499    | Petros Gioutsos             | PetrosGioutsos  |
| s263740    | Ana Valeria Garcia Lartigue | AnaValeriaG01   |
| s263483    | Grete Paat                  | grepato         |

Group 8 final project for the DTU course R for Bio Data Science (22160).

## Presentation

*Add the direct link to the presentation here once it is in `doc/`, e.g. via raw.githack.com.*

## Biological question

**Do measles immunization and stunting prevalence, as a marker of chronic undernutrition, correlate with under-five mortality?**

Countries with higher measles vaccine coverage should in theory have lower under-five mortality. However, child mortality is also driven by nutritional and developmental conditions (Black et al., 2013; doi: [10.1016/S0140-6736(13)60937-X](https://doi.org/10.1016/s0140-6736%2813%2960937-x)). We therefore study measles vaccination coverage together with stunting prevalence, a marker of chronic undernutrition, using WHO data for countries worldwide.

## Data

The data is not stored in this repository. `R/01_load.qmd` downloads a zip file with the three WHO datasets from Google Drive into `data/_raw/` and extracts it, so no manual download is needed. The original sources are the WHO Global Health Observatory pages linked below.

### 1) Measles immunization coverage

[Link to dataset](https://www.who.int/data/gho/data/indicators/indicator-details/GHO/measles-containing-vaccine-first-dose-%28mcv1%29-immunization-coverage-among-1-year-olds-%28-%29)

Percentage of 1-year-olds who have received the first dose of a measles-containing vaccine (MCV1), per country and year. 5,051 rows x 34 columns, 2000-2025.

### 2) Under-five mortality

[Link to dataset](https://www.who.int/data/gho/data/indicators/indicator-details/GHO/under-five-mortality-rate-%28probability-of-dying-by-age-5-per-1000-live-births%29)

Probability of dying before age 5, per 1,000 live births, per country, year and sex. 39,345 rows x 34 columns, 1931-2024.

### 3) Stunting prevalence

[Link to dataset](https://www.who.int/data/gho/data/indicators/indicator-details/GHO/gho-jme-country-children-aged-5-years-stunted-%28-height-for-age--2-sd%29)

Percentage of children under 5 whose height-for-age is more than 2 standard deviations below the WHO Child Growth Standards median, a marker of chronic undernutrition. The estimates come from national surveys, so most countries only have data for some years. 1,130 rows x 34 columns, 1983-2024.

## Data processing and analysis

-   **Cleaning (`02_clean.qmd`):** keep the country code, country name, WHO region, year and indicator value; keep only "Both sexes" for mortality; extract the numeric estimate from `Value` with stringr where it also contains an interval, e.g. "1.3 $$0.6-2.8$$".
-   **Augmenting (`03_data_aug.qmd`):** join the three datasets on ISO3 country code and year. The inner join keeps the 847 country-years (159 countries, 2000-2024) with all three indicators; the left join keeps every country-year with measles data.
-   **Description (`04_data_description.qmd`):** data coverage, overlap between the datasets, country medians per WHO region, and a PCA on country averages for 2010-2024.
-   **Linear regression (`05_regression_model.qmd`):** `lm(mortality_rate ~ measles_coverage + stunting_prevalence)` on the inner-joined data.

## Project structure

```         
data/      raw and processed data (not on GitHub)
R/         00_all.qmd and the analysis steps 01-05
results/   rendered HTML reports and plots
doc/       presentation
```

## How to run

Open the project in RStudio and render `R/00_all.qmd`. It renders each step to `results/` and combines all steps in `results/00_all.html`. Settings shared by all documents are in `R/_quarto.yml`.

## Declaration of AI Use

*To be written by the whole group, covering everyone's use of AI during the project:*

-   **Tools:** Claude Sonnet 5.5
-   **Purpose:** The LLM was used for helping with the implementation of title, subtitle, and caption for the "06_regression_model" plot
-   **Scope:** Limited to the visualization code for the mortality forest plot (title, subtitle, caption)
-   **Verification:** Visual confirmation of the plot by the group members
-   **Impact:** Aesthetic impact only, improving the plot visualization
