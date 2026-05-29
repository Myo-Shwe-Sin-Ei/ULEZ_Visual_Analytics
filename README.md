ULEZ from COVID-19 Effects
A Visual Analytics Investigation of London Air Quality Policy (2017-2024)
================================================================================


1. OVERVIEW
--------------------------------------------------------------------------------
This project uses visual analytics to disentangle the air quality effects of
London's Ultra Low Emission Zone (ULEZ) from those of the COVID-19 lockdowns,
whose timelines overlap. Because both events reduced traffic and pollution at
similar times, statistical year-over-year comparisons alone cannot separate the
two; the analysis relies on temporal, spatial, and categorical visualisations to
isolate the policy signal. The focus pollutant is nitrogen dioxide (NO2),
London's main pollutant, with PM2.5 and PM10 examined for contrast.

ULEZ timeline:
    - Central London launch  : April 2019
    - Inner London expansion : October 2021
    - Outer London expansion : August 2023

Research questions:
    1. Can air quality improvements from 2019-2024 be attributed to ULEZ policy
       or to the COVID-19 lockdowns?
    2. Does ULEZ effectiveness vary by location type, validating the policy's
       traffic-targeting goal?
    3. How did NO2, PM2.5, and PM10 respond differently to the policy?


--------------------------------------------------------------------------------
2. DATA
--------------------------------------------------------------------------------
- Source   : DEFRA UK-AIR (uk-air.defra.gov.uk) monitoring network.
- Records  : 65,532
- Coverage : 2017-2024.
- Sites    : 13 monitoring stations across 7 of London's 32 boroughs, grouped
             into site types (Urban Traffic, Urban Background, Urban Industrial,
             Suburban Background).
- Pollutants : NO2 (primary focus), PM2.5, PM10.

Reference benchmark: WHO NO2 guideline of 10 ug/m3.

Distribution note: All three pollutants are strongly right-skewed with extended
tails (episodic extreme values). Means were used rather than medians for trend
analysis to retain the full pollution signal.
    NO2   - mean 28,   median 25 ug/m3
    PM10  - mean 17.1, median 14 ug/m3
    PM2.5 - mean 9.3,  median 7  ug/m3


--------------------------------------------------------------------------------
3. ANALYTICAL WORKFLOW
--------------------------------------------------------------------------------
Overview dataset -> extract / clean -> exploratory analysis -> define time
periods + frame research questions -> build visualisations (bar charts, time
series, temporal overview, calendar heatmaps, waterfall, site/station heatmaps)
-> interpret on findings.


--------------------------------------------------------------------------------
4. VISUALISATIONS
--------------------------------------------------------------------------------
Fig 1  Analytical workflow.
Fig 2  Pollutant distributions (skew, mean vs median).
Fig 3  Monthly pollutant concentrations 2017-2024 with policy-event and lockdown
       markers and the WHO NO2 guideline line.
Fig 4  Daily concentration calendar heatmaps (day x year) per pollutant.
Fig 5  Waterfall analysis decomposing NO2 reduction into ULEZ vs COVID effects.
Fig 6  NO2 by site type and period (validates traffic targeting).
Fig 7  Weekday vs weekend pollution by station.
Fig 8  NO2 seasonal/spatial patterns by station.
Fig 9  Yearly average pollutant concentrations heatmap (multi-pollutant compare).
Fig 10 Yearly average pollutant concentrations by station.


--------------------------------------------------------------------------------
5. KEY RESULTS
--------------------------------------------------------------------------------
RQ1 - ULEZ vs COVID (waterfall decomposition):
    - ULEZ-only period (Apr 2019 - Feb 2020): NO2 fell 36.7 -> 29.4 ug/m3, a
      7.3 ug/m3 (~20%) reduction BEFORE COVID.
    - COVID lockdowns added a further 5.4 ug/m3 reduction.
    - Attribution: ULEZ 57% vs COVID 43% of the combined reduction.
    - First lockdown saw the sharpest single drop (~37 -> 18 ug/m3, ~53%).
    - Post-COVID NO2 stabilised ~23.1 ug/m3 (37% below baseline) without
      rebounding as traffic returned -> effects are structural, not temporary.
    - NO2 still ~2.3x the WHO guideline (10 ug/m3).

RQ2 - Location type (policy validation):
    - Urban Traffic sites fell 45.5 -> 26.8 ug/m3 (-41%), far more than
      background sites (~25%). Uniform meteorological effects would have produced
      similar reductions across site types -> confirms ULEZ targeted traffic.
    - Equity: gap between most-polluted (urban traffic) and least-polluted
      (suburban background) sites narrowed from 24 -> 11 ug/m3.
    - Weekly patterns: NO2 elevated on weekdays (e.g. Camden Kerbside 42.6 vs
      34.4 ug/m3), confirming traffic dominance; PM2.5 showed negligible (or
      reversed) weekday signal, indicating non-traffic sources.
    - Spatial inequality: Camden Kerbside ~40 ug/m3 vs Eltham ~15 ug/m3; even
      the cleanest station exceeds the WHO NO2 guideline.

RQ3 - Pollutant responses (2017-2024 reductions):
    - NO2   : 43% (37.3 -> 21.2 ug/m3)
    - PM2.5 : 36% (11.9 -> 7.6 ug/m3)
    - PM10  : 24% (19.9 -> 15.1 ug/m3)
    - ULEZ strongly targets exhaust-driven NO2 but has limited direct impact on
      PM. By 2024, 7 of 10 sites met the WHO PM10 guideline (<15 ug/m3); no site
      met the NO2 guideline.


--------------------------------------------------------------------------------
6. FINDINGS
--------------------------------------------------------------------------------
1. ULEZ reduced NO2 ~20% independently before COVID and accounted for 57% of the
   overall reduction; effects persisted post-pandemic (37% below baseline).
2. Traffic sites fell 41% vs ~25% at background sites, validating the policy's
   targeting; weekday/weekend contrasts confirm NO2's traffic dependence and
   PM2.5's lack of it; environmental equity improved.
3. Pollutant responses diverged (NO2 43%, PM2.5 36%, PM10 24%): ULEZ is
   effective for exhaust emissions but insufficient for PM, which needs further
   targeted intervention.


--------------------------------------------------------------------------------
7. CRITICAL REFLECTION
--------------------------------------------------------------------------------
Why visual analytics: The waterfall chart decomposed effects that year-over-year
statistics would blend; the calendar heatmap exposed the March 2020 discontinuity
and confirmed the data was not season-biased; the multi-pollutant heatmap surfaced
divergent trends hard to spot in tables.

Unexpected discoveries:
    - PM2.5's negligible (sometimes reversed) weekday signal -> residential
      sources (domestic heating, wood burning) outside ULEZ's reach.
    - PM10 stagnation at Ealing Horn Lane (industrial), invisible in citywide
      averages -> need for site-specific intervention.
    - April 2020 PM10 spike attributed to Saharan dust -> external events can
      override policy effects.


--------------------------------------------------------------------------------
8. LIMITATIONS
--------------------------------------------------------------------------------
- Only 13 sites across 7 of 32 boroughs; outer London under-represented.
- Station clustering in inner/central London prevented choropleth mapping or
  spatial interpolation.
- Some stations lack complete 2017-2024 coverage.
- PM source attribution is inferential (no chemical speciation data).


--------------------------------------------------------------------------------
9. POLICY IMPLICATIONS & GENERALISABILITY
--------------------------------------------------------------------------------
- NO2 remains above WHO guidelines -> complementary measures needed (fleet
  modernisation, heating regulation, industrial controls).
- PM2.5's regional character requires national coordination beyond transport
  policy.
- Location-specific anomalies (e.g. Ealing Horn Lane) need targeted rather than
  blanket interventions.
- The temporal-decomposition approach is a transferable template for other
  cities evaluating low-emission zones; larger networks would need aggregation
  and dashboard strategies to stay interpretable.


--------------------------------------------------------------------------------
10. REFERENCES
--------------------------------------------------------------------------------
[1] World Health Organization (2021). WHO global air quality guidelines: PM2.5,
    PM10, ozone, nitrogen dioxide, sulphur dioxide and carbon monoxide.
[2] Harrison, R.M. et al. (2021). Non-exhaust vehicle emissions of particulate
    matter and VOC from road traffic: A review. Atmospheric Environment, 262.
    doi:10.1016/j.atmosenv.2021.118592.
[3] Munir, S. et al. (2021). Changes in Air Quality Associated with Mobility
    Trends and Meteorological Conditions during COVID-19 Lockdown in Northern
    England, UK. Atmosphere, 12(4). doi:10.3390/atmos12040504.
[4] Shi, Z. et al. (2021). Abrupt but smaller than expected changes in surface
    air quality attributable to COVID-19 lockdowns. Science Advances, 7(3).
    doi:10.1126/sciadv.abd6696.
[5] DEFRA (n.d.). UK-AIR Information. https://uk-air.defra.gov.uk/data/data_selector.
[6] London City Hall (2020). Central London ULEZ - Ten Month Report.
