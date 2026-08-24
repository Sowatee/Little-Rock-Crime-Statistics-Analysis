# Little Rock Crime Analysis

A geospatial and statistical analysis of murder and non-negligent homicide in Little Rock, Arkansas, testing
whether a neighborhood's position relative to Interstate 630 is associated with carrying a disproportionate
share of the city's homicides. Built as the Western Governors University D502 Data Analytics Capstone.

Interstate 630 has long been treated as a dividing line in Little Rock, and the city's history of segregation
and concentrated poverty is still visible on a map. This project puts that idea to a test. Every homicide
record from 2017 through 2025 is mapped to the neighborhood it occurred in, each neighborhood is labeled
North, South, or Other based on where it sits relative to the interstate, and a chi-square test of
independence checks whether zone and disproportionate share are related. The work follows the CRISP-DM
methodology and ends in a published Tableau Public dashboard aimed at homebuyers and city leadership.

## Result

Zone and disproportionate share are **not** independent. The null hypothesis is rejected.

| Statistic | Value |
| --- | --- |
| Chi-square | 17.238 |
| p-value | 0.00018 |
| Degrees of freedom | 2 |
| Alpha | 0.05 |
| Decision | Reject the null hypothesis |

Contingency table of neighborhoods by zone and disproportionate status:

| Zone | Not disproportionate | Disproportionate | Total |
| --- | --- | --- | --- |
| North | 36 | 0 | 36 |
| South | 36 | 9 | 45 |
| Other | 94 | 3 | 97 |
| **Total** | **166** | **12** | **178** |

Of the 12 neighborhoods flagged as disproportionate, 9 sit south of I-630 and none sit north of it. The
remaining 3 fall in the Other zone, and all 3 are geographically south of I-630 but east of I-30, so the zone
rules placed them outside the corridor. Every disproportionate neighborhood is on the south side of the line.

Incident totals run in the same direction. Of the 274 incidents in the study window, 196 occurred in the
South zone, 60 in Other, and 18 in the North. The 12 disproportionate neighborhoods are under 7 percent of
the city's 178 neighborhoods but account for 193 incidents, or 70.4 percent of the citywide total. Only 48
neighborhoods recorded any homicide at all.

## Repository contents

| Path | Description |
| --- | --- |
| [Jupyter Notebook/little_rock_crime_analysis.ipynb](Jupyter%20Notebook/little_rock_crime_analysis.ipynb) | The full pipeline: filtering, spatial joins, zone classification, and the chi-square test |
| [Jupyter Notebook/Little_Rock_Police_Department_Statistics_2017_to_Year_to_Date.csv](Jupyter%20Notebook/Little_Rock_Police_Department_Statistics_2017_to_Year_to_Date.csv) | Raw LRPD incident data, 131,070 records across 14 columns |
| [Jupyter Notebook/TIGER/place/](Jupyter%20Notebook/TIGER/place/) | Census TIGER/Line place boundaries for Arkansas, used to isolate Little Rock city limits |
| [Jupyter Notebook/TIGER/roads/](Jupyter%20Notebook/TIGER/roads/) | Census TIGER/Line primary and secondary roads for Arkansas, source of the I-30, I-430, and I-630 geometries |
| [Jupyter Notebook/TIGER/neighborhoods/](Jupyter%20Notebook/TIGER/neighborhoods/) | Little Rock neighborhood association boundary shapefile |
| [Little_Rock_Neighborhood_incidents.csv](Little_Rock_Neighborhood_incidents.csv) | Notebook output, 178 neighborhoods with geometry, zone, incident count, disproportionate flag, and rank |
| [Tableau_workbook_full.twb](Tableau_workbook_full.twb) | Tableau dashboard built on the neighborhood-level output |

## Data sources

All four sources are public and in the public domain. None of them were altered, and every cleaning step
happens in the notebook so the analysis can be traced back and reproduced.

- **Little Rock Police Department Statistics, 2017 to Year to Date.** Incident-level crime reports with
  offense codes, dates, and geocoded coordinates, downloaded from data.littlerock.gov.
- **Little Rock Neighborhood Associations.** Neighborhood boundary export, also from data.littlerock.gov.
- **[U.S. Census Bureau TIGER/Line Shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html).**
  Arkansas place boundaries for the city limits filter, plus
  [primary and secondary roads](https://catalog.data.gov/dataset/tiger-line-shapefile-current-state-arkansas-primary-and-secondary-roads)
  for the interstates. The roads file was added mid-project, since nothing in the other three sources
  actually draws I-630 and the zone labels could not be assigned without it.

## Method

The notebook runs in five stages.

**Stage 1, filtering.** Records without latitude and longitude are dropped. Street addresses are entered by
hand and cannot be trusted as a source of truth, whereas coordinates are geocoded automatically, so
coordinates are the only accepted location signal. The surviving points are spatially joined against the
TIGER place boundary for Little Rock (`PLACEFP == '41000'`) to remove a cluster of incidents recorded outside
city limits.

**Stage 2, neighborhood assignment.** The neighborhood shapefile is reprojected from EPSG:4326 to EPSG:4269
to match the incident data, then each incident point is joined to the neighborhood polygon that contains it.
Duplicates created by overlapping polygons are collapsed on `INCIDENT_NUMBER`, and incidents that fall
outside every neighborhood boundary are dropped as noise.

**Stage 3, zone classification.** The interstate geometries are dissolved into one continuous line per
highway, and everything is reprojected to EPSG:26915 (UTM 15N) so distance comparisons are made in meters
rather than degrees. Each neighborhood's centroid is then compared to the nearest point on each interstate:

- West of I-430 or east of I-30 becomes `Other`. I-630 only runs through the central part of the city, so
  these two highways bound the corridor where the question is meaningful.
- Inside that corridor, north of I-630 becomes `North`.
- Inside that corridor, south of I-630 becomes `South`.

This yields 97 `Other`, 45 `South`, and 36 `North`. Because of the angle of I-30, a handful of neighborhoods
that sit geographically south of I-630 land east of I-30 and are labeled `Other`. They were left there
deliberately, since moving them into `South` would only strengthen the observed pattern.

**Stage 4, final cleaning.** Records are narrowed to `MURDER & NONNEGLIGENT MANSLAUGHTER`. Incident
timestamps are parsed, and 2026 records are removed because the year is still partial and would understate
that year against the complete ones. 274 incidents remain, covering 2017 through 2025.

**Stage 5, chi-square test.** Each neighborhood gets its incident count. Any neighborhood more than one
standard deviation above the citywide mean is flagged `DISPROPORTIONATE = YES`, which is 12 of 178. Zone is
crossed against that flag and tested with `scipy.stats.chi2_contingency`. The neighborhood table is then
ranked by incident count and exported for Tableau.

### Record funnel

| Step | Records |
| --- | --- |
| Raw LRPD data | 131,070 |
| Has coordinates | 123,768 |
| Inside city limits | 122,415 |
| Deduplicated after neighborhood join | 113,255 |
| Matched to a neighborhood | 75,063 |
| Murder and non-negligent manslaughter, 2017 to 2025 | 274 |

## Running the notebook

Requires Python 3 with pandas, numpy, geopandas, shapely, and scipy.

Launch Jupyter from the [Jupyter Notebook/](Jupyter%20Notebook/) directory, since the notebook reads the
source CSV and shapefiles by relative path, and run the cells top to bottom. The final cell writes
`Little_Rock_Neighborhood_incidents.csv` to the repository root.

## Tableau dashboard

[Interactive dashboard has been published to Tableau Public](https://public.tableau.com/app/profile/james.prescott/viz/LittleRockmurdernon-negligenthomicide/Dashboard)

[Tableau_workbook_full.twb](Tableau_workbook_full.twb) contains six worksheets, which are Neighborhood map,
Rank, Zone, Total Incidents, Share of Total Incidents, and Disproportionate, assembled into a single
dashboard.

The KPI cards sit at the top and carry the headline figures for whatever neighborhood is selected, including
its incident total, its share of the citywide total, its rank, its zone, and its disproportionate status. The
zone bar chart lays out the comparison behind the chi-square test in one view. The ranked horizontal bar
chart orders the highest-share neighborhoods into a list a reader can work from directly. The map shows every
neighborhood against the road network with the disproportionate ones in red, which makes the clustering south
of I-630 visible without reading a single number.

Two filters drive the dashboard. A neighborhood filter moves the view from the citywide picture down to any
single neighborhood, and a status filter narrows it to the flagged neighborhoods, the neighborhoods below the
threshold, or all of them together.

Note that the workbook's data connection points at `Little_Rock_Neighborhood_Murders.csv` with a `MURDERS`
column, while the notebook exports `Little_Rock_Neighborhood_incidents.csv` with an `INCIDENTS` column. On
opening the workbook, either point the connection at the exported file and remap the field, or rename the CSV
and its column to match.

### Output schema

| Column | Description |
| --- | --- |
| `NEIGHBORHOOD` | Neighborhood association name |
| `GEOMETRY` | Boundary polygon, WKT in EPSG:4269 |
| `ZONE` | `North`, `South`, or `Other` |
| `INCIDENTS` | Murder and non-negligent manslaughter count, 2017 to 2025 |
| `DISPROPORTIONATE` | `YES` if more than one standard deviation above the citywide mean |
| `RANK` | Rank by incident count, ties sharing the lowest rank |

## Caveats

- Incidents without coordinates or outside mapped neighborhood boundaries are excluded, so the counts are a
  subset of all reported homicides rather than a complete census.
- The disproportionate flag is a distributional cutoff, not a rate. It counts raw incidents and does not
  adjust for neighborhood population or area.
- Zone assignment uses each neighborhood's centroid, so a neighborhood straddling I-630 is assigned wholly to
  one side.
- Two of the six expected counts fall just under the conventional minimum of 5, at 2.43 for North and 3.03
  for South in the disproportionate column, which stretches the chi-square approximation. Neither falls below
  1, and the p-value sits far below the alpha rather than near it.