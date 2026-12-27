# Separating ULEZ from COVID-19: London Air Quality 2017-2024

London's Ultra Low Emission Zone (ULEZ) launched in April 2019, less than a year before the first COVID-19 lockdown. Both cut traffic, so their effects on air pollution overlap. This project uses visual analytics to separate them, focusing on nitrogen dioxide (NO2), with PM2.5 and PM10 for comparison.

**Main result:** NO2 fell by about 20% during the ULEZ-only period, before COVID-19. Of the combined ULEZ and COVID-19 reduction, 57% came in the ULEZ-only period and 43% during COVID-19.

Full paper: [ULEZ_Air_Policy.pdf](ULEZ_Air_Policy.pdf)

## Research questions

1. Can the air quality improvements be attributed to ULEZ or to the COVID-19 lockdowns?
2. Does the effect vary by location type, as a traffic policy should?
3. Did NO2, PM2.5 and PM10 respond differently?

## Data

65,532 daily readings from 13 London monitoring stations, 2017-2024, from [DEFRA UK-AIR](https://uk-air.defra.gov.uk/data/data_selector).

## Findings

### 1. NO2 fell before COVID-19, and stayed down afterwards

![Monthly NO2, PM10 and PM2.5 with ULEZ phases and lockdowns marked](figures/figure03_temporal_overview.png)

*Monthly average concentrations, with ULEZ phases (dashed lines) and lockdowns (shaded).*

![NO2 level in each period](figures/figure05_waterfall_no2.png)

*Average NO2 by period.*

- **ULEZ only:** 36.7 to 29.4 µg/m³, a drop of 7.3.
- **COVID-19:** a further drop of 5.4 µg/m³.
- **After COVID-19:** settled at about 23.1 µg/m³, 37% below the pre-ULEZ level, but still 2.3 times the WHO guideline of 10 µg/m³.

### 2. Traffic sites improved the most

![NO2 by site type and period](figures/figure06_no2_by_site_type.png)

*Average NO2 by site type and period.*

- NO2 at urban traffic sites fell 41% (45.5 to 26.8 µg/m³), compared with about 25% at suburban background sites.
- The gap between these two site types narrowed from 24 to 11 µg/m³.
- NO2 was higher on weekdays than weekends at every station, which points to traffic as the source.

### 3. NO2 fell more than particulates

![Yearly average concentration of each pollutant](figures/figure09_yearly_overall.png)

*Yearly average concentrations (µg/m³).*

| Pollutant | 2017 | 2024 | Change |
|---|---|---|---|
| NO2 | 37.3 | 21.2 | -43% |
| PM2.5 | 11.9 | 7.6 | -36% |
| PM10 | 19.9 | 15.1 | -24% |

PM2.5 showed almost no weekday effect, which suggests sources ULEZ does not reach, such as domestic heating.

## Limitations

- NO2 was already falling before ULEZ began, and fleet modernisation also played a part.
- There are only 13 stations, mostly in inner and central London, and some lack data for every year.
- The sources of PM2.5 and PM10 are inferred, not measured.

## Repository

| Path | Contents |
|---|---|
| `ULEZ_Air_Policy.pdf` | The paper |
| `figures/` | All 10 figures from the paper |
| `Figure Jupyter notebooks/00_Main_ULEZ_Air_Policy_Figures.ipynb` | Recreates Figures 2-10 |
| `Figure Jupyter notebooks/01` to `04` | Exploratory analysis and extra charts |

The notebooks use Python with pandas, NumPy, Matplotlib, seaborn and SciPy. They read `london_master_dataset.csv`, which is not included in this repository.

## Author

Myo Shwe Sin Ei, MSc Data Science, City St George's, University of London. Coursework for INM433 Visual Analytics.
