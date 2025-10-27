Welcome to the analytical wiki for the TIF Project: Net Zero Emission Urban Mobility.

## This documentation brings together:

* Empirical analyses of Auckland traffic using TomTom Move tools.
* R-based statistical and spatial analysis of congestion, travel times, and OD patterns.
* A Global City Literature Review comparing Auckland with global congestion pricing cases.

## Sections

```
Home: TomTom Move Analyses
│
├── Auckland Data Analyses
│   │
│   ├── Area Analysis – Auckland CBD
│   │   ├── Overview
│   │   ├── Data & Figures
│   │   ├── Key Findings
│   │   ├── R Workflow
│   │   └── Interpretation (Weekday–Weekend & Day-of-Week Patterns)
│   │
│   ├── Traffic Statistics – Auckland City (0700–0900)
│   │   ├── Overview
│   │   ├── Network Maps & Shapefiles
│   │   ├── Summary Statistics
│   │   ├── Speed Distribution Analysis (Weekday vs Weekend)
│   │   └── Next Steps (Segment-level R Analysis)
│   │
│   └── Origin–Destination Analysis
│       ├── Suburb-Level (LINZ polygons)
│       │   ├── Morning Peak (0700–0900)
│       │   ├── Evening Peak (1600–1800)
│       │   ├── OD Sankey Visuals
│       │   └── Socioeconomic Insights (NZDep links)
│       │
│       └── SA2-Level (Central Auckland)
│           ├── Midweek Morning Flows (Tues–Thurs)
│           ├── Chord & Desire Line Maps
│           └── Summary Tables & Key Routes
│
├── Global City Literature Review
│   ├── Overview & Purpose
│   ├── Thematic Comparison Table (Design / Behaviour / Equity)
│   ├── City Case Studies
│   │   ├── London
│   │   ├── Stockholm
│   │   ├── Milan
│   │   ├── Singapore
│   │   └── New York
│   ├── Synthesis & Lessons for Auckland
│   └── References & Further Reading
│
├── Weekly Updates
│   ├── Week 02 (w/b 13 Oct 2025)
│   ├── Week 03 (w/b 20 Oct 2025)
│   ├── Week 04 (Upcoming)
│   └── Archive – Previous Weeks
│
└── Code & Reproducibility
    ├── R Markdown Scripts
    │   ├── AucklandInnerCity-AreaAnalytics-R
    │   ├── AucklandInnerCity-AreaAnalytics-R-MidweekSimilarities
    │   ├── AucklandCity-ODAnalysis-Aug24-MidweekAM-Suburb
    │   └── AucklandCentral-ODAnalysis-Aug24-MidweekAM-SA2
    │
    ├── Data Inputs
    │   ├── TomTom CSVs
    │   ├── Shapefiles / GeoPackages
    │   └── Metadata Notes
    │
    └── Reproducibility Notes
        ├── Data Cleaning Steps
        ├── Visualisation Workflow
        └── Export Formats (HTML, PNG, GPKG)

```