# CGM Analysis using traditional metrics
Author: Qi Wang, Siyu Zhang, Chenkun Wang, Vincent Tan

## Summary
Continuous Glucose Monitoring produces huge amounts of data, 1 line of data every 5 mins, 288 lines of data per day. How to summarize, present, and interpret this data becomes challenging. These codes provide the traditional metrics like Time in Range (TIR) for example.

### Input data
The script reads the first three sheets of Data/CGM_Insulin.xlsx and combines them. Each sheet is expected to contain these columns in this order:

Column	Description
SUBJID2	Unique subject identifier. The original analysis included 12 subjects.
LBDTC	CGM reading timestamp in UTC, formatted yyyy-mm-ddThh:mm:ss.
LBDY	Study day relative to treatment initiation. If no treatment is used, a baseline date can serve as the reference.
CGM_mg_dL.r	CGM glucose reading in mg/dL.
The script keeps observations in positive study weeks. It defines a week as 7 study days and a month as 30 study days, rather than a calendar month.

#### Requirements
Install the R packages used by the script:

r
content_copy
install.packages(c("readxl", "tidyverse", "ggplot2", "gridExtra"))

##### Calculated measures

Time in range (TIR): Percentage of observed readings from 70 to 180 mg/dL, inclusive.
Time below range (TBR): Percentage of observed readings below 54 mg/dL.
Mean glucose: Average observed reading in mg/dL.
Glucose SD: Standard deviation of observed readings.
Glucose CV: SD divided by mean glucose; reported as a ratio, not a percentage.
