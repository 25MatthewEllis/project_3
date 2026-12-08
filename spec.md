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
- Before implementation, inventory each dataset in `README.md`: provider, service and layer, fields and join keys used, field units and area definitions, geographic coverage, coordinate reference system, effective/update dates, attribution and license, and access constraints (including CORS or rate limits). The app's geographic scope is all of Utah County, including its cities. Identify which county and city datasets cover each area, define the authority rule for conflicting county and city records, and make areas without usable data apparent to users. Verify that every selected service supports the required browser-based queries from GitHub Pages before implementation; revise the source or platform plan if it does not.
- Record the basemap and address-search providers, their licenses, attribution requirements, and access constraints as well.
- Map readability and controls are display requirements, not input data; define them in Screens.

## Calculations
- Treat zoning and flood-zone information as source lookups, not calculated classifications. Match records by stable parcel identifier where possible; otherwise use documented spatial matching rules. Report missing, conflicting, or ambiguous matches rather than inferring that a parcel has no zoning or flood risk. Show source dates per layer and do not imply that layers with different dates are synchronized.
- A point strictly inside one valid parcel selects that parcel. A point outside all parcels returns no parcel result. If a point lies on a shared boundary or matches overlapping parcels, let the user choose from the matching parcels; do not select one arbitrarily or use an undocumented proximity buffer.
- If a parcel intersects multiple zoning or flood-zone categories, report all applicable categories and indicate partial coverage rather than implying one category applies to the whole parcel. Use a single parcel-level category only when the authoritative source defines that rule; otherwise retain the ambiguity.
- Use a provider-reported parcel area when available, converting from its documented field units. Otherwise, calculate area from parcel geometry using a selected equal-area or geodesic method and convert to acres (1 acre = 43,560 square feet). Select the method and an acceptable accuracy tolerance before implementation, and verify it against sample source values. If the area or geometry is invalid or unavailable, report the area as unavailable rather than zero.
- Identify whether the displayed area is source-reported or geometry-calculated. Round to two decimal places for display only; if a positive area would round to 0.00, display `<0.01 acres`. Do not imply survey-level accuracy beyond the source data.

### Outputs

- An interactive Utah County map with parcel boundaries and the selected parcel highlighted.
- A selected-parcel summary showing its address and parcel ID when available. If only one is available, show that one; if neither is available, label the identifier "Unavailable." Also show the zoning code, source-provided plain-language zoning description when available, parcel area in acres, and the source-reported flood-zone designation. Label area as informational, not as a surveyed or legal measurement. When a value is unavailable, say so; do not infer "no flood risk."
- A "Data sources" note mapping each displayed field to its provider and layer, with the source effective or update date when available. State when a source does not provide a date and distinguish source dates from the app's retrieval date.

### Out of scope

- Editing or correcting official parcel, zoning, or flood records, and adding user-created parcel notes, annotations, or map layers.
- Providing legal or engineering advice, permit decisions, or definitive flood-risk or insurance determinations; factual explanations based on source data remain in scope.
- User accounts and sign-in, saved parcel collections or bookmarks, saved searches, personalized alerts, and other user-specific saved features.
- Geographic coverage outside Utah County is out of scope. Within the county, use county and participating city layers where available; show coverage gaps or unavailable fields rather than implying full coverage.
- Advanced GIS analysis such as parcel-suitability or impact studies, interactive distance or area measuring tools, and exporting data are out of scope for the initial release. Showing parcel area as specified in Calculations remains in scope.

## Users
- Land developers and site selectors screening candidate parcels before formal due diligence.
- Municipal planning, engineering, and permitting staff checking parcel, zoning, and flood context.
- Civil engineering and land-use consultants comparing sites or preparing early feasibility reviews.
- Users can search by address or parcel identifier and understand a basic map. They may not know GIS or which agency provides each layer, so the interface should explain zoning labels and data gaps.
- The app supports early screening. Users should consult the relevant official records for decisions that require authoritative information.
- The initial release is intended for the professional audiences listed above. Property owners and general residents are not in scope unless the team explicitly expands the audience.

## Screens
- **First view:** Show a basemap centered on Utah County with parcel boundaries as thin dark outlines, zoning categories as distinct fill colors, and mapped flood zones as a translucent blue overlay with a pattern so it remains distinguishable from zoning. Highlight the selected parcel with a bold outline. Include address or parcel-ID search, controls to show or hide parcel, zoning, and flood layers, and a legend that explains each layer's symbols and colors. Keep labels and overlays legible at the current zoom.
- **Find a property:** Users can search by address or parcel identifier, or pan and zoom to a parcel. Show matching search results for the user to choose from; if there are no matches, show a clear no-results message and let the user edit the search. Selecting a result zooms to and highlights its parcel. A point inside one parcel selects it; a point outside all parcels shows that no parcel was selected. If a point is on a shared boundary or matches overlapping parcels, let the user choose among the matching parcels.
- **Parcel details:** Selecting a parcel opens a compact card that can be closed with a clearly labeled control. Show the address and parcel ID when available; zoning code and source-provided plain-language description when available; parcel area in acres, labeled as source-reported or geometry-calculated; and the flood-zone designation reported by the source. Identify the jurisdiction and show the provider and layer for each data item, with its effective or update date when available. Say when a source date is not provided. If a value or identifier is unavailable, label it "Unavailable."
- **Missing data and layer errors:** Distinguish a field with no matching record from a layer that is unavailable, failed to load, or does not cover the selected area. Explain which condition applies in the card or map. Do not treat missing flood data as evidence of no flood risk; show only the designation reported by the source and identify when it is unavailable.
- **Interaction and access:** Make search, layer controls, result selection, map zoom and pan, and parcel-card controls usable by keyboard with visible focus. Do not use color alone to distinguish layers or status; pair color with patterns, outlines, labels, or symbols. Provide accessible names for controls, announce search results and errors to assistive technology, and make parcel results available without requiring direct map interaction. Meet WCAG 2.1 Level AA for applicable interface content. Adapt the map controls, legend, search results, and parcel card to narrow screens without obscuring the selected parcel.

## Platform and structure
- Build a static web app with Leaflet.js and publish it on GitHub Pages. Document the GitHub Pages publishing source (branch and folder) and setup steps in `README.md`.
- Keep the app in a single `index.html` file, with its HTML, CSS, and JavaScript together so there is no build step or application server.
- Cover all of Utah County, including its cities. Use county and city GIS services as available, and make geographic or layer coverage gaps visible to users.
- Use queryable parcel features for map selection and parcel attributes. Document which services provide the basemap, displayed layers, address search, and parcel queries; a rendered map layer alone may not provide the features and attributes needed for search and parcel details.
- Load parcel features for the current map area or selected parcel rather than downloading all county parcel geometries at once. Request only the fields needed for display, respect service pagination and rate limits, and provide clear loading, retry, and unavailable states.
- Because GitHub Pages is static, the app must access public data services directly from the browser. Use services that permit the required browser requests and document their CORS, rate-limit, licensing, and attribution requirements. Do not put secrets in the page. If a required source needs a server-side proxy or credentials, resolve that architecture constraint before implementation.
- Pin the Leaflet.js version and document how its JavaScript and CSS are loaded, along with the service URLs and layer purposes, in `README.md`.
- Project files: `index.html` for the app, `README.md` for setup and data-source notes, and `prompt-logs/<github-username>.md` for the required individual project log.
- Show parcel area in acres. Label every number shown to the user with its unit.

## Validation cases

For each case, describe the starting conditions, action, and expected result.

| ID | Requirement | Starting conditions and action | Expected result |
| --- | --- | --- | --- |
| VAL-1 | REQ-1 | TBD | TBD |

## Validation plan

Run normal-flow checks against the public GIS sources using known parcels and record the source and date used. For missing-data and failure checks, use representative records or simulate unavailable and malformed service responses. For each run, record the test ID, browser and viewport, source/layer and date, action, actual result, pass/fail, and screenshot or network evidence. A check passes only when the visible behavior matches the expected result and data is traceable to the identified source. Once requirements are numbered, map these plan items to the formal validation cases above.

| ID | What to test, including break attempts | Expected result | How to tell it passed |
| --- | --- | --- | --- |
| VP-1 | Load the app with public services available on desktop and a narrow viewport. | Utah County map, parcel boundaries, enabled layers, legend, search, and controls appear and remain legible. | Screenshot at each viewport; browser network panel shows required services loaded. |
| VP-2 | Search for a known address and a known parcel ID; choose a result. | Matching results appear; selecting one zooms to and highlights the correct parcel and opens its details. | Compare the displayed address/ID and highlighted parcel to the source record. |
| VP-3 | Search for a value with no matches and one with multiple matches. | No matches produce a clear no-results state; multiple matches are selectable and none is chosen arbitrarily. | Capture each result state and verify the user can revise the search or choose a result. |
| VP-4 | Click inside a parcel, outside all parcels, on a shared boundary, and where parcels overlap. | One containing parcel is selected; outside clicks return no parcel; boundary or overlapping matches prompt a choice. | Compare selected IDs with parcel geometries; verify no arbitrary selection. |
| VP-5 | Open details for parcels with complete and missing zoning fields. | Show available zoning codes and only source-provided plain-language descriptions; retain the code and label a missing description "Unavailable." | Compare each displayed field to the identified source record. |
| VP-6 | Check source-reported and geometry-calculated area, including a very small parcel and invalid or missing geometry. | Identify the area method, convert documented units correctly, apply display rounding (including `<0.01 acres`), and show unavailable rather than zero for invalid/missing area. | Compare with a hand-checked calculation or provider value and verify displayed units/rounding. |
| VP-7 | Select parcels in a mapped flood zone and parcels intersecting multiple zoning or flood categories. | Show source-reported categories and indicate partial/multiple coverage where applicable; do not infer a single category without a source rule. | Compare card values and coverage indications with source layers and parcel geometry. |
| VP-8 | Test a field with no matching record and a parcel outside a layer's coverage. | Label the value unavailable and distinguish missing records from areas the source does not cover; never imply missing flood data means no risk. | Verify the displayed state against source query results and coverage metadata. |
| VP-9 | Break a layer request by blocking it or simulating a timeout/server error; leave other services available. | Identify the failed/unavailable layer, avoid presenting failure as an empty result, and keep unaffected map data usable. | Browser network panel shows the induced failure and the UI reports the matching error state without fabricated values. |
| VP-10 | Check provider/layer attribution and dates, including a source that supplies no effective/update date. | The data-sources note maps fields to providers/layers, distinguishes source dates from retrieval date, and states when a source date is not provided. | Compare the note with service metadata and the recorded retrieval date. |
| VP-11 | Use the map, search, layer controls, results, and parcel card with keyboard only; then resize to a narrow screen. | Controls are keyboard-operable with visible focus; layers/status are not distinguished by color alone; the map and card remain usable without obscuring key content. | Complete the flow without a pointer and record keyboard/focus and narrow-viewport screenshots. |
| VP-12 | Open the published GitHub Pages app with required public services; inspect requests and shipped page configuration. | The static page loads without an application server, required browser requests succeed, attribution is present, and no credentials/secrets are embedded. | Verify the deployed URL, browser network results, visible attribution, and page configuration. |

## Open questions

- Which exact county and city services cover each required layer, and which source is authoritative when records conflict?
- Which address-search provider will be used, and what are its coverage, privacy, licensing, and browser-access requirements?
- What accuracy tolerance should apply to geometry-calculated parcel area, and how should a computed value be handled when it materially differs from a provider-reported area?
- What initial-load and search response targets, supported browsers, and narrow-screen sizes should the app meet?

## Team Workflow
- Michael: I wrote and planned out the purpose, inputs, and calculations of the specs as well as ran the AI over any suggestions it had for those suggestions of the specs. I will physically tell the AI to make the code from the specs and make minor edits to it

- Matthew
  - I wrote the outputs and out of scope parts of the spec, I created the validation plan and I
 will ensure the Final Spec stays up to date - make sure the ai updates the spec according the our changes and what we want
  - design touch ups and UI suggestions

- Ben: I wrote the Users, Screens, and Platform and Structure sections of the spec. I'm going to do periodical reviews of the ongoing coding process to make small tweaks and assure the app runs well. I'm going to write the README at the end of the process.

## Final Spec / Additional Changes

This section records implemented behavior and decisions that were added beyond or
refined from the original draft specification. It is append-only: future work must
add a dated entry and must not remove or rewrite earlier entries.

### Ben Kofoed (`bkofoed1`)

- **2026-12-01 through 2026-12-03 — specification contributions**
  - Added and refined the Users section, including professional audiences and the
    early-screening purpose.
  - Added detailed Screens requirements for the first map view, property search,
    parcel details, missing-data states, keyboard interaction, visible focus,
    narrow-screen behavior, and WCAG 2.1 Level AA accessibility.
  - Added static GitHub Pages structure, countywide scope, queryable GIS service,
    browser/CORS, secret-free deployment, and project-file requirements.
- **2026-12-07 — Stage 5 publication documentation**
  - Documented the `main` branch and repository-root publishing source in
    `README.md`.
  - Added the expected project site URL and the repository settings steps required
    to enable GitHub Pages.
  - Added a Stage 5 status section recording that the live GitHub Pages validation
    (`VP-12`) remains unpassed because Pages has not been enabled and the live
    site currently returns not found.

### Matthew Ellis (`25MatthewEllis`)

- **2026-12-03 — specification contributions**
  - Replaced lot-area terminology with the consistently used "parcel area."
  - Clarified that displayed parcel area is informational rather than surveyed or
    legally definitive.
  - Added the selected-parcel source note, unavailable-value behavior,
    source-provider/layer attribution, source dates, and retrieval-date distinction.
  - Limited advanced GIS scope, including interactive measuring and exporting.
- **2026-12-03 — validation and workflow contributions**
  - Created the break-test validation plan, including missing data, unavailable
    services, malformed or failed requests, boundary/overlap cases, accessibility,
    narrow screens, and GitHub Pages deployment.
  - Added and maintained the Team Workflow responsibilities and UI/design
    touch-up responsibility.

### Michael Joras (`mjoras1`)

- **2026-12-04 — Stage 1 GIS implementation preparation**
  - Documented the UGRC Utah County parcel, UGRC address-point, FEMA NFHL,
    OpenStreetMap, and Provo zoning sources in `README.md`.
  - Added source fields, spatial references, coverage, CORS, attribution, licensing,
    update-date findings, and known countywide-zoning gaps.
- **2026-12-04 — Stage 2 app shell**
  - Pinned Leaflet 1.9.4 and built the static `index.html` map shell.
  - Added the Utah County default extent, OpenStreetMap basemap, responsive sidebar,
    layer legend, status messaging, and accessible control structure.
- **2026-12-04 — Stage 3 parcel lookup and details**
  - Added address search, exact parcel-ID search, broad-result selection, and
    no-result handling.
  - Added current-extent parcel loading at zoom level 14 or closer, a 2,000-feature
    count cap, pagination, required-field limits, and zoom-in guidance.
  - Added map-click parcel lookup, direct selection for one match, and user choice
    for multiple matches.
  - Grouped repeated source records from a multipart parcel before showing details.
  - Added source-reported parcel area, spherical geodesic geometry fallback using
    an Earth radius of 6,371,008.8 meters, acre conversion by 43,560 square feet,
    two-decimal display rounding, and `<0.01 acres` display for positive rounded-zero
    values.
  - Added a 1% maximum relative-error area target and a 20-parcel sample check.
  - Added retrieved/source date separation, jurisdiction identification, address
    fallback from address points, and unavailable values.
- **2026-12-04 — Stage 4 overlays and state handling**
  - Added parcel, Provo zoning, and FEMA flood overlays with independent controls.
  - Limited parcel/overlay requests to the current map extent and enforced
    1,500-feature overlay caps.
  - Added distinct zoning category colors and a dynamic legend, while limiting
    unreadable legends to 32 zoning categories.
  - Added FEMA translucent blue hatch patterns and dashed flood outlines.
  - Added separate loading, unavailable, coverage-gap, retry, and success states for
    parcel, zoning, and flood layers.
  - Added one automatic retry plus a manual retry control for failed or timed-out
    zoning and flood requests.
  - Added live assistive-technology announcements, keyboard-operable controls, and
    visible focus.
  - Added mixed-result handling for intersecting flood categories and cautioned
    against interpreting missing flood matches as no flood risk.
- **2026-12-04 — validation additions**
  - Recorded desktop and 390 × 844 CSS-pixel narrow-viewport checks.
  - Checked address and parcel-ID searches, no-result and broad-result states,
    parcel-area fallback, service-failure/retry behavior, keyboard operation,
    attribution, unavailable source dates, and overflow.
  - Left shared-boundary, parcel-overlap, invalid-geometry, formal `VAL-1`, and
    live GitHub Pages validation as pending or incomplete items.
