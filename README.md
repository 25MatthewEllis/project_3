# Utah County Parcel Lookup

## What the app does

The Utah County Parcel Lookup is a map-based early-screening tool. It lets users search for an address or parcel ID, inspect parcel boundaries, and review available parcel, Provo zoning, and FEMA flood-zone information with source details. Results are informational and are not official land-use, engineering, or flood determinations.

The intended users are land developers and site selectors, municipal planning, engineering, and permitting staff, and civil engineering and land-use consultants comparing sites. The app is designed for professional early screening before formal due diligence. Property owners and general residents are not part of the initial target audience.

## How to use the app

1. Open the [Utah County Parcel Lookup](https://25matthewellis.github.io/project_3/). The map opens to the full Utah County extent.
2. To find a property, enter an address or parcel ID in **Address or parcel ID**, select **Search**, and choose the matching result. You can also zoom and pan to a parcel and select it on the map. At county scale, zoom in to load parcel boundaries.
3. Use the **Map layers** checkboxes to show or hide parcel boundaries, Provo zoning, and FEMA flood zones. Use the legend to interpret parcel outlines, zoning fills, and the patterned flood overlay. Verified zoning coverage is limited to Provo.
4. Select a parcel to open its details. Review its available address and parcel ID, source-reported parcel attributes, area, zoning and flood information, and source dates. Missing or unverified information is labeled; it does not mean that a hazard or zoning designation does not exist.
5. Close the details with **close parcel details** and its X control. Use **Settings** to choose where parcel details appear.

### Screenshots

The first screenshot shows the map layers and legend around a Provo view. The second shows a selected parcel with its details open next to the parcel.

![Provo map with parcel boundaries, zoning and flood layers, and the legend](docs/screenshots/provo-zoning-and-layers.png)

*Provo map layers and legend.*

![Selected parcel highlighted on the map with its details popup open](docs/screenshots/selected-parcel-details.png)

*Selected parcel and parcel-details popup.*

## How to run it

### Open the published app

Visit the [GitHub Pages app](https://25matthewellis.github.io/project_3/). No package installation is needed.

### Run a local preview

The app is a static page and requires no JavaScript packages or build step. With Python 3 installed, run these commands from the repository root:

```sh
python3 -m http.server 8000
```

Then open the [local preview](http://localhost:8000/) in a browser. Press **Ctrl+C** in the terminal to stop the local server. The browser needs internet access to load the public map tiles and GIS services.

### Publish updates

GitHub Pages publishes the static site from the `main` branch and repository root. After pushing a change to `main`, open the [published app](https://25matthewellis.github.io/project_3/) to review it.

## Team contributions

These summaries combine the assignments in [spec.md](spec.md) with each teammate's documented work in their prompt log.

- **Michael Joras** — Wrote the Purpose, Inputs, and Calculations sections. Researched and documented public GIS sources, then implemented the initial map and major parcel-search, parcel-detail, area-calculation, zoning, and flood-overlay behavior. See [Michael's prompt log](prompt-logs/mjoras1.md).
- **Matthew Ellis** — Wrote the Outputs and Out of scope sections and the validation plan. Contributed design refinements, parcel-detail settings and property summaries, zoning-legend improvements, local validation modes, and ongoing specification and validation updates. See [Matthew's prompt log](prompt-logs/25MatthewEllis.md).
- **Ben Kofoed** — Wrote the Users, Screens, and Platform and structure sections. Reviewed the app and contributed interface and map behavior updates, including consistent zoning colors, parcel-popup behavior, close controls, and Utah County map bounds and opening view. See [Ben's prompt log](prompt-logs/bkofoed1.md).

## Stage 1 data-source inventory

This inventory records the public data sources used by the app, their coverage and browser access notes, and remaining data gaps.

## Basemap

| Provider | Use | URL or service | Spatial reference | Attribution and licensing | Browser status |
| --- | --- | --- | --- | --- | --- |
| OpenStreetMap contributors | Initial general-purpose basemap | [OpenStreetMap tile service](https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png) | Web Mercator; Leaflet tile grid | Attribution: `&copy; OpenStreetMap contributors`; use the [tile usage policy](https://operations.osmfoundation.org/policies/tiles/) and [copyright terms](https://www.openstreetmap.org/copyright) | Tiles rendered in the local browser check on December 4, 2026; continuing availability remains subject to the tile usage policy |

The app uses [Leaflet 1.9.4](https://leafletjs.com/) with JavaScript and CSS loaded from the pinned [Leaflet CDN files](https://unpkg.com/leaflet@1.9.4/dist/).

### Utah County map limits

- Provider: Utah Geospatial Resource Center (UGRC) and the Lieutenant Governor's Office.
- Service and layer: [Utah County Boundaries](https://services1.arcgis.com/99lidPhWCzftIe9K/ArcGIS/rest/services/UtahCountyBoundaries/FeatureServer/0), filtered to `COUNTYNBR = '25'` for Utah County. The service provides county polygons; its source spatial reference is NAD83 / UTM Zone 12N. The app uses the county's WGS84 (EPSG:4326) extent below as fixed map-navigation bounds and does not request this layer at runtime.
- Utah County extent in WGS84: south `39.776252`, west `-112.214189`, north `40.577919`, east `-110.857658` (latitude and longitude in decimal degrees).
- Update and access: UGRC maintains the administrative boundary layer; the service is public ArcGIS REST. The app does not depend on a runtime boundary request, so map bounds update only when the embedded extent is revised.
- Attribution: State of Utah, SGID. UGRC cautions that administrative boundaries are not exact legal boundaries and provides the data as-is.
- Display behavior: the opening view fits the county's rectangular extent. Map panning is constrained to that extent, and the smallest allowed zoom level is recalculated from the map viewport so the extent fits with a small margin, including after the viewport resizes.

## Verified public GIS sources

### Utah County parcel boundaries and tax-year attributes

- Provider: Utah Geospatial Resource Center (UGRC), UtahAGRC
- ArcGIS item: [Utah Utah County Parcels LIR](https://www.arcgis.com/home/item.html?id=69477c1143924bc9990cdb930b033fb5)
- Feature service: [Utah County Parcels LIR](https://services1.arcgis.com/99lidPhWCzftIe9K/arcgis/rest/services/Parcels_Utah_LIR/FeatureServer/0)
- Purpose: parcel polygons, parcel identifiers, addresses, and provider-reported parcel acres
- Geometry: polygon; spatial reference `102100`/EPSG:3857
- Important fields: `PARCEL_ID`, `SERIAL_NUM`, `PARCEL_ADD`, `PARCEL_CITY`, `PARCEL_ACRES`, `COUNTY_NAME`, `COUNTY_ID`, `ASSESSOR_SRC`, `BOUNDARY_SRC`, `CURRENT_ASOF`, `PROP_CLASS`, `SUBDIV_NAME`, `TOTAL_MKT_VALUE`, `BLDG_SQFT`, `BUILT_YR`, `PRIMARY_RES`, `HOUSE_CNT`, `TAXEXEMPT_TYPE`
- Update information: use `CURRENT_ASOF` as the source effective date; the app must also show its retrieval date
- Browser status: HTTPS returned HTTP 200 and `Access-Control-Allow-Origin: *`; query and metadata endpoints support JSON/geoJSON/PBF and pagination
- License: UGRC data is provided with an informational-use and as-available disclaimer. Item metadata identifies a [Creative Commons Attribution 4.0 license](https://creativecommons.org/licenses/by/4.0/). Follow the [UGRC data license and disclaimer policy](https://gis.utah.gov/documentation/policy/license/) and keep attribution visible.
- Coverage note: the statewide parcel product is not guaranteed to have complete or fully current coverage. It is an information layer, not a substitute for a county recorder or assessor record.
- Verified sample query: [one-feature parcel query](https://services1.arcgis.com/99lidPhWCzftIe9K/arcgis/rest/services/Parcels_Utah_LIR/FeatureServer/0/query?where=1%3D1&outFields=PARCEL_ID%2CPARCEL_ADD%2CPARCEL_ACRES%2CCURRENT_ASOF&resultRecordCount=1&returnGeometry=false&f=pjson)

### Utah address points

- Provider: Utah Geospatial Resource Center (UGRC), UtahAGRC
- ArcGIS item: [Utah Address Points](https://www.arcgis.com/home/item.html?id=3f4f7a8efcd147febeca8bacaea67a14)
- Feature service: [Utah Address Points](https://services1.arcgis.com/99lidPhWCzftIe9K/arcgis/rest/services/UtahAddressPoints/FeatureServer/0)
- Purpose: statewide address lookup and parcel-ID association
- Geometry: point; spatial reference `102100`/EPSG:3857
- Important fields: `FullAdd`, `AddNum`, `StreetName`, `City`, `ZipCode`, `CountyID`, `ParcelID`, `LoadDate`, `AddSource`
- Update information: the source description says Utah address points are updated monthly for populous counties and less frequently for rural counties; use `LoadDate` where available
- Browser status: HTTPS returned HTTP 200 and `Access-Control-Allow-Origin: *`; query and metadata endpoints support JSON/geoJSON/PBF
- License: [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) under the UGRC metadata; include UGRC attribution and its data disclaimer
- Coverage note: mapping-grade statewide framework data that may not contain every physical or mailing address

### FEMA National Flood Hazard Layer

- Provider: Federal Emergency Management Agency (FEMA)
- ArcGIS item: [National Flood Hazard Layer](https://www.arcgis.com/home/item.html?id=ae38b6f94eaf4abf97f986fa01921e13)
- Map service: [FEMA National Flood Hazard Layer](https://hazards.fema.gov/arcgis/rest/services/public/NFHL/MapServer)
- Flood Hazard Zones layer: [layer 28](https://hazards.fema.gov/arcgis/rest/services/public/NFHL/MapServer/28)
- Purpose: source-reported flood hazard designation
- Geometry: polygon; source spatial reference `4269`/EPSG:4269
- Important fields: `FLD_ZONE`, `ZONE_SUBTY`, `SFHA_TF`
- Browser status: the metadata and layer endpoints returned HTTP 200 and an origin echo in `Access-Control-Allow-Origin`; the service reports `Map, Query, Data` capabilities
- License and disclaimer: FEMA provides the data as-is and disclaims warranties and accuracy guarantees. The app must show the source and state that it is informational, not an insurance or life-safety determination.
- Update information: no reliable general effective date was available in the service metadata. The app must say the source date is unavailable until a map-panel or study-specific date field is verified.

## Local zoning candidate

### Provo zoning

- Provider: Provo City
- ArcGIS web map item: [Provo Zoning Map](https://www.arcgis.com/home/item.html?id=41a8c3ca4fb54dd2b0f84c141d646a80)
- Map service: [Provo City Zoning](https://gispublicweb.provo.gov/arcgis/rest/services/ComDev/Zoning/MapServer)
- Verified zoning layer: [layer 4](https://gispublicweb.provo.gov/arcgis/rest/services/ComDev/Zoning/MapServer/4)
- Purpose: Provo zoning polygons and zone codes
- Geometry: polygon; spatial reference `102743`/EPSG:3566
- Important fields: `ZONE`, `DESCRIPTION`
- Browser status: HTTPS and metadata returned HTTP 200; a request with a GitHub Pages-style origin returned `Access-Control-Allow-Origin` for that origin
- License/attribution: no item-level license or attribution text was available in the ArcGIS metadata. The app shows a visible "Provo City" attribution; confirm any official terms before publication.
- Coverage: Provo only. It is not an authority for zoning outside Provo.
- Update information: no effective date was found in the layer metadata. Use "Unavailable" until Provo supplies a verifiable date.

## Countywide zoning gap

A countywide Utah County zoning polygon service was not found in the initial public ArcGIS catalog search. The discovered `Zoning Service` result was confirmed to cover Summit County and is not eligible for this app. No Utah County zoning authority should be inferred from the parcel or FEMA services.

Before implementation relies on zoning beyond Provo, one of the following is required:

1. Obtain official Utah County or Utah County participating-municipality zoning Feature/Map Server URLs.
2. Document that parcel-area zoning is outside the implementation scope and mark zoning unavailable.
3. Define a documented municipality precedence rule and an explicit uncovered-area state for every county area.

The app must not display a zoning code outside a verified jurisdiction.

## Authority and data precedence

- Parcel identifier and geometry: use the UGRC Utah parcel LIR when it has the required parcel and address fields.
- Address search: use UGRC Utah Address Points.
- Flood designation: use FEMA NFHL `Flood Hazard Zones` layer 28 and return `FLD_ZONE` and `ZONE_SUBTY` only.
- Zoning: use a verified jurisdiction-specific zoning service first. If no local or county authority is documented for the selected parcel, show `"Unavailable"` rather than a countywide guess.
- Conflicts: do not silently choose county data over city data or one city source over another. The source with jurisdictional authority and a verifiable effective date will need to be documented in this file before implementation.
- Missing data: distinguish no matching record, source unavailable, source does not cover the area, and no verified zoning authority.

## Browser and query constraints

- The app will not use credentials or embed secrets.
- UGRC, FEMA, and the verified Provo endpoint allow browser cross-origin requests, with source-specific origin behavior.
- FEMA and Provo zoning requests must be retried and marked unavailable on timeout or HTTP failure.
- Parcel and address queries must be limited to the current map area or selected record, include pagination, and request only needed fields.
- The app must not cache or interpret a missing response as a negative zoning or flood result.

## Leaflet and attribution

- Leaflet: version 1.9.4
- Basemap: OpenStreetMap Standard tile layer
- Leaflet attribution includes OpenStreetMap; additional service attributions will include UGRC, FEMA, and Provo City where applicable
- Leaflet JavaScript and CSS are pinned to Leaflet 1.9.4 through unpkg.com.
## Stage 2 status

- A static `index.html` page includes the pinned Leaflet map shell, Utah County center and zoom, OpenStreetMap basemap, responsive sidebar, legend, status messaging, and accessible control structure.
- At the end of Stage 2, parcel, zoning, and FEMA flood controls were disabled pending later implementation.

## Stage 3 parcel lookup and details

- Address search queries UGRC Utah Address Points within county FIPS `49049`; exact parcel-ID searches use the UGRC Utah County Parcels LIR. Address search returns up to 25 choices and asks the user to refine broader matches.
- The initial map fits the full Utah County extent. Parcel boundaries are queried for the current map extent only at zoom level 14 or closer. The app checks the feature count first; if more than 2,000 parcel features intersect the view, it asks the user to zoom in rather than loading an incomplete set. Requests are paginated and limited to the required parcel fields.
- Map clicks query parcel polygons at the clicked point. One match is selected directly; multiple matches are presented for user choice. Repeated source features with the same parcel ID are grouped into a multipart parcel before detail display.
- Parcel details use UGRC parcel address, ID, city, area, and `CURRENT_ASOF` where available. If the parcel address is missing, a selected UGRC address-point match can supply it and its `LoadDate` is identified separately. Provider dates and app retrieval dates are shown distinctly.
- Parcel area uses a positive provider-reported `PARCEL_ACRES` value when present. Otherwise, the app calculates spherical geodesic area from the parcel geometry in WGS 84, using a mean Earth radius of 6,371,008.8 meters, then converts square meters to square feet and acres (43,560 square feet per acre). Display values are rounded to two decimal places; positive values that round to zero display as `<0.01 acres`. Geometry-derived area is labeled as such and remains informational, not survey-grade.
- Area-method check: 20 sampled Utah County parcel IDs were compared with source-reported acreage after grouping multipart records by parcel ID. All 20 were within the selected maximum 1% relative error; the largest observed difference was 0.817%.
- Zoning details query Provo City Zoning layer 4 only for parcels identified as Provo. Other jurisdictions are labeled as lacking a verified zoning source. FEMA flood details query NFHL layer 28. Intersecting categories are listed with a partial-coverage caveat; missing matches are not presented as evidence of no flood risk. Visual zoning and flood overlays were deferred to Stage 4.

## Stage 4 overlays, retry, and access states

- Parcel boundaries, Provo zoning, and FEMA flood overlays are enabled initially and can be toggled independently. Zoning and flood queries use the current map extent; overlays require a closer map view and are capped at 1,500 features per layer. When the result would exceed that cap, the app asks the user to zoom in rather than showing a partial overlay.
- Provo zoning features use distinct category colors and a legend populated from the current extent. If more than 32 zoning categories intersect the extent, the app asks the user to zoom in instead of drawing an unreadable color map. Zoning is verified only for Provo; an extent with no returned zoning features says so and identifies the coverage gap. No countywide zoning authority is inferred.
- FEMA flood features use a translucent blue hatch and dashed outlines. No returned features are not presented as proof of no flood risk.
- Zoning and flood service requests retry once after a request failure or timeout, then show an explicit unavailable state and a manual retry control. Parcel-boundary request failures also show a retry control. Each layer has its own status, so one unavailable service does not hide other successful data.
- Layer states use live announcements for assistive technology. Checkboxes, result buttons, and retry buttons remain keyboard-operable with visible focus. The legend labels zoning codes as well as colors and uses a patterned flood symbol.

### Stage 4 validation records

Browser checks used a local Playwright session on December 4, 2026. The narrow viewport was 390 × 844 CSS pixels; page content had no horizontal overflow. FEMA NFHL layer 28 and Provo zoning layer 4 do not provide a verified effective date in their current metadata, so those results showed that the source date was not provided. The browser requests and forced-failure states were observed during the checks.

| Test | Source and action | Result | Outcome |
| --- | --- | --- | --- |
| VP-1 | Initial map at desktop and narrow viewports; UGRC parcel layer, Provo zoning layer 4, and FEMA NFHL layer 28. | At 1280 × 900 CSS pixels, the initial extent loaded 1,957 parcel features and 21 FEMA features; at 390 × 844 CSS pixels, it loaded 356 parcel features and 10 FEMA features. No zoning features were returned in the initial extent, and the UI identified Provo-only verified coverage. Both layouts had no horizontal overflow. | Pass |
| VP-1 (Provo view) | Pan to Provo with zoning and flood overlays enabled. | The map displayed 46 zoning features across 22 uniquely colored categories and 2 FEMA flood-zone features with the blue hatch. | Pass |
| VP-2 / VP-5 | Search `1411 W ARTHUR DR` and select the match; then search parcel ID `020110081`. | Parcel `361430003` showed Provo zoning `LDR` and FEMA zone `X`. Parcel `020110081` showed geometry-calculated area with an unavailable zoning source for Alpine. | Pass |
| VP-3 | Search an unmatched address and `MAIN ST`. | The unmatched search showed a no-results message; the broad search offered 25 selectable results and asked the user to refine the search. | Pass |
| VP-6 | Select parcel `020110081`. | Displayed `0.30 acres`, labeled as spherical-geodesic geometry-calculated area. | Pass for this area case |
| VP-9 | Simulate failed FEMA overlay/detail requests and a failed parcel-boundary request, then remove the failure and retry. | Each failure was identified with a retry control; successful retries restored the corresponding layer. Provo zoning details remained available during the FEMA failure. | Pass |
| VP-10 | Inspect map attribution and source dates. | The map displayed UGRC UtahAGRC, FEMA, and Provo City attribution; source dates not provided by FEMA and Provo were stated as unavailable in parcel details. | Pass |
| VP-11 | Use the zoning checkbox with the keyboard and resize to the narrow viewport. | Space toggled the focused checkbox; focus remained visible, and the document had no horizontal overflow. | Pass |
| VP-1 (wide extent) | Pan to a county-scale view with Provo zoning and FEMA overlays enabled. | An extent with 96 zoning categories and 3,848 FEMA features prompted zooming in; neither layer drew a partial result. | Pass |

The shared-boundary, overlap, invalid-geometry, and multiple-zone-coverage checks remain part of the validation plan. The site is published; formal VP-12 browser verification remains pending. Formal `VAL-1` remains `TBD` in `spec.md`.

## Initial source check summary

| Required data | Candidate | Status | Decision |
| --- | --- | --- | --- |
| Parcel polygons and addresses | [UGRC Utah County Parcels LIR](https://services1.arcgis.com/99lidPhWCzftIe9K/arcgis/rest/services/Parcels_Utah_LIR/FeatureServer/0) | Verified public query and CORS | Use |
| Address search | [UGRC Utah Address Points](https://services1.arcgis.com/99lidPhWCzftIe9K/arcgis/rest/services/UtahAddressPoints/FeatureServer/0) | Verified public query and CORS | Use |
| Flood zones | [FEMA NFHL Flood Hazard Zones](https://hazards.fema.gov/arcgis/rest/services/public/NFHL/MapServer/28) | Verified public query and CORS; source disclaimer | Use with caveats |
| Utah County zoning | No verified countywide source found | Blocked | Continue only after local/county source is documented |
| Provo zoning | [Provo Zoning layer 4](https://gispublicweb.provo.gov/arcgis/rest/services/ComDev/Zoning/MapServer/4) | Verified public endpoint and CORS; coverage limited to Provo | Use only for Provo until coverage/authority is expanded |
| Basemap | [OpenStreetMap](https://www.openstreetmap.org/) | Verified tile access and CORS | Use in initial app |

## Stage 5 GitHub Pages publication

### Publishing setup

- Publishing source: the `main` branch, repository root (`/(root)`). The static site entry point is `index.html`.
- Published project site: [Utah County Parcel Lookup](https://25matthewellis.github.io/project_3/).
- To enable publishing, open the repository's [Settings → Pages](https://github.com/25MatthewEllis/project_3/settings/pages). Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub Pages publishes updates when commits reach that source.
- No build step or application server is required. Keep the public service requests, attribution, and app configuration in `index.html`; do not add credentials.

### Historical VP-12 status (December 7, 2026)

VP-12 is not passed yet. On December 7, 2026, after a report that the Pages problem was fixed, the repository API reported `has_pages: true`, but the Pages resource and latest-build endpoint still returned HTTP 404, the public deployments list was empty, and the expected project site returned HTTP 404 with GitHub Pages' “Site not found” page. This indicates that the app is still not being served at the expected URL.

### VP-12 recheck record

| Field | Result |
| --- | --- |
| Date | December 7, 2026 |
| Browser and viewport | Browser validation not run; the expected URL returned an HTTP error before the app could load. |
| Source and action | Requested the repository Pages and latest-build API endpoints and the expected project URL over HTTPS. |
| Actual result | Pages and latest-build endpoints returned HTTP 404; no deployments were listed; the project URL returned HTTP 404 and GitHub Pages' “Site not found” page. Repository metadata reported `has_pages: true`. |
| Outcome and evidence | Fail: VP-12 remains unpassed because no app page is published at the expected URL. HTTP responses and the empty deployments response are the network evidence. |

To complete formal VP-12, open the [published app](https://25matthewellis.github.io/project_3/) in a browser and verify that `index.html` loads, required public service requests succeed, visible attribution is present, and the shipped page contains no credentials. Record the browser, viewport, source requests, result, and screenshot or network evidence here before marking VP-12 passed.

### Recheck after publishing source was set

| Field | Result |
| --- | --- |
| Date and time | December 7, 2026, 18:44 MST |
| Browser and viewport | Browser check not run because the expected URL still returned an HTTP error. |
| Pages build | The `pages build and deployment` run for commit `0177b35` remained queued with no runner assigned. [Run details](https://github.com/25MatthewEllis/project_3/actions/runs/47962793936). |
| Published URL | The [project site](https://25matthewellis.github.io/project_3/) returned HTTP 404 with GitHub Pages' “Site not found” page. |
| Public GIS requests | With the [GitHub Pages origin](https://25matthewellis.github.io/), UGRC parcel and address queries each returned HTTP 200 with one feature and `Access-Control-Allow-Origin: *`; FEMA layer 28 and Provo zoning layer 4 metadata returned HTTP 200 and allowed that origin. |
| Page configuration | The local `index.html` contains the UGRC, FEMA, and Provo attribution and pinned Leaflet assets; no credential-like configuration strings were found. |
| Outcome | VP-12 remains unpassed: the GIS endpoint checks succeeded, but GitHub Pages has not served the app and its deployed browser requests could not be inspected. The HTTP responses and workflow run are the available network evidence. |

### Current publication recheck

| Field | Result |
| --- | --- |
| Date and time | December 7, 2026, 19:03 MST |
| Pages build | The Pages build and deployment for commit `0f7a061` completed successfully. [Run details](https://github.com/25MatthewEllis/project_3/actions/runs/47967032168). |
| Published URL | The [project site](https://25matthewellis.github.io/project_3/) returned HTTP 200. Its 63,277-byte response matched the local `index.html` byte for byte. |
| Public dependencies | With the [GitHub Pages origin](https://25matthewellis.github.io/), UGRC parcel and address queries, FEMA layer 28 metadata, Provo zoning layer 4 metadata, Leaflet 1.9.4 CSS and JavaScript, and an OpenStreetMap tile each returned HTTP 200. UGRC returned `Access-Control-Allow-Origin: *`; FEMA and Provo allowed the Pages origin. |
| Page configuration | The deployed page contains OpenStreetMap, UtahAGRC, FEMA, and Provo City attribution. A scan found no API-key, access-token, or password configuration strings. |
| Browser and viewport | Browser-based interaction and browser network-panel validation were not run because this environment has no browser automation executable. |
| Outcome | Publication is live and the static response and public dependencies passed HTTP checks. Formal VP-12 remains pending until the app is opened in a browser and its rendered map, browser requests, and visible attribution are verified. |
