---
title: Common Mistakes
impact: HIGH
tags: mistakes, anti-patterns, beam, features-api, saved-locations
---

## Common Mistakes

These errors appear consistently in PredictHQ integrations. Each one degrades
results or adds unnecessary complexity.

### Skipping Beam and querying all event categories

The most common mistake. Without Beam, any category selection is a guess.
Querying all categories adds noise and degrades model performance.

Always run Beam before using the Features API or Events API.
If historical demand data is not yet available, begin gathering it and use
Beam as soon as sufficient history exists.

### Using Events API as the forecasting data source

Looping over events, counting them per day, and using that count as a model
feature reinvents the Features API — badly.

**Incorrect:**
```python
# Do not do this
events = client.events.search(location=..., active__gte=..., active__lte=...)
daily_counts = count_events_by_day(events)
model.fit(X=daily_counts, y=demand)
```

**Correct:**
```python
# Use the Features API
features = client.features.obtain_features(
    active={"gte": start, "lte": end},
    beam={"analysis_id": analysis_id},
)
model.fit(X=features, y=demand)
```

Raw event counts ignore attendance magnitude, event duration, and the lead/lag
demand effects that events produce. The Features API handles all of this correctly.

### Using a hardcoded radius

Guessing a radius (e.g. "1 mile feels right") is almost always either too wide
or too narrow. Use Saved Locations with `origin_geojson` and let Predicted Impact
Area calculate the boundary automatically.

### Not specifying industry

Industry calibrates rank thresholds, catchment area size, and impact patterns.
Leaving it as `other` degrades every downstream result. Always set industry on
Saved Locations, Beam analyses, and Features API calls.

### Sharing one Beam analysis across multiple locations

Event impact is location-specific. A Beam analysis for one location does not apply
to another. Create one Beam analysis per location.

### Not refreshing Saved Locations and Beam analyses

PredictHQ's models improve over time and event dynamics shift. Refresh Saved
Locations and Beam analyses at least monthly to keep results current.

### Specifying `location`, `interval`, or individual features alongside `beam.analysis_id`

When using `beam.analysis_id` in a Features API call, do not also specify
`location`, `interval`, or individual `phq_*` feature names. These are mutually
exclusive with `beam` — the analysis determines them, and including any of them
returns a validation error rather than overriding the calibration.

```json
// Incorrect — mutually exclusive with beam; returns a validation error
{
  "beam": { "analysis_id": "ana_xyz" },
  "interval": "day",
  "phq_attendance_concerts": { "stats": ["sum"] }
}

// Correct — let beam.analysis_id determine location, interval, and features
{
  "beam": { "analysis_id": "ana_xyz" }
}
```

### Not refreshing Beam when demand patterns change

New venues, seasonal shifts, and changes in local event activity affect which
events drive demand. Refresh Beam monthly by appending new demand data to the
existing analysis — do not delete and recreate it.