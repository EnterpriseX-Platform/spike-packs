# Spike packs

The public catalog for [Spike](https://github.com/akarapolb/SpikeDesktop) Workspace **vertical packs**.

`registry.json` is fetched by the Spike app (Settings → Vertical packs → Browse packs).
A pack adds a vertical to Workspace: a set of analyses + deliverable templates. Packs are
**declarative and first-party-safe** — they only map labels to Spike's built-in analysis kinds
and deliverable templates, and ship **no executable code**.

## Pack format

```json
{
  "id": "realestate",
  "label": "Real Estate",
  "description": "Property investment analysis.",
  "analyses": [
    { "kind": "dcf", "label": "Property DCF" },
    { "kind": "forecast_ml", "label": "Rent forecast" }
  ],
  "docTypes": [
    { "value": "investment memo", "label": "Investment memo" }
  ]
}
```

- `kind` must be a built-in analysis: `summary, forecast, forecast_ml, variance, growth, ratios,
  dcf, loss_ratio, cohort, survival, cox, glm`.
- `docTypes[].value` must be a built-in template: `proposal, research, report, financial report,
  investment memo, actuarial report, clinical report, freeform`.

## Contributing a pack

Open a pull request adding your pack to the `packs` array in `registry.json`. Submissions are
reviewed before merge. (Packs that ship their own code are a future, signed/sandboxed channel —
not this catalog.)
