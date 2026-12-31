# Data dictionary

CSV, UTF-8 with BOM. One row per reported incident. Column names are exactly as in the file, including stray spaces.

| Column | Meaning |
|---|---|
| Identifier | Reserved for a record ID; currently empty |
| Date of Fire | `dd-Mmm-yy`; `Mmm-yy` or `yyyy` where the exact date is unknown |
| Market Name | Market as named in the source |
| Src | Source link |
| State | State or FCT |
| `Region ` | Geopolitical zone (header has a trailing space) |
| Type of Market | Main trade |
| LGA | Local Government Area |
| Actual Start Location | Where in the market the fire began |
| Fire put out by | Who extinguished it |
| Reported Start Time | Local time as reported |
| Reported Time Put Out | Local time as reported; may be the following day |
| Fatalities | Deaths as reported |
| Looting | Whether looting was reported |
| Reported Causes | Cause as reported, not independently established |
| Recurring? | `Yes` where an earlier fire at the market is recorded |
| When | Date of the earlier fire |
| Recurring src | Source link for the earlier fire |
| ` Estimated Loss (N) ` | Reported estimate in naira (header has surrounding spaces) |
| Effective Use of Fire Extinguishers | As reported |

`Unknown` or `Unspecified` means the source did not say. Some original rows leave fields blank.
