# Project Specification

> **Status: Draft.** Fill in the project details and validation cases with the
> team before implementation. Do not treat placeholders as requirements.

## Purpose
- Provide a map-based early-screening tool for properties in Utah County. Users can search by address or parcel identifier, or select a mapped parcel, to view its available zoning designation, lot area in acres, and flood-zone status.
- Treat results as informational, not as official land-use or flood determinations. Show each data provider and its update date when available; clearly say when the source does not provide an update date.

## Inputs
- Parcel boundaries, stable parcel identifiers, and searchable addresses from Utah County GIS.
- Zoning assignments and flood-zone boundaries from Utah County and participating city GIS sources, for the areas covered by each source.
- Basemap tiles and the Utah County boundary for geographic context.
- Before implementation, record each dataset's provider, service and layer, fields used, geographic coverage, coordinate reference system, update date or frequency, attribution and license, and access constraints (including CORS or rate limits) in `README.md`. Identify participating cities and which source takes precedence when county and city records conflict. The platform section currently names Utah County and Provo services; confirm whether those sources provide the intended coverage.
- Map readability and controls are display requirements, not input data; define them in Screens and User experience.

## Calculations
- Treat zoning and flood-zone information as source lookups, not calculated classifications. Match records by a stable parcel identifier where possible; otherwise use documented spatial matching rules. If a match is missing, conflicting, or ambiguous, report that state rather than inferring that a parcel has no zoning or flood risk.
- A map click selects the parcel containing the clicked point. If the point is outside mapped parcels, report that no parcel was found. If it matches multiple parcels, let the user choose rather than selecting one arbitrarily.
- Use a provider-reported parcel area when available. Otherwise, calculate area from parcel geometry using a suitable equal-area or geodesic method, then convert square feet to acres (1 acre = 43,560 square feet). Display area to two decimal places in acres and retain the unrounded value for calculations.

### Outputs

- interactive Utah County map with parcel boundaries and the selected parcel highlighted
-a short summary for the selected plot, showing adress or parcel ID, zoning code and a short description in plain language, lot area in acres, and flod-zone status
-source for each data item and clear label if the information is unavailable instead of saying "no flood risk" for example. Show the flood-zone designation reported by the source; if it is unavailable, label it "Unavailable" and do not infer "no flood risk."

### Out of scope

- TBD

## Users
- Land developers and site selectors screening candidate parcels before formal due diligence.
- Municipal planning, engineering, and permitting staff checking parcel, zoning, and flood context.
- Civil engineering and land-use consultants comparing sites or preparing early feasibility reviews.
- Users can search by address or parcel identifier and understand a basic map. They may not know GIS or which agency provides each layer, so the interface should explain zoning labels and data gaps.
- The app supports early screening. Users should consult the relevant official records for decisions that require authoritative information.
- The listed audience focuses on professionals. Decide whether property owners and general residents are also in scope.

## Screens
- **First view:** A clean map centered on Utah County, with parcel outlines, a simple address or parcel search, and a small legend. Keep the map easy to read and make the search and map the main controls.
- **Find a property:** The user searches by address or parcel identifier, or pans and zooms to a property on the map.
- **Parcel details:** The user clicks a parcel. A compact popup card shows the zoning code, lot area in acres, and flood-zone status, using the available public GIS layers.
- **Missing data:** If a selected parcel has no matching result for a field, the card says that the information is unavailable from the loaded sources instead of implying the parcel has no zoning or flood risk.

## User experience

- Key user flows: TBD
- Accessibility and responsive behavior: TBD
- Units: Use US customary units. Label every number shown to the user.

## Platform and structure
- Build a web app with Leaflet.js and publish it on GitHub Pages.
- Keep the app in a single `index.html` file, with its HTML, CSS, and JavaScript together so there is no build step.
- Load public Provo and Utah County ArcGIS REST map layers in the browser and use their parcel, zoning, and flood information to populate the map and popup.
- Project files: `index.html` for the app, `README.md` for setup and data-source notes, and `prompt-logs/<github-username>.md` for the required individual project log.
- Show lot area in acres. Label every number shown to the user with its unit.

## Validation cases

For each case, describe the starting conditions, action, and expected result.

| ID | Requirement | Starting conditions and action | Expected result |
| --- | --- | --- | --- |
| VAL-1 | REQ-1 | TBD | TBD |

## Open questions

- TBD
