# ValleyCast

Data and processing notebook for building Valley Fever (coccidioidomycosis) case rates alongside environmental covariates for California Central Valley counties.

## Contents

- `Case Rate & Environmental Data/VF+EnvironmentalData_Processsing_Aggregate.ipynb`: main notebook that cleans, aligns, and aggregates datasets into county-level monthly features.
- `Case Rate & Environmental Data/AggregateData/`: monthly aggregate features by county (currently Fresno and Kern).
- `Case Rate & Environmental Data/VFCases/`: monthly Valley Fever case counts (2000-2015) from the Valley Fever case data repository.
- `Case Rate & Environmental Data/Population/`: county population estimates (2000-2015) used to compute case rates.
- `Case Rate & Environmental Data/AirQuality/`: daily AQI and PM2.5/PM10 datasets (2000-2015).
- `Case Rate & Environmental Data/CALFIRE/`: CAL FIRE wildland incident reports (2007-2018 and 2019-current) with supporting docs.
- `Case Rate & Environmental Data/Precipitation/`: monthly precipitation by county (2008-2015).
- `Case Rate & Environmental Data/Wind/`: monthly wind metrics by county (2008-2015).
- `Case Rate & Environmental Data/Earthquake/`: monthly earthquake counts by magnitude bin (2000-2022).
- `Case Rate & Environmental Data/Fungicide/`: monthly fungicide application totals (2000-2022).
- `Case Rate & Environmental Data/Rodent_Related/`: county rodent-related records and request docs (2008-2015).

## Aggregate datasets

`Case Rate & Environmental Data/AggregateData/Fresno_Aggregate.csv` and `Case Rate & Environmental Data/AggregateData/Kern_Aggregate.csv` contain a unified monthly feature set with columns such as:

- `Year-Month`
- `VFRate`
- `FIRE_Acres_Burned`
- `PRECIP`
- `WIND_EventCount`, `WIND_AvgMPH`, `WIND_RunMiles`
- `AQI_PM25`, `AQI_PM10`
- `EARTHQUAKE_Total`
- `PESTICIDE_Total`

## Data sources (as referenced in the notebook)

- Valley Fever case data: https://github.com/valleyfever/valleyfevercasedata
- Population estimates: https://www.census.gov (intercensal county estimates)
- Air quality: https://www.epa.gov/outdoor-air-quality-data/download-daily-data
- CAL FIRE incident data: https://www.fire.ca.gov
- Weather station data (wind, precipitation): CIMIS
- Earthquake data: USGS

## Notes

- The notebook `PATH` is set to `Case Rate & Environmental Data/` for local execution from the repo root.
- Date coverage varies by dataset; see the filenames and the notebook sections for exact ranges and filtering choices.

## How to reproduce

1. Open `Case Rate & Environmental Data/VF+EnvironmentalData_Processsing_Aggregate.ipynb`.
2. Confirm `PATH = 'Case Rate & Environmental Data/'` near the top matches your repo location.
3. Run all cells to regenerate the aggregate datasets in `Case Rate & Environmental Data/AggregateData/`.
