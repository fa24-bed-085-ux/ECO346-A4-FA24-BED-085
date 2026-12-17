# ECO346 – Assignment 4
## Mapping Food Insecurity in Pakistan

**Registration Number:** 085  
**Focus District:** Matiari  
**Province:** Sindh  
**Semester:** Fall 2026

## Introduction

In this assignment, I used Python to study food insecurity in different districts of Pakistan. I used household survey data and district boundaries to calculate food insecurity shares and create maps.

My focus district is Matiari, selected using my registration number.

## Question 1: Mapping Food Insecurity

### 1. Selecting the Focus District

I selected my focus district using the given formula:

`k = ((N - 1) % 126) + 1`

For registration number 085:

`k = 85`

My selected district is **Matiari**, with district code **316**, in Sindh.

### 2. Data Preparation

I loaded three datasets:

- Household survey data
- District code data
- Pakistan district boundary map

The household dataset contained 19,556 rows and 109 columns. The district code dataset contained 126 districts, while the map dataset contained 133 map units.

### 3. Calculating Food Insecurity

I used the FIES score to identify food-insecure households. A household was considered food insecure if its FIES score was 4 or more.

I excluded missing FIES values and used household weights to calculate the food insecurity percentage.

The calculation was completed for all **126 districts**.

### 4. Joining Data with the Map

I joined the calculated district results with the Pakistan district map using `dist_code`.

The results were:

- Total map units: 133
- Matched districts: 126
- Unmatched map units: 7

### 5. Focus District Results

My focus district is Matiari.

| Detail | Result |
|---|---:|
| District | Matiari |
| Province | Sindh |
| District Code | 316 |
| Food Insecurity Share | 20.36% |
| Valid Households | 75 |

**Figure 1: Food Insecurity Share by District in Pakistan**

## Question 2: Two Classifications, Two Stories

### 1. Quantile Classification

I used Quantile classification with five classes. It divides districts into groups with nearly equal numbers of districts.

The class break values were:

1. 6.37%
2. 9.72%
3. 14.33%
4. 21.06%
5. 58.78%

### 2. Fisher-Jenks Classification

I also used Fisher-Jenks classification with five classes. It groups districts according to their natural differences in food insecurity values.

The class break values were:

1. 7.49%
2. 14.80%
3. 23.03%
4. 31.97%
5. 58.78%

### 3. Comparing Both Maps

The two maps look different because both classification methods use different class boundaries. Quantile creates groups with nearly equal numbers of districts, while Fisher-Jenks focuses on natural differences in the data.

I would prefer the Fisher-Jenks map because it shows the natural patterns of food insecurity more clearly.

**Figure 4: Quantile and Fisher-Jenks Classification Maps**

### 4. Small Sample Districts

I identified **7 districts** with fewer than 50 households. These districts should be interpreted carefully because their estimates are based on smaller samples.

## Question 3: Province Against District

### 1. Provincial Food Insecurity Shares

I calculated the weighted food insecurity share for each province.

| Province Code | Food Insecurity Share |
|---|---:|
| 1 | 8.96% |
| 2 | 12.73% |
| 3 | 13.85% |
| 4 | 20.89% |

**Figure 5: Food Insecurity Share by Province in Pakistan**

### 2. Matiari Compared with Sindh

I compared the food insecurity share of Matiari with the provincial estimate for Sindh.

| Area | Food Insecurity Share |
|---|---:|
| Matiari District | 20.36% |
| Sindh Province | 13.85% |
| Difference | 6.51 percentage points |

Matiari has a higher food insecurity share than the overall Sindh provincial estimate. The difference is 6.51 percentage points.

**Figure 6: Matiari vs Sindh Comparison**

## Additional Figures

**Figure 2: Average Food Insecurity Share by Province**

**Figure 3: Matiari vs Sindh Average Comparison**

## Tools and Libraries Used

- Python
- Google Colab
- Pandas
- GeoPandas
- Matplotlib
- NumPy
- Mapclassify

## Conclusion

In this assignment, I learned how to calculate food insecurity shares using household survey data and create district and provincial maps. I also compared Quantile and Fisher-Jenks classification methods.

My focus district, Matiari, has a food insecurity share of 20.36%, which is higher than the Sindh provincial estimate of 13.85%. This assignment helped me understand how data visualization can show differences between districts and provinces.
