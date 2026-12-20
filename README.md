# Chicago Crime Analysis

An analysis of 8.7 million crimes reported in Chicago from 2001 to 2026, combined with census data on income and hardship. We answered ten questions with pandas, then compared pandas and Spark on speed and memory.

A class project by **Patrick Wooden** and **Tristan Loiselle**.

**[Open the notebook](chicago_crime_analysis.ipynb)**

## Findings

| # | Question | Answer |
|---|---|---|
| 1 | What percentage of crimes end in an arrest? | 24.9% overall. Prostitution (99.6%) and narcotics (99.3%) are among the highest. |
| 2 | Which wards have the most crime and the highest arrest rates? | Ward 28 is first in both: 368,601 crimes and a 39.6% arrest rate. |
| 3 | How has crime changed over time? | Down 51.0% from 2001 to 2025. The biggest one-year drop was 2019 to 2020. |
| 4 | What share of crimes are domestic? | 17.3%. Austin has the most, with 104,390. |
| 5 | Is income related to the number of crimes in a community? | Almost no linear relationship (r = -0.01, 2008–2012). |
| 6 | What is the most common crime? | Theft, with 1,845,053 reports. |
| 7 | Which crimes increased and decreased the most from 2001 to 2025? | Weapons violations rose by 1,167. Battery fell by 50,794. |
| 8 | How many assaults and batteries took place at a residence? | 413,867 (19.07%). |
| 9 | Which community has the least crime? | Edison Park, with 8,085. |
| 10 | What hour do most crimes happen? | The midnight hour, with 510,901. |

### Crime over time
![Line chart of reported crimes per year, 2001 to 2025](images/crimes_per_year.png)

### Income and crime
![Scatter plot of per capita income and number of crimes by community](images/income_vs_crime.png)

### Arrest rate by crime type
![Bar chart of arrest rate by crime type](images/arrest_rates.png)

The other charts are in the notebook and in [`images/`](images).

### Things to keep in mind

- The data only includes **reported** crimes.
- 2026 is incomplete, so it is left out of the yearly trend.
- 7.1% of crimes have no ward recorded and are left out of Question 2.
- Questions 2, 4, 5 and 9 use crime counts, not rates per person, so areas with more people can rank higher.
- Question 8 counts only locations recorded as `RESIDENCE`. Apartments are a separate category and are not included.
- About a third of the crimes in the midnight hour are recorded at exactly 12:00 AM, so some may be crimes with an unknown time.

## pandas vs. Spark

Both libraries loaded, filtered and averaged the same two files in Google Colab.

| Dataset | Step | pandas time (s) | Spark time (s) | pandas memory (MB) | Spark memory (MB) |
|---|---|---:|---:|---:|---:|
| Crimes | Load | 80.09 | 67.53 | 4175.60 | 203.12 |
| Crimes | Filter | 0.31 | 30.74 | 0.92 | 5.58 |
| Crimes | Average | 0.01 | 30.24 | 0.12 | 7.91 |
| Census | Load | 0.00 | 0.66 | 0.01 | 9.30 |
| Census | Filter | 0.00 | 0.43 | 0.00 | 3.73 |
| Census | Average | 0.00 | 0.65 | 0.01 | 3.75 |

Once the crimes file was loaded, pandas filtered and averaged it in under a second, while Spark took about 30 seconds per step. pandas keeps the whole file in memory, but Spark reads the file again for each step. The trade-off is memory: loading the crimes file took about 4,176 MB in pandas and 203 MB in Spark.

Times and memory change from run to run. Spark loaded the crimes file faster in this run, but pandas was faster in an earlier one (54.78 vs. 72.19 seconds), so neither is a clear winner for loading.

## Database design

The crimes data as an entity relationship diagram in third normal form:

![Entity relationship diagram with Reported_Crime, Crime_Type, Location_Type and Beat tables](images/erd.png)

## How to run it

1. Download both datasets as CSV files from the Chicago Data Portal:
   - [Crimes - 2001 to Present](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2) (over 2 GB). Name it `export.csv`.
   - [Census Data - Selected socioeconomic indicators in Chicago, 2008–2012](https://data.cityofchicago.org/Health-Human-Services/Census-Data-Selected-socioeconomic-indicators-in-C/kn9c-c2s2). Name it `Census.csv`.
2. Upload both to the main folder of your Google Drive.
3. Open `chicago_crime_analysis.ipynb` in [Google Colab](https://colab.research.google.com/) and run the cells in order.
4. Restart the session before running the last two cells, which measure memory.

The crimes data is updated regularly, so a new download will give slightly different numbers.

To run it outside Colab, install the libraries with `pip install -r requirements.txt` (Spark also needs Java), remove the two Google Drive lines from the first cell, and change the file paths.

## Files

| File | What it is |
|---|---|
| `chicago_crime_analysis.ipynb` | All the code, tables and charts |
| `images/` | The charts and the ERD |
| `requirements.txt` | Python libraries used |
