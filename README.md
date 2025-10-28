# 📊 AHT-Analysis-with-Python-Pandas

# 📈 Data Analysis Key Findings
## The analysis successfully calculated Average Handling Time (AHT) and various AHT attainment metrics at overall, weekly, and monthly granularities.
## Outliers in monthly AHT attainment were identified and filtered using the Interquartile Range (IQR) method.
## Monthly performance statistics, including mean, standard deviation, Variability Spread Factor (VSF), Lower Specification Limit (LSS), and Upper Specification Limit (USS), were computed on the filtered data.
## New AHT targets and corresponding percentage reductions were calculated based on an employee's monthly AHT attainment relative to the monthly mean and calculated statistical limits.
## Employees were ranked monthly based on their AHT attainment, with a 'Reverse_PerformanceRank' assigned where lower ranks indicate higher attainment.
## All calculated metrics and targets were successfully merged back into a final DataFrame (df_final) for further use.
## Optional visualizations were included to show the trend of average monthly AHT attainment over time and the monthly distribution of AHT attainment using box plots.
# 🚀 Insights or Next Steps
## The calculated NewTarget and TargetReduction columns in the df_final DataFrame provide specific, data-driven goals for improving employee AHT attainment, especially for those performing below the monthly mean or calculated limits.
## The Reverse_PerformanceRank can be used to identify top performers and those who may require additional coaching or support to improve their AHT attainment.
