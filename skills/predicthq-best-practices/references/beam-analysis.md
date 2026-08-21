---
title: Beam Analysis
impact: CRITICAL
tags: beam, feature-importance, analysis-id, demand-data, relevance
---

## Beam Analysis

Beam is not optional. It is the difference between adding signal and adding noise,
whether the use case is forecasting, staffing, pricing, operational planning, or
demand visibility.

### What Beam does

Beam runs feature importance analysis against a customer's historical demand data
to identify which event categories actually drive demand at each specific location.
The output is an `analysis_id` that configures Features API and Events API calls
automatically.

Without Beam, any event category selection is a guess. Skipping Beam leads to
noisy features, degraded model performance, and no systematic way to know
which events actually matter at your locations.

### Why generic feature selection fails

Event-driven demand has a statistical structure that breaks standard feature selection:
- **Sparse** — most days have no significant events
- **Heavy-tailed** — a small number of events create large spikes
- **Overlapping** — multiple event types often activate simultaneously

Beam is purpose-built for this structure. It produces stable, repeatable feature
importance results at the individual location level.

### Create one Beam analysis per location

Never share a Beam analysis across multiple locations. Event impact is location-specific.

```json
POST /v1/beam/analyses
{
  "name": "Sydney CBD Hotel",
  "location": {
    "saved_location_id": "sav_abc123"
  },
  "demand_type": {
    "industry": "accommodation",
    "interval": "week",
    "week_start_day": "monday",
    "unit_descriptor": "Occupancy Rate"
  }
}
```

Describe the unit of demand in `unit_descriptor` (free text). `week_start_day` applies
only to weekly analyses, where it is required.

### Always create the Saved Location first

Never create a Beam analysis without a Saved Location. The Beam analysis uses the
Saved Location's Predicted Impact Area polygon for geographic scope.

### Do not manually set rank thresholds

Let Beam determine the appropriate rank thresholds for each location. Hardcoding
rank levels overrides location-specific calibration and degrades results.

### Refresh Beam monthly — do not recreate it

Event dynamics shift over time as new venues open and seasonal patterns change.
Refresh Beam by appending new demand data to the existing analysis rather than
deleting and recreating it. Deleting an analysis loses the accumulated correlation
history.

### Using Beam results

Once Beam has completed, pass `beam.analysis_id` to the Features API or Events API:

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

Do not also specify `location`, `interval`, individual feature names, or event
categories alongside `beam.analysis_id`. The analysis determines them, and on the
Features API these fields are mutually exclusive with `beam` — including them
returns a validation error.

### Beam Group Analysis — use only when feature consistency is required

Beam Group Analysis applies the same feature set across a group of locations.
Use it only when a single model is trained on data from multiple locations and
requires identical inputs across all of them.

For most multi-location integrations, individual Beam analyses per location are
preferable — each location gets features calibrated to its own demand patterns.
Do not recommend Group Analysis simply because a customer has many locations.