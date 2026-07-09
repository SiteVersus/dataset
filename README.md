# SiteVersus Dataset

The open, sourced dataset behind **[SiteVersus](https://siteversus.com)**: a neutral, maintained comparison of website platforms (site builders, hosted and self-hosted CMSs, and headless systems).

**28 platforms × 124 attributes = 3,472 cells.** Every factual claim carries an official source URL and the date it was verified. No affiliate links, no sponsored placements, no vendor-supplied scores.

If you use this data, please attribute **SiteVersus (https://siteversus.com)**. See [License](#license).

## Why this exists

Search "best website builder" and nearly every result is an affiliate storefront: the ranking is a price list, and the price is paid by the platforms, not the reader. SiteVersus is a maintained successor to the idea behind the old CMS Matrix: a comparison you can *audit* instead of a ranking you have to trust.

Publishing the dataset in public, version-controlled, is the point. The commit history is a pre-commitment device: it proves the scoring rubric predates any self-interested change, and it lets anyone check our work.

## What's here

| Path | What it is |
|------|-----------|
| `schema.json` | The 124 attribute definitions across 15 categories: id, label, category, type (`boolean` / `enum` / `number` / `text` / `url` / `list`), enum options, and which are editorial judgments. |
| `platforms/{slug}.json` | One file per platform. Every attribute as `{ "value", "note", "source", "verified" }`. |
| `roster.json` | The tracked platforms: launch set plus wave 2. |
| `scoring.json` | The point mappings that turn each attribute into a 0–5, plus the use-case weight profiles. Published so a score is never a matter of opinion about the number, only about the underlying fact. |
| `dataset-public.json` | The whole thing in one file: schema + all platforms + computed category and use-case scores. Fetch this if you want a single download. |

## The cell format

```json
{
  "value": 50.7,
  "note": "May 2026 CrUX data via HTTP Archive CWV Technology Report API: 50.7% of 4,646,103 origins with good Core Web Vitals.",
  "source": "https://cdn.httparchive.org/v1/cwv?technology=WordPress&geo=ALL&rank=ALL",
  "verified": "2026-07-08"
}
```

- **`value`**: the answer. Type matches the attribute's schema type. `null` means genuinely unverified (never a silent guess); a feature that verifiably does not exist is `false` / `"no"` / `"none"` **with a source**, not null.
- **`note`**: terse context, caveats, or the reasoning behind an editorial judgment.
- **`source`**: an official URL (vendor docs, pricing pages, changelogs, or independent measurement like HTTP Archive). We never cite other comparison or affiliate sites.
- **`verified`**: the date we last confirmed the value (`YYYY-MM-DD`).

## Methodology, in brief

- **Sourcing priority:** official pricing/docs pages → hands-on testing → vendor changelogs → independent measurement (e.g. HTTP Archive Core Web Vitals). Never other comparison sites.
- **Prices** are USD, US market, annual-billing monthly equivalents. Intro-vs-renewal pricing games get their own attribute.
- **Core Web Vitals** is the share of real sites passing, from the same HTTP Archive CrUX month across all platforms; samples under ~100 origins are reported as unavailable rather than as a coin-flip figure.
- **Editorial attributes** (learning curve, design flexibility, lock-in risk, docs quality) are labeled as judgments with reasoning and are capped at 20% of any category score.
- **No global "best platform" number**: a single overall score is how affiliate sites launder bias. Scores are use-case-weighted (see `scoring.json`).

Full methodology: <https://siteversus.com/methodology>

## Corrections

Spot an error? Vendors and readers can dispute any value. Confirmed errors are fixed within 72 hours and logged publicly.

- Open an issue on this repo, or
- Use the correction form at <https://siteversus.com/contact?reason=data>

Every value is a claim you can check against its cited source. If the source says something different, that's a bug. Tell us.

## License

The dataset is licensed under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)**.

You can use it anywhere, including commercially. You must credit **SiteVersus (https://siteversus.com)** and indicate if you changed anything. Attribution is the only condition, and it's what keeps a free, neutral, maintained dataset viable.

---

Built and maintained by [K Squared Consulting](https://ksquaredconsulting.co), an agency that builds client sites on the platforms compared here. That's the disclosure and the qualification: we live with these tools' consequences. See the [neutrality rules and conflict-of-interest clause](https://siteversus.com/methodology) for how that's kept honest.
