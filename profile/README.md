# OpenFarms Product Brief

| Field | Decision |
| --- | --- |
| Product | **OpenFarms** |
| Category | Offline-tolerant farm planning, monitoring, and post-harvest decision platform |
| Primary user | A smallholder farmer using a low-end Android phone with intermittent connectivity |
| Build context | Miva AI Hackathon 2026 — Food Security |
| Product stage | Governing platform foundation with a hackathon delivery slice |
| Governing foundation | `docs/OpenFarms_System_Flow.mermaid` and `docs/OpenFarms_ERD.mermaid` |
| Canonical technical reference | `docs/04-technical-design.md` |

## Problem

Smallholder farmers often have to make time-sensitive planning, crop-health, input, harvest, and storage decisions without immediate access to agronomic support. Farm details, field conditions, production plans, observations, harvest batches, and outcomes are fragmented, so each new decision starts without the context created by the last one.

OpenFarms creates one governed farm lifecycle. It connects the farmer and field to a season plan, in-season evidence, harvest batches, storage decisions, outcomes, and model calibration. Camera-led recommendations remain important entry points, but their records belong to that lifecycle.

## Product promise

**OpenFarms helps a farmer plan a season, respond to field conditions, and protect harvested value using connected records and explainable recommendations—even when connectivity is unreliable.**

The product supports decisions; it does not replace an agronomist, diagnose with certainty, certify food safety, or guarantee yield.

## Target user and operating context

The primary user is a smallholder farmer who:

- owns or can access a low-cost Android smartphone;
- may have limited mobile data and unreliable connectivity;
- benefits from short sentences, obvious actions, and minimal form entry;
- needs an answer while standing in a field or handling harvested produce;
- may not be able to verify a technical model explanation.

Supporting users are agronomists, extension workers, inspectors, and administrators. Their access is role-governed through `APP_USER`; they review actions, record assessments, resolve alerts, and maintain trusted reference data. These roles do not replace the farmer as the primary product user.

The initial pilot geography must be selected before integrating regional crop rules. Until then, location-dependent datasets and recommendations must remain configurable rather than silently assuming a country or region.

## Governing lifecycle and jobs to be done

1. **Establish farm context:** “Keep my farm, fields, resources, and current season together.”
2. **Plan the season:** “Given my field, budget, labour, soil, and weather, what should I grow and how should I allocate inputs?”
3. **Monitor and respond:** “Record what happened in the field, understand a visible problem, and get the safest next action.”
4. **Protect harvested value:** “Track a harvest batch, assess quality, estimate marketable life, and decide whether to sell, store, process, or rescue it.”
5. **Learn from outcomes:** “Compare predictions with actual yield and post-harvest outcomes so later recommendations improve.”

The authoritative process is defined in `OpenFarms_System_Flow.mermaid`; its entities and relationships are defined in `OpenFarms_ERD.mermaid`.

## MVP outcome

The delivery slice exposes Plant, Diagnose, and Harvest as three camera-friendly entry points. Each entry point must create or update the governing lifecycle records instead of ending at a standalone response:

- Plant contributes to `FARM_SEASON`, `PRODUCTION_PLAN`, `YIELD_PREDICTION`, and `RECOMMENDATION`.
- Diagnose contributes to `FIELD_OBSERVATION` and `RECOMMENDATION`, with `PEST_DISEASE_REF` as governed reference data.
- Harvest contributes to `HARVEST_BATCH`, `QUALITY_ASSESSMENT`, `SHELF_LIFE_PREDICTION`, and `RECOMMENDATION`.

The minimum submission-safe demonstration remains one complete Plant vertical slice, but it must be presented as the first slice of the governing OpenFarms lifecycle.

## Success measures

The MVP succeeds when:

- a first-time user completes a supported flow without help;
- every successful result contains a label, confidence or bounded range, reasoning, and one recommended action;
- low-confidence inputs produce an honest fallback instead of a fabricated answer;
- an offline submission remains visible and is retried without duplication;
- the app installs and its core screens work on a low-end Android device;
- the Plant flow is available as a stable demonstration fallback;
- every agronomic recommendation can be traced to a named data or knowledge source.
- each completed decision is linked to its farm-season or harvest-batch context;
- an actual yield or batch outcome can later be compared with the prediction that informed it.

## Governing impact measures

The system flow defines the long-term impact chain. OpenFarms should eventually measure:

- actual yield versus predicted and prior-season yield;
- input cost and quantity per cultivated hectare and per usable kilogram;
- plan acceptance, revision frequency, and response to significant field changes;
- average remaining marketable life at harvest and after storage intervention;
- usable, expired, and spoiled batch quantities and their causes;
- alert response time and percentage of at-risk batches rescued;
- completeness of farm-to-storage traceability records;
- prediction error and calibration trend by model, crop, region, and season.

These are outcome measures, not claims the hackathon demonstration must prove.

## Principles

1. **One decision, one primary action.** Keep each interaction focused while preserving lifecycle continuity underneath it.
2. **Honesty over false precision.** Show uncertainty and decline unsupported diagnoses.
3. **Low-connectivity by design.** Offline and retry states are core product behavior.
4. **Explain the evidence.** Recommendations name the conditions or signals that influenced them.
5. **Collect the minimum.** Identity and farm context must serve a defined workflow; permissions and retention follow the sensitivity of each record.
6. **One governing model.** Delivery slices may use projections and operational tables, but they must map to the canonical ERD.

## Non-goals for the hackathon

- social features, payments, or a produce marketplace;
- completing every governing entity as a polished UI during the hackathon;
- general-purpose accounting, payroll, or enterprise resource planning;
- native Android or iOS packaging;
- unrestricted crop or disease recognition;
- multilingual natural-language generation;
- food-safety certification or chemical-treatment prescriptions;
- a general-purpose public agriculture API.

## Decisions required before data integration

| Decision | Owner | Build impact |
| --- | --- | --- |
| Pilot country and region | Product + agronomy | Determines regional crops, rainfall rules, and fallback values |
| Supported demo crops | Product + ML | Determines Plant rules, disease classes, test images, and result copy |
| Agronomic reviewer | Product | Approves action text and safety boundaries |
| Final submission deadline | Product lead | Determines whether Diagnose and Harvest are required for the judged build |
| Identity and role implementation depth | Product + engineering | Determines whether the demo uses seeded actors or complete sign-in and authorization |
| Governing ERD version owner | Product + backend | Approves entity or relationship changes and prevents schema drift |
