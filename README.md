# ECO346 – Assignment 4
## Mapping Food Insecurity in Pakistan

**Registration Number:** 085  
**Focus District:** Matiari, Sindh

## Introduction

The purpose of this assignment is to study food insecurity in Pakistan using household survey data. The analysis calculates food insecurity at district and provincial levels and presents the results through maps and charts. Matiari district was selected as the focus district.

## Question 1: District-Level Food Insecurity

The focus district was selected using the given registration number formula:

`k = ((85 - 1) % 126) + 1 = 85`

According to the district codes file, district number 85 is Matiari, Sindh, with district code 316.

The household dataset contains 19,556 observations and 109 columns. The district codes file contains 126 districts, while the geographical map contains 133 map units.

For the analysis, observations with missing FIES scores were removed. A household was classified as food insecure when its FIES raw score was 4 or higher.

The food insecurity share was calculated using household weights:

`Food Insecurity Share = (Weighted Food Insecure Households / Total Valid Household Weights) × 100`

The results were joined with the district map. Food insecurity estimates were matched for 126 districts, while 7 map units had no matching data.

**Matiari Results:**
- District: Matiari
- Province: Sindh
- District Code: 316
- Food Insecurity Share: 20.36%
- Valid Households: 75
- Total Households in File: 80

Figure 1 shows the food insecurity share across districts in Pakistan, with Matiari highlighted.

## Question 2: Quantile and Fisher-Jenks Classification

Two classification methods were used to compare food insecurity across districts:

**1. Quantile Classification**

Quantile divides districts into five groups with nearly equal numbers of districts. It makes it easier to compare the relative position of districts.

**2. Fisher-Jenks Classification**

Fisher-Jenks groups districts according to their natural differences. It tries to keep similar values in the same class and separate values that are different.

The calculated class break values were:

**Quantile Breaks:**
- 6.37%
- 9.72%
- 14.33%
- 21.06%
- 58.78%

**Fisher-Jenks Breaks:**
- 7.49%
- 14.80%
- 23.03%
- 31.97%
- 58.78%

There were 7 districts with fewer than 50 households in the file.

Fisher-Jenks is useful because it shows natural differences between districts more clearly. Quantile is useful for comparing the relative position of districts, but it may place districts with quite different values in the same group.

Figure 4 presents both classification maps for comparison.

## Question 3: Provincial Food Insecurity

Food insecurity was also calculated at the provincial level using household weights. The results were:

| Province Code | Food Insecurity Share |
|---|---:|
| 1 | 8.96% |
| 2 | 12.73% |
| 3 | 13.85% |
| 4 | 20.89% |

These estimates are based on weighted household data.

The provincial map presents the distribution of food insecurity across the provinces.

For the comparison with Matiari, the weighted food insecurity share for Sindh was 13.85%, while Matiari's share was 20.36%.

The difference was:

`20.36 - 13.85 = 6.51 percentage points`

This shows that food insecurity in Matiari was 6.51 percentage points higher than the weighted Sindh provincial estimate.

Figure 5 shows provincial food insecurity, and Figure 6 compares Matiari with Sindh.

## Question 4: Focus District – Matiari

Matiari has a food insecurity share of **20.36%**, calculated from 75 valid households out of 80 households in the file.

- Quantile Classification: Class 4
- Fisher-Jenks Classification: Class 3
- Total Households in File: 80
- Valid Households Used: 75

The estimate provides information about food insecurity in Matiari. However, the number of valid households is relatively small, so the result should be interpreted with some caution.

## Question 5: Critique and Redesign

The original quantile map has some limitations. It divides districts into groups with nearly equal numbers, even when the differences in food insecurity values are not equal. It also hides the exact percentage of each district. In addition, districts with different sample sizes may appear equally reliable.

To improve the presentation, a redesigned horizontal bar chart was created. It shows district food insecurity percentages in sorted order and highlights Matiari in a different colour. It also displays the household count for each district.

This chart makes it easier to compare exact values and identify districts with smaller samples. However, it does not show the geographical location of districts. Therefore, the original map is still useful for understanding the spatial distribution of food insecurity.

Figure 7 presents the redesigned district comparison chart.

## Additional Figures

- **Figure 1:** Food Insecurity Map by District in Pakistan
- **Figure 2:** Province Comparison of Average District Food Insecurity
- **Figure 3:** Matiari Compared with Sindh District Average
- **Figure 4:** Quantile and Fisher-Jenks Classification Maps
- **Figure 5:** Provincial Food Insecurity Map
- **Figure 6:** Matiari Compared with Sindh Provincial Estimate
- **Figure 7:** Redesigned District Comparison Chart

## Tools and Libraries Used

The following tools and libraries were used:

- Python
- Google Colab
- Pandas
- GeoPandas
- Matplotlib
- NumPy
- Requests

## Conclusion

This assignment examined food insecurity in Pakistan at district and provincial levels. The results show that Matiari has a food insecurity share of 20.36%, which is higher than the weighted Sindh provincial estimate of 13.85%.

The maps and charts helped compare districts and provinces. Different classification methods also showed how the presentation of geographical data can affect interpretation. Overall, the analysis provides a better understanding of food insecurity patterns in Pakistan.
