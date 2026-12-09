# API and data guide

## Available today

Use the [data index](https://evmax.ai/data/) to discover the historical bulk downloads, which covered 2026/27 GW4–7 when checked on 9 December 2026. Editorial forecasts are published separately, such as the [early GW15 preview](https://evmax.ai/fpl/gw15/projections/). Coverage and stages differ across the two collections. See the [rights guide](licensing.md) before reuse.

## Proposed forecast-only contract (illustrative, not live)

The proposed contract would identify a snapshot by season, gameweek, stage and forecast cutoff. It would record its immutable URL, export SHA-256, schema and model version, declared coverage, and deadline. Avoid a changing latest alias for benchmarking. A checked results receipt is separate from the forecast and lineup freeze. Include competition and season in joins. Missing IDs and outcomes are distinct from an observed zero, and appearance is a distinct minutes state.

```json
{"stage":"example","synthetic":true,"player_key":"demo:1","x_points":4.2,"p_blank":0.4,"p_haul":0.1}
```

This example has no real player mapping. The live identifier policy and publication routes remain subject to review. Expected points are before captain multipliers. "Blank" is two or fewer raw points; "haul" is ten or more. Normalize an optional score histogram by its own positive sum. The stored histogram count and upstream draw count can differ.
