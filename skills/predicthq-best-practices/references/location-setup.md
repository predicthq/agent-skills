---
title: Location Setup
impact: HIGH
tags: saved-locations, predicted-impact-area, geographic-scope, industry
---

## Location Setup

Defining geographic scope correctly is the foundation of a good integration.
Getting it wrong affects every downstream API call.

### Use Saved Locations — always

Create a Saved Location for every business location. Do not pass raw lat/lon
coordinates to the Features API or Events API directly when a Saved Location exists.

Saved Locations are:
- Persistent and named — reference them by `saved_location_id` across all APIs
- Enriched asynchronously — Predicted Impact Area is calculated and stored automatically
- The only way to use polygon-based boundaries with PredictHQ APIs

### Use `origin_geojson`, not a manually specified boundary

When creating a Saved Location, supply `origin_geojson` as a GeoJSON Point.
Do not specify the `geojson` area manually.

```json
{
  "name": "Hotel - Manhattan Midtown",
  "industry": "accommodation",
  "origin_geojson": {
    "type": "Point",
    "coordinates": [-73.9857, 40.7580]
  }
}
```

PredictHQ automatically calculates a Predicted Impact Area boundary from the point,
calibrated for the location's industry and local geography.

### Do not hardcode a radius

A fixed radius is almost always either too wide (adding noise) or too narrow
(missing real demand drivers). The right catchment area varies by location, industry,
and local geography in ways that are not intuitive.

Predicted Impact Area, calculated automatically from `origin_geojson`, accounts for
these factors and produces better results than any manually-chosen radius.

### Always specify industry

Industry calibrates baselines for catchment area size, rank thresholds, and impact
patterns before Beam runs. Set it on the Saved Location, the Beam analysis, and
Features API calls.

Supported industries: `accommodation`, `restaurants`, `retail`, `parking`, `cpg`,
`tourism`, `marketing`, `transportation`, `other`

Leaving industry as `other` degrades the quality of every downstream result.

### Refresh Saved Locations monthly

Predicted Impact Area calculations improve over time as PredictHQ's models are updated.
Refreshing allows those improvements to take effect.

Use `PUT /v1/saved-locations/{location_id}` with the original `origin_geojson` —
this triggers a recalculation of the Predicted Impact Area.

### One Saved Location per business location

Do not reuse a single Saved Location across geographically distinct locations.
Event impact is location-specific. A Saved Location for a Manhattan hotel does not
apply to a Brooklyn restaurant.
