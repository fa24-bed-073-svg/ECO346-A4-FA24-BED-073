# ECO346-A4-FA24-BED-073

**Course:** ECO346 – Data Visualization  
**University:** COMSATS University Islamabad, Lahore Campus  
**Department:** Economics  
**Registration Number:** FA24-BED-073  
**Focus District:** Hyderabad, Sindh  
**Dataset:** PSLM 2019–20

---

## 1. Introduction

This assignment analyzes household food insecurity across Pakistan using the Pakistan Social and Living Standards Measurement Survey (PSLM) 2019–20 data.

The main objective is to calculate survey-weighted food insecurity shares at district and provincial levels, visualize geographical differences, compare classification methods, and evaluate the reliability of district-level estimates.

A household is classified as food insecure when its `fies_raw` value is greater than or equal to 4. Households with missing `fies_raw` values are excluded from food insecurity share calculations.

The household survey weight used in the analysis is `hhweight`.

## 2. Data Sources

All datasets were read directly from the course GitHub repository:

- Household data: `pslm_hh_subset.csv`
- District boundaries: `pak_districts_pslm2019.gpkg`
- District codes: `pslm2019_district_codes.csv`

Source repository:  
https://github.com/rafi-amiruddin/DVTE

## 3. District-Level Analysis

The survey-weighted food insecurity share was calculated for each of the 126 surveyed districts.

The weighted share was calculated as:

\[
\text{Food Insecurity Share} =
\frac{\sum (FoodInsecure_i \times hhweight_i)}
{\sum hhweight_i}
\]

where:

- `FoodInsecure = 1` if `fies_raw >= 4`.
- `FoodInsecure = 0` if `fies_raw < 4`.

Households with missing food insecurity scores were excluded from both the numerator and denominator.

The district analysis identified 126 map units with survey values out of 133 total map units. Seven units had no survey values: five districts in Balochistan, Azad Jammu and Kashmir, and Gilgit-Baltistan.

## 4. Quantile and Fisher-Jenks Classification

Two classification methods were used to create district-level food insecurity maps:

1. **Quantile Classification:** Divides districts into five classes containing approximately equal numbers of districts.
2. **Fisher-Jenks Classification:** Groups districts to minimize within-class variation and maximize differences between classes.

Both maps use the same colour palette to make visual comparison easier.

The classification methods can produce different results because Quantile classification focuses on the number of districts in each group, whereas Fisher-Jenks focuses on similarities and differences in their food insecurity values.

The maps also identify districts with fewer than 50 households because their estimates should be interpreted cautiously.

## 5. Provincial-Level Analysis

Districts were combined into provinces using the `pslm_prov` variable. Islamabad was grouped with Punjab according to the assignment instructions.

The provincial weighted food insecurity results were:

| Province Code | Households | Food Insecurity Share |
|---|---:|---:|
| 1 | 3,467 | 9.0% |
| 2 | 9,338 | 12.7% |
| 3 | 4,255 | 13.8% |
| 4 | 1,879 | 20.9% |

The provincial map provides a broader overview but hides differences between districts within the same province.

For example, Awaran has a district-level food insecurity share of 58.8%, whereas its provincial average is 20
