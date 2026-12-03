# Project Specification

> **Status: Draft.** Fill in the project details and validation cases with the
> team before implementation. Do not treat placeholders as requirements.

## Purpose
- To create a user friendly map of Utah County where a user can select any location to find out the zoning information, lot acreage, and flood-zone status


## Inputs
- the Utah County GIS along with additional information from the cities within the county
- A nice clean map of just Utah County that makes sense and is easily able to be read and interacted with

## Calculations
- Not a lot of calculations, mostly pulling the data from other sources and combining it together in a easy to interact with way
- If calculations are needed to complete the app, allow them

### Outputs

- TBD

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
