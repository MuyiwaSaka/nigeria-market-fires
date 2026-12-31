# Nigeria Market Fires Dataset, 2007–2026

Media-reported fires in Nigerian markets, curated by Olumuyiwa.

**Status: work in progress (v0.1).** Not a complete record, and most new rows still need checking against the full source article.

## At a glance

- 207 incidents (20 from the original curation, 187 added from online searches)
- All 36 states and the FCT
- Search cut-off: 31 December 2026
- English-language online sources only

## Files

| Path | Contents |
|---|---|
| `data/market_fires_nigeria_2007_2026.csv` | Main dataset |
| `data/held_back_links.csv` | 8 incidents whose source link could not be opened |
| `docs/data_dictionary.md` | Column definitions |
| `docs/observations.md` | Coverage, patterns, source conflicts and known issues |
| `CHANGELOG.md` | Version history |

## Method

Web searches of news reports and other public pages, coded into a fixed column format. Part of the collection and coding was done with Claude, an AI assistant. Source links are recorded per row; only a sample has been tested.

## Limits

- Row counts by year or state reflect what search surfaced, **not** how often fires happen.
- Coverage of 2007–2012 is very thin.
- Loss figures are mostly media estimates, not inflation-adjusted. Do not sum them.
- LGA was mostly assigned from the market's location.

## Corrections

Open an issue with the date, market name and a public source link.
