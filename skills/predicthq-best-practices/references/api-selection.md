---
title: API Selection
impact: HIGH
tags: features-api, events-api, forecasts-api, beam, api-selection
---

## API Selection

Choosing the wrong API is the most common source of unnecessary complexity.

### Features API — for forecasting and model inputs

Use the Features API when:
- Building or improving a demand forecasting model
- Integrating event signals into an ML pipeline
- Answering "what will impact demand at this location over this period"
- Evaluating event-driven signals for staffing, pricing, or inventory decisions

The Features API produces pre-engineered, attendance-weighted, duration-adjusted,
impact-pattern-aware signals. It encapsulates years of domain expertise. Do not
attempt to replicate this from raw event data.

**Always use `beam.analysis_id`** when calling the Features API. Without it, feature
selection must be configured manually — which is error-prone and produces worse results.

### Events API — for understanding and explainability

Use the Events API when:
- A user wants to see specific individual events
- Drilling into which events drove a particular demand spike
- Building a dashboard that surfaces event context alongside forecasts
- Looking up a specific event by name, category, or date

The Events API is for understanding what is happening, not for generating model inputs.
Do not loop over events, count them per day, and use that count as a feature.

### Forecasts API — ready-to-use event-driven forecasts

Use the Forecasts API when:
- You want accurate, event-driven demand forecasts without building and maintaining your own model
- You want to augment an existing forecasting system with event-aware outputs
- Rapid time-to-value is the priority

The Forecasts API delivers fast, accurate, and scalable demand forecasts with the
impact of real-world events — sports, concerts, school holidays, and more — built
directly into the output. There is no need to source or model event effects separately.
Beam is applied automatically.

It is suitable whether you are starting from scratch or looking to improve an existing
forecast. Use it when reducing development time and complexity matters more than owning
the underlying model.

### Decision guide

| Goal | API |
|---|---|
| Train or improve an ML model | Features API with `beam.analysis_id` |
| Understand what events are driving demand | Events API with `beam.analysis_id` |
| Get event-driven forecasts without building a model | Forecasts API |
| Augment an existing forecast with event-aware outputs | Forecasts API |
| Build a dashboard showing upcoming events | Events API |
| Explain a forecast spike to a stakeholder | Events API |
