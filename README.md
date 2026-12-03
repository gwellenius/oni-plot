# Relative Oceanic Niño Index charts

Interactive charts of NOAA's Relative Oceanic Niño Index (RONI), the measure NOAA now uses to monitor El Niño and La Niña. RONI is the Niño 3.4 sea-surface temperature anomaly minus the average anomaly across the tropics (20°N–20°S), rescaled to the same spread as the traditional Oceanic Niño Index (ONI). Removing tropics-wide warming keeps recent events comparable with earlier ones.

- `index.html`: the home page, with links to both charts
- `oni-time-series.html`: the RONI for every season from 1950 to the present, with El Niño and La Niña episodes colored
- `el-nino-events-compared.html`: each El Niño episode on a shared time axis, so you can compare them; a switch shows the episodes under RONI (default) or the traditional ONI
- `roni_data.csv`: the seasonal RONI values used in both charts (columns: season, year, roni)
- `oni_data.csv`: the seasonal traditional ONI values, used for comparison in the El Niño events chart (columns: season, year, oni)

All three pages share a navigation bar at the top. Each page is self-contained, with its data built in, so it opens straight in a web browser with nothing to install. (The chart file names still say "oni" so that existing links keep working.)

**Data:** NOAA Climate Prediction Center, RONI (ERSSTv6, 1991–2020 base period)
(<https://www.cpc.ncep.noaa.gov/data/indices/RONI.ascii.txt>), and ONI (ERSSTv5; <https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt>), through September–November 2026, downloaded 3 December 2026. The most recent values are preliminary and may be revised for up to two months.

Greg Wellenius, BUSPH Center for Climate and Health
