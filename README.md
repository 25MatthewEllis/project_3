# Utah County Parcel Lookup

## Stage 1 data-source inventory

Research status: completed for the initial source candidates on December 4, 2026. This document records public sources that permit browser access and the countywide gaps that require a follow-up decision before application code is written.

## Basemap

| Provider | Use | URL or service | Spatial reference | Attribution and licensing | Browser status |
| --- | --- | --- | --- | --- | --- |
| OpenStreetMap contributors | Initial general-purpose basemap | `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png` | Web Mercator; Leaflet tile grid | Attribution: `&copy; OpenStreetMap contributors`; use the OpenStreetMap tile usage policy and terms | Tile endpoint returned HTTP 200 and `Access-Control-Allow-Origin: *` for a tile request |

Leaflet 1.9.4 is the planned pinned library. Its JavaScript and CSS will be loaded from a pinned CDN during Stage 2.

## Verified public GIS sources

### Utah County parcel boundaries and tax-year attributes

- Provider: Utah Geospatial Resource Center (UGRC), UtahAGRC
- ArcGIS item: `Utah Utah County Parcels LIR`, item ID `69477c1143924bc9990cdb930b033fb5`
- Feature service: `https://services1.arcgis.com/99lidPhWCzftIe9K/arcgis/rest/services/Parcels_Utah_LIR/FeatureServer/0`
- Purpose: parcel polygons, parcel identifiers, addresses, and provider-reported parcel acres
- Geometry: polygon; spatial reference `102100`/EPSG:3857
- Important fields: `PARCEL_ID`, `SERIAL_NUM`, `PARCEL_ADD`, `PARCEL_CITY`, `PARCEL_ACRES`, `COUNTY_NAME`, `COUNTY_ID`, `ASSESSOR_SRC`, `BOUNDARY_SRC`, `CURRENT_ASOF`, `PROP_CLASS`
- Update information: use `CURRENT_ASOF` as the source effective date; the app must also show its retrieval date
- Browser status: HTTPS returned HTTP 200 and `Access-Control-Allow-Origin: *`; query and metadata endpoints support JSON/geoJSON/PBF and pagination
- License: UGRC data is provided with an informational-use and as-available disclaimer. Item metadata identifies a Creative Commons Attribution 4.0 license. Attribution and the disclaimer URL must remain visible.
- Coverage note: the statewide parcel product is not guaranteed to have complete or fully current coverage. It is an information layer, not a substitute for a county recorder or assessor record.
- Verified sample query: `https://services1.arcgis.com/99lidPhWCzftIe9K/arcgis/rest/services/Parcels_Utah_LIR/FeatureServer/0/query?where=1%3D1&outFields=PARCEL_ID%2CPARCEL_ADD%2CPARCEL_ACRES%2CCURRENT_ASOF&resultRecordCount=1&returnGeometry=false&f=pjson`

### Utah address points

- Provider: Utah Geospatial Resource Center (UGRC), UtahAGRC
- ArcGIS item: `Utah Address Points`, item ID `3f4f7a8efcd147febeca8bacaea67a14`
- Feature service: `https://services1.arcgis.com/99lidPhWCzftIe9K/arcgis/rest/services/UtahAddressPoints/FeatureServer/0`
- Purpose: statewide address lookup and parcel-ID association
- Geometry: point; spatial reference `102100`/EPSG:3857
- Important fields: `FullAdd`, `AddNum`, `StreetName`, `City`, `ZipCode`, `CountyID`, `ParcelID`, `LoadDate`, `AddSource`
- Update information: the source description says Utah address points are updated monthly for populous counties and less frequently for rural counties; use `LoadDate` where available
- Browser status: HTTPS returned HTTP 200 and `Access-Control-Allow-Origin: *`; query and metadata endpoints support JSON/geoJSON/PBF
- License: CC-BY 4.0 under the UGRC metadata; include UGRC attribution and its data disclaimer
- Coverage note: mapping-grade statewide framework data that may not contain every physical or mailing address

### FEMA National Flood Hazard Layer

- Provider: Federal Emergency Management Agency (FEMA)
- ArcGIS item: `National Flood Hazard Layer`, item ID `ae38b6f94eaf4abf97f986fa01921e13`
- Map service: `https://hazards.fema.gov/arcgis/rest/services/public/NFHL/MapServer`
- Flood Hazard Zones layer: `.../28`
- Purpose: source-reported flood hazard designation
- Geometry: polygon; source spatial reference `4269`/EPSG:4269
- Important fields: `FLD_ZONE`, `ZONE_SUBTY`
- Browser status: the metadata and layer endpoints returned HTTP 200 and an origin echo in `Access-Control-Allow-Origin`; the service reports `Map, Query, Data` capabilities
- License and disclaimer: FEMA provides the data as-is and disclaims warranties and accuracy guarantees. The app must show the source and state that it is informational, not an insurance or life-safety determination.
- Update information: no reliable general effective date was available in the service metadata. The app must say the source date is unavailable until a map-panel or study-specific date field is verified.

## Local zoning candidate

### Provo zoning

- Provider: Provo City
- ArcGIS web map item: `Zoning Map`, item ID `41a8c3ca4fb54dd2b0f84c141d646a80`
- Map service: `https://gispublicweb.provo.gov/arcgis/rest/services/ComDev/Zoning/MapServer`
- Verified zoning layer: `.../4`
- Purpose: Provo zoning polygons and zone codes
- Geometry: polygon; spatial reference `102743`/EPSG:3566
- Important field: `ZONE`
- Browser status: HTTPS and metadata returned HTTP 200; a request with a GitHub Pages-style origin returned `Access-Control-Allow-Origin` for that origin
- License/attribution: no item-level license or attribution text was available in the ArcGIS metadata. Add a visible "Provo City" attribution and keep the source URL; confirm any official terms before publication.
- Coverage: Provo only. It is not an authority for zoning outside Provo.
- Update information: no effective date was found in the layer metadata. Use "Unavailable" until Provo supplies a verifiable date.

## Countywide zoning gap

A countywide Utah County zoning polygon service was not found in the initial public ArcGIS catalog search. The discovered `Zoning Service` result was confirmed to cover Summit County and is not eligible for this app. No Utah County zoning authority should be inferred from the parcel or FEMA services.

Before Stage 2, one of the following is required:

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
- Parcel, zoning, and FEMA flood controls remain disabled until their queryable data behavior is implemented in later stages.

## Initial source check summary

| Required data | Candidate | Status | Decision |
| --- | --- | --- | --- |
| Parcel polygons and addresses | UGRC Utah Utah County Parcels LIR | Verified public query and CORS | Use |
| Address search | UGRC Utah Address Points | Verified public query and CORS | Use |
| Flood zones | FEMA NFHL Flood Hazard Zones | Verified public query and CORS; source disclaimer | Use with caveats |
| Utah County zoning | No verified countywide source found | Blocked | Continue only after local/county source is documented |
| Provo zoning | Provo Zoning layer 4 | Verified public endpoint and CORS; coverage limited to Provo | Use only for Provo until coverage/authority is expanded |
| Basemap | OpenStreetMap | Verified tile access and CORS | Use in initial app |
