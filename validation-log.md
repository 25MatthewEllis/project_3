# Validation Log

Updated December 8, 2026. This log distinguishes browser checks from local code
simulations. Selected browser screenshots are retained in
[`validation-screenshots/`](./validation-screenshots/) as evidence for the mapped
cases below.

## Retained validation screenshots

The following screenshots are retained in the repository because they document
visible outcomes more clearly than text alone:

| Formal case | Screenshot | Observed evidence |
| --- | --- | --- |
| VAL-3 | [No-match result](./validation-screenshots/val-3-no-match.jpg) | The app displayed "No matching address or parcel ID was found." |
| VAL-3 | [Multiple-match result](./validation-screenshots/val-3-multiple-match.jpg) | The app listed selectable address matches and selected none automatically. |
| VAL-4 | [Inside-parcel click](./validation-screenshots/val-4-inside.jpg) | The map click loaded parcel details for parcel `020310018`. |
| VAL-4 | [Outside-parcel click](./validation-screenshots/val-4-outside.jpg) | The app displayed "No parcel was found at this location." |
| VAL-7 | [Small source-reported area](./validation-screenshots/val-7-small-area.jpg) | Parcel `526300003` showed a positive area below 0.01 acres as `<0.01 acres`. |
| VAL-7 | [Invalid-area simulation](./validation-screenshots/val-7-invalid-area.jpg) | The synthetic invalid-area case showed `Unavailable`, not zero. |
| VAL-8 | [Multiple zoning categories](./validation-screenshots/val-8-multiple-zoning.jpg) | Parcel `381690004` showed `R16`, `PF`, and `R18PD` with a partial-coverage note. |
| VAL-10 | [Zoning timeout retry](./validation-screenshots/val-10-zoning-timeout.jpg) | The zoning lookup showed unavailable after retry and provided "Retry zoning lookup." |
| VAL-11 | [Parcel details and source fields](./validation-screenshots/val-11-parcel-details.jpg) | Parcel details showed source and retrieval dates and field-level source attribution. |

## Area tolerance

The existing area-method check recorded in [README.md](./README.md) compared 20
sampled parcel IDs with provider-reported acreage. All 20 were within the selected
maximum 1% relative error; the largest observed difference was 0.817%. The area
calculation was not changed or rerun during this closeout.

## Formal case mapping

| Formal case | Plan item |
| --- | --- |
| VAL-1 | VP-1 |
| VAL-2 | VP-2 |
| VAL-3 | VP-3 |
| VAL-4 and VAL-5 | VP-4 |
| VAL-6 | VP-5 |
| VAL-7 | VP-6 |
| VAL-8 | VP-7 |
| VAL-9 | VP-8 |
| VAL-10 | VP-9 |
| VAL-11 | VP-10 |
| VAL-12 | VP-11 |
| VAL-13 | VP-12 |

VP-4 combines the single-parcel/outside-point cases with shared-boundary and
overlap cases, so both VAL-4 and VAL-5 map to it. No requirement IDs were added.

## Historical VP-12 deployment failures and retests

These earlier checks are retained from the deployment records in [README.md](./README.md).

| Date and time | Check | Result |
| --- | --- | --- |
| December 7, 2026; time not recorded | GitHub Pages API and expected site URL | Pages and latest-build endpoints returned HTTP 404, no deployment was listed, and the site showed GitHub Pages' “Site not found” page. Repository metadata reported `has_pages: true`. Fail; no browser test was possible. |
| December 7, 2026, 18:44 MST | Recheck after publishing source was set | The Pages build for commit `0177b35` remained queued and the expected site returned HTTP 404. UGRC, FEMA, and Provo public-service checks returned HTTP 200. Fail; VP-12 remained pending. |
| December 7, 2026, 19:03 MST | Publication and dependency HTTP checks | The Pages build for commit `0f7a061` succeeded; the site and listed public dependencies returned HTTP 200. No browser validation was run then. VP-12 remained pending. |

## Closeout checks

### Browser test — published app (VP-12)

- Browser viewport: 1024 × 768 CSS pixels.
- Opened `https://25matthewellis.github.io/project_3/`; the app and map rendered.
- Searched `1411 W ARTHUR DR`, selected parcel `361430003`, and confirmed parcel
  details loaded with Provo zoning `LDR` and FEMA flood zone `X`.
- Browser performance entries showed HTTP 200 for address search, parcel
  searches, Provo zoning detail/overlay requests, and FEMA detail/overlay
  requests. The page itself returned HTTP 200 when fetched from the browser.
- Visible attribution included Leaflet, OpenStreetMap contributors, UGRC
  UtahAGRC, FEMA, and Provo City. The deployed HTML was 64,131 bytes and the
  credential-like configuration scan found no matches. Map tiles were visible;
  their performance entries reported status 0, so no tile HTTP status is claimed.
- **Outcome: Pass.** VP-12 / VAL-13 browser requirements were verified. No
  screenshot was captured.

### Local browser code simulations

These tests ran on `file:///.../index.html` in a browser. Fetch responses were
intercepted only in the page for the duration of each simulation; no parcel
records, service data, or app files were changed by the tests.

| Case | Action and observed result | Outcome |
| --- | --- | --- |
| VP-4 boundary/overlap behavior | Supplied synthetic adjacent polygons sharing a boundary, then synthetic overlapping polygons, to the existing point-selection function. In both runs the UI displayed two parcel choices and said none was selected automatically. | Boundary/overlap choice behavior passed (VAL-5). VP-4 remains partial: real inside-parcel and outside-parcel clicks were not checked in this closeout. |
| VP-8 missing-record behavior | Returned empty zoning and FEMA feature responses for a synthetic Provo parcel. The card said no matching Provo zoning record was returned and that no FEMA feature does not mean there is no flood risk. For a synthetic Alpine parcel, the card said no verified zoning source is configured and retained the FEMA caveat. | Simulated missing-record versus outside-coverage behavior passed (VAL-9). |
| VP-9 zoning timeout | Opened the local-only `?simulateZoningTimeout=1` URL and selected a synthetic Provo parcel. The card showed “Zoning layer unavailable after retry” and “Retry zoning lookup”; the FEMA lookup returned zone X. The first automated wait used the hidden map-overlay retry selector and timed out; inspection with the parcel-card retry selector confirmed the retry button was visible. | Retest passed (VAL-10). |

## Remaining checks

- VP-4 / VAL-4: test known real inside-parcel and outside-parcel map points.
- VP-6 / VAL-7: test a positive area that rounds below 0.01 acres. Missing and
  invalid geometry are now covered by the local area display tests below. The
  existing source-reported and geometry-calculated area cases remain documented
  in README.md.
- VP-7 / VAL-8: test a real parcel intersecting multiple zoning or flood
  categories and confirm the partial-coverage caveat.
- No other browser checks were run for this closeout. Prior browser results remain
  recorded in README.md; no additional screenshots are claimed.

## Local area display test mode

Browser tests were run on the local-file origin with the opt-in area test URLs.
The missing-geometry case used `PARCEL_ACRES: null` and `geometry: null`; the
invalid-geometry case used `PARCEL_ACRES: null` and a polygon containing an
out-of-range latitude. In both cases the parcel card showed
`Parcel area: Unavailable (Area or parcel geometry is unavailable)`, never zero.
No parcel, zoning, or FEMA service requests were made. No screenshot was captured.

| Test URL | Result |
| --- | --- |
| `file:///Users/rental/Desktop/project_3/index.html?simulateArea=missing` | Pass: synthetic parcel displayed; area unavailable. |
| `file:///Users/rental/Desktop/project_3/index.html?simulateArea=invalid` | Pass: synthetic parcel displayed; area unavailable. |

With no `simulateArea` parameter, the local app followed its normal startup
path: it loaded parcel boundaries and overlays and left the selected-parcel card
empty. No app data or real parcel records were modified.

## Follow-up validation observations — December 7, 2026

The screenshots referenced by the user were not accessible in this workspace.
No screenshots are stored or referenced in this repository; the observations
below are recorded as user-reported or browser-observed text evidence.
Temporary screenshots were captured to inspect the local test states during this
follow-up and removed before completion; none are retained or cited here.

| Formal case | Plan item | Observation and evidence | Status |
| --- | --- | --- | --- |
| VAL-4 | VP-4 | A real local-browser map click at 40.457312984° N, 111.778123059° W selected parcel `020110081` and opened its details. A click at 40.45° N, 113.0° W returned “No parcel was found at this location” and left the card empty. The search box retained its prior parcel-ID text after the map click; this is a usability observation, not an app-code change. | Pass for inside/outside selection. |
| VAL-7 | VP-6 | Parcel `526300003` displayed `<0.01 acres (Source-reported by UGRC)` in the local browser. The `simulateArea=missing` and `simulateArea=invalid` local tests both showed “Unavailable,” not zero, as recorded above. | Pass for the reported-area rounding and missing/invalid area cases. |
| VAL-8 | VP-7 | Parcel `381690004` showed zoning categories `R16`, `PF`, and `R18PD`, followed by “Intersecting zones may cover only part of the parcel.” The browser result retained the R16 description and labeled the PF and R18PD descriptions unavailable. | Pass for this multi-category parcel. |
| VAL-5 | VP-4 | The earlier synthetic boundary/overlap fixtures prompted the user to choose, but no verified map click on a known shared boundary or known overlapping parcel is documented. An earlier click near parcel `361430003` returned two matches; its exact spatial relation was not established, so it is not counted as a real boundary/overlap test. | Pending real boundary and overlap map clicks. |

These mappings match the current [spec.md](./spec.md): VAL-4 and VAL-5 map to
VP-4, VAL-7 maps to VP-6, and VAL-8 maps to VP-7. The only remaining formal
validation case without the required real-map evidence is VAL-5; its simulated
choice behavior is recorded separately above.

## Current validation summary — December 7, 2026

This status summary reflects all evidence recorded in this log and
[README.md](./README.md). It supersedes the earlier “Remaining checks” list for
VAL-4, VAL-7, and VAL-8, which were completed in the follow-up observations.
Browser checks, user-reported browser observations, and local simulations are
identified in their evidence entries above; no screenshot files are retained.

| Formal case | Status | Evidence summary |
| --- | --- | --- |
| VAL-1 | Pass | Desktop, narrow-screen, county-wide, and Provo map/layer checks are recorded under VP-1 in README.md. |
| VAL-2 | Pass | Address and parcel-ID searches selected the expected parcels; see VP-2 in README.md. |
| VAL-3 | Pass | No-result and selectable multiple-result search behavior passed; see VP-3 in README.md. |
| VAL-4 | Pass | A real inside-parcel click selected parcel `020110081`; an outside click returned no parcel. The retained search text is noted as a usability observation above. |
| VAL-5 | Pending | Synthetic shared-boundary and overlap fixtures offered a choice, but known real shared-boundary and overlapping-parcel map clicks are not verified. |
| VAL-6 | Pass | Provo zoning details, unavailable descriptions, and outside-coverage handling are recorded in README.md and the local-browser observations above. |
| VAL-7 | Pass | Source-reported and geometry-calculated area checks, the 20-parcel comparison, `<0.01 acres`, and missing/invalid local simulations are recorded above and in README.md. |
| VAL-8 | Pass | Parcel `381690004` showed `R16`, `PF`, and `R18PD` with the partial-coverage note; the published parcel check also returned FEMA zone `X`. |
| VAL-9 | Pass | Local simulations distinguished empty zoning/FEMA results from outside verified zoning coverage and retained the flood-risk caveat. |
| VAL-10 | Pass | Failed-layer retries and a zoning-timeout simulation with FEMA still available are recorded above and in README.md. |
| VAL-11 | Pass | Attribution, source providers, and unavailable source dates were checked; see VP-10 in README.md. |
| VAL-12 | Pass | Keyboard interaction, visible focus, and narrow-screen layout were checked; see VP-11 in README.md. |
| VAL-13 | Pass | The published app, map, service requests, and visible attribution were checked in a browser; see the VP-12 closeout above. |

The documented area comparison passed its selected 1% maximum relative-error
tolerance: all 20 sampled parcels were within the limit, with a maximum
difference of 0.817%. No other formal validation case is currently pending.
