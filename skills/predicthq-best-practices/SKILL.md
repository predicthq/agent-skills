---
name: predicthq-best-practices
description: >
  PredictHQ integration best practices for AI coding agents. Use when writing
  code that integrates with PredictHQ APIs, building demand forecasting features,
  setting up event-driven signals, or working with PredictHQ's Beam, Features,
  Events, Saved Locations, or Forecasts APIs. Covers the recommended integration
  workflow, API selection, location setup, Beam analysis, and common mistakes
  to avoid.
---

# PredictHQ Best Practices

Best practice guidelines for integrating PredictHQ into production systems.
PredictHQ provides real-world context — verified events, demand signals, and
ML-ready features — that improves forecast accuracy and AI inference quality.

## Rules

- [Integration Workflow](./references/integration-workflow.md) — the recommended
  step-by-step path from location setup to production features
- [API Selection](./references/api-selection.md) — when to use Features API vs
  Events API, and when to use the Forecasts API
- [Location Setup](./references/location-setup.md) — how to configure geographic
  scope correctly using Saved Locations and Predicted Impact Area
- [Beam Analysis](./references/beam-analysis.md) — how to run and use Beam to
  identify which events drive demand at each location
- [Common Mistakes](./references/common-mistakes.md) — the most frequent integration
  errors and how to avoid them

## Quick Reference

**Always follow this order:**
1. Create Saved Locations (with `origin_geojson` — Predicted Impact Area is calculated automatically)
2. Run Beam Analysis per location (link to the Saved Location)
3. Call Features API with `beam.analysis_id`
4. Use Events API for drill-down only

**Never:**
- Skip Beam — it matters for forecasting, staffing, pricing, operational planning, and visibility use cases alike
- Use a hardcoded radius instead of Saved Locations
- Use raw event counts as model features
- Share one Beam analysis across multiple locations
- Call Features API with individual feature names when using `beam.analysis_id`

## Resources

- [PredictHQ Documentation](https://docs.predicthq.com)
- [API Reference](https://docs.predicthq.com/api)
- [MCP Server](https://docs.predicthq.com/ai-and-agents/mcp-server)