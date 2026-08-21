---
title: Integration Workflow
impact: CRITICAL
tags: workflow, saved-locations, beam, features-api, getting-started
---

## Integration Workflow

Follow this sequence for every PredictHQ integration. Deviating from it —
especially skipping Beam — is the most common cause of poor outcomes.

### Step 1 — Create Saved Locations

Create a Saved Location for each business location using `POST /v1/saved-locations`.
Supply `origin_geojson` as a GeoJSON Feature wrapping a Point geometry. Do not specify
a `geojson` area manually — the API automatically calculates and stores a Predicted
Impact Area boundary calibrated for the location's industry and geography.

```json
{
  "name": "Store - Chicago Loop",
  "industry": "retail",
  "origin_geojson": {
    "type": "Feature",
    "geometry": {
      "type": "Point",
      "coordinates": [-87.6298, 41.8781]
    }
  }
}
```

Always specify `industry`. Leaving it as `other` degrades the quality of the
Predicted Impact Area and downstream Beam results.

Refresh Saved Locations monthly. Use `PUT /v1/saved-locations/{location_id}` with
the same `origin_geojson` and no `geojson` — this triggers recalculation of the
Predicted Impact Area using PredictHQ's latest models. PUT fully replaces the record,
so resend the other fields you want to keep as well.

### Step 2 — Run Beam Analysis

Create a Beam analysis for each location using `POST /v1/beam/analyses`. Link it to
the Saved Location and supply historical demand data.

```json
{
  "name": "Chicago Loop - Retail Demand",
  "location": {
    "saved_location_id": "sav_abc123"
  },
  "demand_type": {
    "industry": "retail",
    "interval": "day",
    "unit_descriptor": "Number of Transactions"
  }
}
```

Beam runs feature importance analysis to identify which event categories drive demand
at that specific location. The output is stored against the analysis and referenced
via `analysis_id`.

- Describe the unit of demand in `unit_descriptor` — free text, e.g. `Sales` or
  `Occupancy Rate`
- Set `week_start_day` only when `interval` is `week`, where it is required
- Do **not** manually set rank levels — let Beam determine them
- Refresh Beam at least monthly by appending new demand data to the existing analysis
- Do **not** delete and recreate analyses — append to them

### Step 3 — Use Features API with `beam.analysis_id`

Once Beam has completed, call `POST /v1/features/` with `beam.analysis_id`:

```json
{
  "active": {
    "gte": "2024-01-01",
    "lte": "2024-03-31"
  },
  "beam": {
    "analysis_id": "ana_xyz789"
  }
}
```

Using `beam.analysis_id` automatically:
- Applies the correct location boundary
- Derives the aggregation interval from the analysis
- Filters to event categories Beam identified as relevant
- Applies the correct rank thresholds for the location
- Returns pre-engineered daily or weekly features ready for model input

**Do not** also specify `location`, `interval`, or individual `phq_*` features in
the request body when using `beam.analysis_id`. These are mutually exclusive with
`beam` and the request will be rejected with a validation error.

### Step 4 — Events API for Drill-Down

Use `GET /v1/events/` with `beam.analysis_id` when you need to identify the specific
events driving a signal — for dashboards, anomaly investigation, or operational planning.
This is exploratory context, not the primary data path for forecasting.

As on the Features API, do not combine `beam.analysis_id` with location, category or
rank parameters — `saved_location.location_id`, `within`, `category`, `country`,
`place.*`, `placekey`, and every `rank`/`local_rank` parameter are mutually exclusive
with it.
