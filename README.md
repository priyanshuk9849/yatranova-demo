# YatraNova — Travel Planner

**Interactive, account-free browser experience**

Plan a trip using a curated catalog, evidence-linked attraction notes and transparent budget calculations.

[Open the live planner](https://priyanshuk9849.github.io/yatranova-demo/)

## Features

- Explore 11 curated destinations and 47 attraction records.
- Search a dated directory covering 36 states/UTs and 790 districts.
- Enter total or per-traveller budgets and compare three estimated trip allocations.
- Generate day-wise itineraries with known weekly closures avoided, planning buffers and dated source notes.
- Download an itinerary snapshot without submitting personal data to a backend.

## Run locally

```bash
python -m http.server 8000
```

Open http://localhost:8000. The browser application uses HTML, CSS and JavaScript; no server runtime or account is required.

## Data and scope

Administrative directory: [LGD](https://lgdirectory.gov.in/) · [dated snapshot](https://ramseraph.github.io/opendata/lgd/) · [Government Open Data License](https://data.gov.in/Godl). Attraction sources are linked in the planner. Illustrative scenery is not a real location photograph.

Costs are estimates; published attraction facts are dated and must be rechecked before visits. No confirmed fares, availability, live road routing, bookings, hosted AI inference or persistent backend is included. The separate private full-stack project is not exposed here.
