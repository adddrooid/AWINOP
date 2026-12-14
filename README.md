# AWINOP – mountain weather, snow and avalanche page

`AWINOP.html` is a single web page (no server, no build step). Open it in a modern browser with an internet connection. It combines a map with weather forecasts, snow data, the avalanche bulletin, ski resort status and webcams for a **valley** and a **top** location of the place or tour you click.

> **About the example images.** The screenshots in this file were generated with **sample data and fictional place names** ("Talort", "Gipfel Nord", "Sample Resort"), because the real services cannot be queried when documenting. The page looks the same with live data, but the numbers in the images are not real forecasts. Never use this page as the only basis for a decision in the mountains: read the official avalanche bulletin (SLF) and the official forecasts.

## Contents

1. [Using the page](#1-using-the-page)
2. [How the two forecast locations are chosen](#2-how-the-two-forecast-locations-are-chosen)
3. [Day buttons and weather symbols](#3-day-buttons-and-weather-symbols)
4. [The hourly forecast graphs](#4-the-hourly-forecast-graphs)
5. [The elevation chart](#5-the-elevation-chart)
6. [Avalanche bulletin and danger levels](#6-avalanche-bulletin-and-danger-levels)
7. [Map overlays](#7-map-overlays)
8. [Ski resorts, pistes and lifts](#8-ski-resorts-pistes-and-lifts)
9. [Webcams](#9-webcams)
10. [Caching and request limits](#10-caching-and-request-limits)
11. [Data sources](#11-data-sources)
12. [Known limits](#12-known-limits)

---

## 1. Using the page

![Overview](readme-images/01-overview.png)

| # | Item | What it is |
|---|------|-----------|
| 1 | **Map overlays** | Menu to switch map layers on and off (see [section 7](#7-map-overlays)). |
| 2 | **Selected ski tour** | The orange line is the ski tour or snowshoe route you clicked. |
| 3 | **Forecast location pins** | The two locations the forecast is for: the dark pin is the valley, the light pin is the top. |
| 4 | **Webcam marker** | Hover for a preview, click for a large view ([section 9](#9-webcams)). |
| 5 | **Ski resort** | Coloured dot with pistes and lifts around it ([section 8](#8-ski-resorts-pistes-and-lifts)). |
| 6 | **Day buttons** | Seven days: two days back, yesterday, today and four days ahead. Each shows symbol, temperature and precipitation for the top location (upper row) and the valley location. |
| 7 | **Elevation chart** | Terrain, snow, avalanche danger by altitude and weather levels ([section 5](#5-the-elevation-chart)). |
| 8 | **Avalanche problems** | Level badge, aspects and problem type from the bulletin ([section 6](#6-avalanche-bulletin-and-danger-levels)). |
| 9 | **Location card** | One card per forecast location, with its name (link to the MeteoSwiss forecast) and height. |
| 10 | **Hourly graphs** | Weather for the selected day ([section 4](#4-the-hourly-forecast-graphs)). |

**What a click does**

| You click… | Result |
|------------|--------|
| a ski tour / snowshoe route (layer on) | The route is selected. Its start (the lower end) is used to choose the two locations, and the elevation chart follows the route. |
| a resort dot | Locations are chosen at the resort; webcams from that resort are searched first. |
| anywhere else on the map | Valley and top locations are chosen around that spot. |
| a day button | All graphs switch to that day. |

The map is **not** moved or zoomed when you click.

**Default layers:** steep slopes, ski touring routes and ski resorts are on; everything else is off.

![Overlay menu](readme-images/07-overlay-menu.png)

---

## 2. How the two forecast locations are chosen

Forecasts are made for **MeteoSwiss local forecast points** (towns, villages and mountain points; list from `data.geo.admin.ch`, dataset *ogd-local-forecasting*).

1. **Valley location:** the point of type *Postal code center* (town or village) closest to the click.
2. **Search area:** all points within 12 km of the click. If there are fewer than 8, the radius doubles (24 km, then 40 km).
3. **Top location:** among the other points in that area, the one with the highest value of `altitude − 0.03 × distance` (distance in metres). One metre of height therefore counts like about 33 m of distance, so a high point slightly farther away beats a lower point close by.
4. The top must be at least 100 m above the valley, otherwise the page asks you to click closer to a mountain.
5. For a **route**, the click position is the route's start (its lower end).
6. Pin and card colours are blended from dark blue (`#083b66`) at the valley to light blue (`#bfe8ff`) at the top, by height.

---

## 3. Day buttons and weather symbols

**Source:** [Open-Meteo](https://open-meteo.com) forecast API with the model `meteoswiss_icon_seamless` (Open-Meteo's combination of the MeteoSwiss ICON models). For each location the request uses the location's own **height** (`elevation=`), so temperatures are adjusted to that height. Three past days, today and four days ahead are loaded, in the time zone Europe/Zurich.

Values on the buttons:

- **Temperature:** minimum and maximum of the 24 hourly values; for today also the current value.
- **Precipitation:** daily total of the hourly values. If ensemble data is available, a **range** is shown instead: the lowest to highest daily total over all ensemble members.
- **Symbol:** from the day's **mean cloud cover**, total precipitation and total snowfall.

**The symbol is always chosen with the same rules, in the buttons and in the hourly row:**

| Condition | Symbol |
|-----------|--------|
| snowfall > 0.1 | cloud with snow |
| else precipitation > 0.1 | cloud with rain |
| cloud cover < 15 % | sun (moon at night) |
| 15 – 40 % | sun with a small cloud |
| 40 – 65 % | sun half behind a larger cloud |
| 65 – 88 % | big cloud, only a little sun |
| ≥ 88 % | darker, overcast cloud |

More cloud cover therefore always means a bigger cloud and less sun. The hourly row switches to a **moon** between sunset and sunrise (times from the forecast); the day buttons always use the sun.

---

## 4. The hourly forecast graphs

![Forecast graphs](readme-images/03-forecast-graphs.png)

All graphs share the same time axis (00–23 h, Swiss time). The scales of the two locations are shared, so they can be compared directly.

| # | Item | How it is calculated |
|---|------|----------------------|
| 1 | Location name and height | Link opens the MeteoSwiss forecast page of that point. |
| 2 | **Hourly symbols** | Same rules as the day buttons ([section 3](#3-day-buttons-and-weather-symbols)), using that hour's cloud cover, precipitation and snowfall. |
| 3 | **Temperature** | Hourly 2 m temperature, adjusted to the location's height. The dashed horizontal line is 0 °C. |
| 4 | **Precipitation bars** | Hourly precipitation. A bar is drawn light blue ("snow") when the hour's snowfall is at least half of its precipitation value, otherwise dark blue ("rain"). |
| 5 | **Uncertainty whisker** | Lowest and highest hourly precipitation of the ensemble members: MeteoSwiss ICON-CH1-EPS (`meteoswiss_icon_ch1_ensemble`); if that is unavailable, DWD ICON-EPS (`dwd_icon_seamless_eps`). |
| 6 | **Night shading** | Before sunrise and after sunset. |
| 7 | Sunrise / sunset times | From the forecast data. |
| 8 | **Now line** | Dashed white line at the current Swiss time. Only shown when "Today" is selected. |
| 9 | Snow and rain icons | Light blue snowflake = snowfall, dark blue drop = rainfall (hover for the name). |
| 10 | **Wind direction** | One arrow per hour for the 10 m wind direction. |
| 11 | **Wind speed** | Solid line, 10 m mean wind. |
| 12 | **Gusts** | Dashed line. Missing hours are not drawn as 0; the line is bridged across them. A gust lower than the mean wind is physically impossible and is treated as missing as well. |
| 13 | **Sunshine hours** | Yellow bars: sunshine duration per hour (up to 1 h). |
| 14 | **Clear-sky share** | Blue bars: `100 % − cloud cover` of that hour (hover shows the value). |
| 15 | Sun / cloud icons | Yellow sun = sunshine hours, blue cloud = no cloud cover (hover). |

**Past days:** if a measurement station is available, measured values (temperature, mean wind, wind gusts) are drawn as lines over the forecast. The station is the **nearest one by distance** from the public WhiteRisk/SLF station list. If the same station would be nearest for both locations, it is shown only for the location whose **height is closest** to the station's.

---

## 5. The elevation chart

### Ski tour or snowshoe route

![Elevation chart for a route](readme-images/02-elevation-diagram.png)

| # | Item | How it is calculated |
|---|------|----------------------|
| 1 | **Terrain profile** | The route is cut into points about every 50 m (at most 100 points). The height of each point comes from the Open-Meteo elevation API (a 90 m digital terrain model). The route is drawn **from the start at the left up to the top at the right**; it only goes up (the line is turned around if it starts higher than it ends). |
| 2 | **Snow** | The WhiteRisk snow depth map (SLF, 1 day) is read at **every route point**, without averaging or smoothing, and stacked on the terrain. Gaps in the snow map stay gaps. |
| 3 | **Danger level band** | Colour and number of the avalanche danger at that height ([section 6](#6-avalanche-bulletin-and-danger-levels)), with the sub-level `+` or `-` when the bulletin gives one. |
| 4 | **Altitude line** | Where the danger level changes. Below the stated altitude the level is one lower. |
| 5 | **Forecast location marker** | Circle at the location's height, in its pin colour. |
| 6 | **Freezing level** | Solid line: hourly freezing level of the **valley location** across the selected day (left = 00 h, right = 23 h). |
| 7 | **Snowfall altitude** | Dotted line: hourly snowfall altitude of the valley location. Only drawn on days with precipitation (any location). |
| 8 | Legend | Lowest–highest value of the two lines over the day. |
| 9 | **Table** | Location, height and snow height at the location (the WhiteRisk map value at that position; "–" for past days). |
| 10 | **Problem box** | Avalanche problems from the bulletin. Problems with the same danger level, altitude and duration share one box. |
| 11 | Level badge | Danger level of the problem, e.g. `3+`. |
| 12 | Aspect compass | The slope directions affected (highlighted sectors). |
| 13 | Problem symbol | Pictogram: new snow, wind slab, persistent weak layers, wet snow, gliding snow, cornices. |

**Snow height scale.** Snow is always drawn at the same scale relative to the chart: **1 m of snow = 10 % of the chart height** (the chart spans the range *max − min*), whatever that range is. The same snow height therefore always looks the same height.

**Chart range.** From the lowest to the highest of: both location heights, the terrain profile, all altitude lines of the bulletin and the level lines; plus 8 % (at least 80 m) padding, rounded to 100 m.

### Normal point (no route)

![Elevation chart for a point](readme-images/08-elevation-point.png)

| # | Item | How it is calculated |
|---|------|----------------------|
| 1 | **Terrain** | Half a triangle: valley height at the left, top height at the right, along a straight line between the two forecast locations. |
| 2 | **Snow** | The snow map is read along that line (height profile from the elevation API), averaged over neighbouring points and over equal heights, then drawn with the same 1 m = 10 % scale. |
| 3 | Top location marker | The valley marker sits at the lower left edge. |
| 4 | Table | As for routes. |

---

## 6. Avalanche bulletin and danger levels

**Source:** SLF avalanche bulletin (CAAML, GeoJSON) from `aws.slf.ch`.

**Which bulletin:** the warning region containing a location is found by point-in-polygon. A location slightly outside all regions (border area) uses the nearest region within 15 km. If the two locations lie in different regions, the one with the higher danger is shown, starting from the top location.

**Danger level by altitude** (elevation chart, map overlay colours, problem boxes):

1. A rating or avalanche problem that states an **altitude range** applies at those heights ("above 2200 m").
2. Where the highest announced level has **no altitude** (typical for SLF bulletins) and the problems name an altitude, the area **outside** is **one level lower** than the announced level (never below 1).
3. If nothing in the bulletin names an altitude, the announced level applies at all heights.
4. Heights where the bulletin explicitly starts at level 1 are drawn grey below that start.

**Sub-levels:** SLF publishes `-`, `=` and `+` (lower, middle, upper part of a level). `-` and `+` are shown (`3+`); `=` is hidden and shown as the plain number. The level below an altitude line has no sub-level.

**Colours:** 1 low `#5ebd3e`, 2 moderate `#ffd800`, 3 considerable `#ff9800`, 4 high `#e53935`, 5 very high `#7b0f0f`.

---

## 7. Map overlays

| Layer | What it shows | Source |
|-------|---------------|--------|
| **Steep slopes** (default on) | Slopes steeper than 30° | swisstopo layer `ch.swisstopo.hangneigung-ueber` |
| **Ski touring routes** (default on) | Official routes (with SAC) | swisstopo layer `ch.swisstopo-karto.skitouren` |
| **Snowshoe routes** | Official routes | swisstopo layer `ch.swisstopo-karto.schneeschuhrouten` |
| **Snow depth** | Snow depth map | SLF / WhiteRisk `HS1D-v2` snow map |
| **New snow 24 h / 72 h** | Snowfall maps | SLF / WhiteRisk `HN1D` and `HN3D` |
| **Precipitation radar** | Latest measured radar frame | MeteoSwiss |
| **Avalanche danger** | Danger colour by region **and altitude** | SLF bulletin + terrain heights |
| **Ski resorts, pistes and lifts** (default on) | Status of resorts, pistes and lifts | LiftRadar + OpenStreetMap |

Base map: swisstopo *pixelkarte-farbe*. The snow depth data is always loaded quietly in the background (even when the layer is off) because the elevation chart needs it.

**Route click:** the page asks the swisstopo identify API which route lies under the click (tolerance 12 px). A route that consists of several pieces is chained into one line by joining the nearest ends.

**Avalanche danger by altitude:** each map pixel gets the danger of its region at its height. The height comes from terrain elevation tiles (Terrarium tiles on AWS), used at most at zoom 12 and enlarged above that. If the tiles cannot be loaded, whole regions are coloured by their highest level instead.

---

## 8. Ski resorts, pistes and lifts

![Map close-up](readme-images/04-map-overlays.png)

| # | Item | Meaning |
|---|------|---------|
| 1 | **Blue piste** | Easy (`piste:difficulty` easy / novice) |
| 2 | **Red piste** | Intermediate |
| 3 | **Black piste** | Difficult (advanced / expert / freeride) |
| 4 | **Dashed line** | Lift |
| 5 | Green ✓ | Piste or lift is **open** |
| 6 | Red ✕ | **Closed** |
| 7 | Grey ? | Status **not supplied** for this piste or lift |
| 8 | **Resort dot** | Green open, red closed, grey no report |
| 9 | Forecast pin | Valley or top location |
| 10 | Webcam marker | |
| 11 | Orange shading | Steep slopes (> 30°) |
| 12 | Colour of the area | Avalanche danger by altitude (here orange above and yellow below the altitude line) |

Pistes without a difficulty in OpenStreetMap are grey. The ✓ ✕ ? icons appear from **zoom 13**; pistes and lifts from **zoom 11**.

![Resort hover](readme-images/05-resort-hover.png)

Hovering a resort dot shows the resort status, lifts and slopes open (and kilometres), snow depth at the mountain and in the valley, and the time of the report. **Clicking** it runs the analysis for that resort.

**Where the data comes from and how it is combined**

- **Resort status for all resorts:** the LiftRadar index (`liftradar.eu`): open / closed / no report, lifts and slopes open of total, snow depth, report time. LiftRadar collects them from the resorts' own reports; it is not an official source.
- **Piste by piste, only if supplied:** LiftRadar's per-resort detail file lists individual lifts and slopes with status, but only for some resorts. A piste or lift gets its own status only when its name matches **exactly one** entry. Names like `2 • Mittlere Piste` are also compared without the number and bullet. Ambiguous or unknown names stay "not supplied". They are never guessed from the resort status.
- **Geometry:** OpenStreetMap ways (`piste:type=downhill` and aerial lifts) from the Overpass API, for an area of about 8 km around each resort, with a choice of four public servers if one is overloaded.
- **Stored once:** each resort area is downloaded **once** and saved permanently in the browser's own database (IndexedDB). After that it is only **checked for changes at most once a week** with a tiny query (number of changed objects); only if something changed is it downloaded again, and every 6 months regardless. The button *Download all Swiss piste data once* in the overlay menu fetches every Swiss resort area one after another.
- A piste or lift belongs to the nearest listed resort within 15 km.

---

## 9. Webcams

![Webcam hover](readme-images/06-webcam-hover.png)

- **Catalogue:** SwissWebcams.ch; images are served by the Windy webcam CDN.
- **Which cameras:** within 30 km of the two forecast locations, at most 12. When you click a resort, cameras within 8 km of the resort, or whose title contains the resort's name, come first (up to 8).
- **Age check:** the page asks the image server when the image was last changed (`Last-Modified`). Images **older than 2 days are skipped** and the next-nearest camera is used. If the server does not allow the page to read that date, the camera is kept and the age shown as "age unknown".
- **Use:** hover a camera marker for a preview with its distance and age; click for a large view.

---

## 10. Caching and request limits

| What | Rule |
|------|------|
| Open-Meteo forecast, ensemble and elevation answers | Kept for **1 hour**, also across page reloads (browser local storage). At most 3 requests run at once. A request refused for rate limits (HTTP 429) is retried with waits of 2, 4 and 8 s; if it still fails, saved answers up to **12 hours** old are used. |
| Piste and lift geometry | Permanent copy in the browser database, weekly change check ([section 8](#8-ski-resorts-pistes-and-lifts)). |
| Webcam image ages | Remembered during the visit. |

Clearing the site data of the page in the browser removes these copies.

---

## 11. Data sources

| Data | Provider | Address |
|------|----------|---------|
| Forecast points | MeteoSwiss open data | `data.geo.admin.ch` (*ogd-local-forecasting*) |
| Weather forecast, elevation | Open-Meteo (MeteoSwiss ICON models) | `api.open-meteo.com` |
| Precipitation uncertainty | Open-Meteo ensemble (MeteoSwiss ICON-CH1-EPS, DWD ICON-EPS) | `ensemble-api.open-meteo.com` |
| Precipitation radar | MeteoSwiss | `www.meteoswiss.admin.ch` |
| Avalanche bulletin | SLF | `aws.slf.ch/api/bulletin/caaml` |
| Snow depth and new snow maps | SLF / WhiteRisk | `snow-maps-hs.slf.ch` |
| Measured station data | SLF / WhiteRisk | `public-meas-data-v2.slf.ch` |
| Base map, steep slopes, routes, route lookup | swisstopo | `wmts.geo.admin.ch`, `wms.geo.admin.ch`, `api3.geo.admin.ch` |
| Resort, piste and lift status | LiftRadar (CC BY 4.0) | `liftradar.eu` |
| Piste and lift lines | © OpenStreetMap contributors (ODbL), via Overpass servers | `overpass-api.de` and mirrors |
| Terrain heights for the danger map | Terrarium elevation tiles | `s3.amazonaws.com/elevation-tiles-prod` |
| Webcams | SwissWebcams.ch / Windy | `swisswebcams.ch`, `images-webcams.windy.com` |
| Map library | Leaflet | `unpkg.com` |

---

## 12. Known limits

- Forecast values are model output; they can be wrong, especially in steep terrain and for precipitation type and amount.
- The elevation profile uses a 90 m terrain model; steep ridges are smoothed, so ascent and descent figures taken from it are approximate.
- Per-piste and per-lift status exists only for resorts whose reports supply it, and names must match; otherwise "not supplied" is shown.
- LiftRadar's per-lift file is marked experimental by its authors and can change.
- Public servers (Open-Meteo, Overpass, the SLF and swisstopo services) can be slow or refuse requests when busy. The page then shows a message instead of data.
- The avalanche danger map colours are an interpolation by altitude of the published bulletin, not an official product.
- This page is an aid for planning. It does not replace the official bulletin, local knowledge or a decision made on site.
