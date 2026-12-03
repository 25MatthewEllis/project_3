# Project Specification

> **Status: Draft.** Fill in the project details and validation cases with the
> team before implementation. Do not treat placeholders as requirements.

## Purpose
- Provide a map-based early-screening tool for parcels in Utah County. Users can search by address or parcel identifier, or select a mapped parcel, to review its available zoning designation, parcel area in acres, and flood-zone information. Use "parcel area" to avoid implying a surveyed or legally defined lot area.
- Treat results as informational, not as official land-use or flood determinations. Show the provider and effective or update date for each result when available, distinguish those source dates from the app's retrieval date, and say when a source date is not provided.

## Inputs
- Parcel polygons, stable parcel identifiers, and searchable address data from Utah County GIS. Identify the address-search or geocoding source and how it handles multiple matches and no matches.
- Zoning attributes and flood-zone boundaries from Utah County and participating city GIS sources, including each layer's classification scheme, coverage, effective date, and update frequency.
- Basemap tiles and the Utah County boundary for geographic context.
- Before implementation, inventory each dataset in `README.md`: provider, service and layer, fields and join keys used, field units and area definitions, geographic coverage, coordinate reference system, effective/update dates, attribution and license, and access constraints (including CORS or rate limits). Identify participating cities and the authority rule for conflicting county and city records. The platform section names Utah County and Provo services; confirm the intended municipal coverage and make areas without usable data apparent to users.
- Record the basemap and address-search providers, their licenses, attribution requirements, and access constraints as well.
- Map readability and controls are display requirements, not input data; define them in Screens and User experience.

## Calculations
- Treat zoning and flood-zone information as source lookups, not calculated classifications. Match records by stable parcel identifier where possible; otherwise use documented spatial matching rules. Report missing, conflicting, or ambiguous matches rather than inferring that a parcel has no zoning or flood risk. Show source dates per layer and do not imply that layers with different dates are synchronized.
- A point strictly inside one valid parcel selects that parcel. A point outside all parcels returns no parcel result. If a point lies on a shared boundary or matches overlapping parcels, let the user choose from the matching parcels; do not select one arbitrarily or use an undocumented proximity buffer.
- If a parcel intersects multiple zoning or flood-zone categories, report all applicable categories and indicate partial coverage rather than implying one category applies to the whole parcel. Use a single parcel-level category only when the authoritative source defines that rule; otherwise retain the ambiguity.
- Use a provider-reported parcel area when available, converting from its documented field units. Otherwise, calculate area from parcel geometry using a selected equal-area or geodesic method and convert to acres (1 acre = 43,560 square feet). Select the method and an acceptable accuracy tolerance before implementation, and verify it against sample source values. If the area or geometry is invalid or unavailable, report the area as unavailable rather than zero.
- Identify whether the displayed area is source-reported or geometry-calculated. Round to two decimal places for display only; if a positive area would round to 0.00, display `<0.01 acres`. Do not imply survey-level accuracy beyond the source data.

### Outputs

- interactive Utah County map with parcel boundaries and the selected parcel highlighted
- For a selected parcel, show its address and parcel ID when available. If only one is available, show that one; if neither is available, label the identifier "Unavailable." Also show the zoning code, source-provided plain-language zoning description when available, and lot area in acres. Label the area as informational, not a surveyed or legal lot measurement. If the source does not provide a zoning description, show the code and label the description "Unavailable."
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
