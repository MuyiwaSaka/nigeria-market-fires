# Observations: media-reported market fires in Nigeria, 2007 to 31 December 2026

## 1. Status of the dataset

**Three search passes done. This is still not a complete record.** There are 207 rows: the 20 original, unchanged, and 187 new ones. The third pass added public ICIR reports and moved 8 rows to `held_back_links.csv` because their only link would not open. The work covers English-language online sources only. It did not search newspaper archives, radio or TV transcripts, social media, local-language media or fire service records, and it did not go through ICIR's whole archive.

- Do not use yearly or state totals as incidence rates. They mostly reflect what search engines surfaced.
- No new row has been checked line by line against the full original article. Rows come from search excerpts or automated page summaries.
- Many rows rest on round-ups, academic tables, reference pages or passing mentions rather than a report written at the time. The Whistler (32 rows) is the largest such source. Verify these first.
- **Links are not all verified.** Testing covered only a sample. Open each one before publishing the data.

## 2. Coverage

| Year | Rows | Year | Rows |
|---|---|---|---|
| 2007 | 2 | 2017 | 3 |
| 2008 | 2 | 2018 | 7 |
| 2009 | 1 | 2019 | 8 |
| 2010 | 5 | 2020 | 26 |
| 2011 | 3 | 2021 | 14 |
| 2012 | 2 | 2022 | 8 |
| 2013 | 6 | 2023 | 11 |
| 2014 | 3 | 2024 | 19 |
| 2015 | 4 | 2025 | 27 |
| 2016 | 13 | 2026 | 43 |

(The 2019 figure includes the original 31 December 2019 row.)

- **Most rows:** Lagos 45, Oyo 22, Kano 19, FCT 18, Anambra 12, Sokoto 10.
- **All 36 states and the FCT appear**, but nine have only one row.
- **2007 to 2012 is very thin** (15 rows), partly because 8 earlier rows are now held back.

## 3. Patterns within this sample (indicative only)

- **Night-time fires:** 63 of the 81 fires with a clock time started between 6 pm and 6 am. Markets are then largely empty, which plausibly delays detection.
- **Cause:** reported for only 55 of 207. Of those, 31 are electrical.
- **Season:** January and February have the most rows, followed by March, November, December and October. This fits the dry season, but the sample is too uneven to confirm it.
- **Losses:** a figure is given for only 24 rows. They are mostly estimates, some are lower bounds, and they are not inflation-adjusted. Do not sum them.
- **Repeat sites:** 44 rows are marked as recurring. Balogun (Lagos), Kugbo (Abuja), Sabon Gari and Singer (Kano), Sokoto Central and Muda Lawal (Bauchi) are examples.
- **Response:** obstacles in some reports include no local fire station, poor access, an appliance without diesel and hoodlums driving firefighters away.

## 4. Coding decisions

- **Unknown / Unspecified** means the source text seen did not say. "No" is used only where a source reported no death or no looting.
- **Recurring?** is "Yes" only where an earlier fire at the same market appears in this dataset or the original recurrence columns. Otherwise it is "Unknown", not "No".
- **Effective Use of Fire Extinguishers** is "Unknown" on all new rows.
- **LGA** was mostly assigned by the compiler from the market's location. Check these.
- **Type of Market** defaults to "General Goods" where no trade was clear.
- **Loss ranges** use the lower figure.
- **Partial dates:** 33 rows give only month and year, or year only.
- **Approximate dates:**
  - Publication or broadcast date used: Owerri and New Benin 2010, Oranyan 2024.
  - Worked out from "yesterday" or a weekday: Nguru 2017 and 2022, Bida 2018, Nkwo Ngwa 2018, Katsina 2021, Nnewi 2022, Oba Lipede, Ladipo Baale, GSM Village and Lafia 2024, Balogun 2015, Illela and Otukpo 2026. Gombe (28-Dec-26) relies on the search result's age as well, so confirm it.
  - Approximate: Oluku, Benin (October 2026); Gwagwalada (April 2020).
- **Gujungu (July 2026)** was arson during unrest, with only two shops burnt. Remove it if the dataset covers accidental fires only.
- **Merged reports:** "Karmo" and "Karimo" (February 2026) are treated as one fire. The Jos Terminus N1bn loss is attached to the 2025 fire on matching details.
- **Names:** The "Jankara area" label (December 2012) is from general background knowledge.
- **From the original recurrence columns:** Kugbo (2013) and Mile 12 (2013) were added using the original links, which I did not reopen.

## 5. Conflicts between sources

| Incident | Conflict | Used |
|---|---|---|
| Tejuosho, 2007 | Wanted in Africa says 18 Dec; the Lagos study said 20 Dec | 18-Dec-07 |
| Onitsha (Ochanja), 2019 | An ICIR headline says Wednesday, which would be 16 Oct | 17-Oct-19; verify |
| Nkwo Ngwa, Aba, 2018 | 17 Nov with 156 shops, or 19 Nov with over N10m lost | 17 Nov |
| Enugu Timber Market, 2011 | "Tuesday 14 December" was a Wednesday | 14 Dec |
| Oranyan, Ibadan, 2026 | 23 Aug with 500+ shops, or 24 Aug with nearly 300 | 23 Aug |
| Gwagwalada, 2026 | Start about 6:15 to 7 pm; differing shop counts | 6:30 PM |
| Illela, 2026 | About 1,550 shops, over 800, or 620 (attributed to NEMA) | No shop column |
| Sabon Gari, Kano, 2016 | 3,800 shops or over 4,000 | No shop column |
| Balogun, November 2019 | Guardian says 6 Nov; the original recurrence column says 7 Nov | 06-Nov-19; verify |

## 6. Third pass: ICIR and public links

- **ICIR rows:** 22 rows now cite ICIR. Some rest on a headline or excerpt on an ICIR tag page (Computer Village 2021, Karmo 2022) and need the full article.
- **Years inferred:** Ajegunle spare parts (8 February 2023), Ojota (7 November 2024), Agbeni and Bodija plank (2023) and Dugbe (August 2020). The pages or excerpts seen did not state all of these outright.
- **Possible overlaps:** check Karmo 2017 and the July 2016 Sabon Gari fire against other records.
- **Alaba, May 2023:** police set shanties alight during a raid. Remove the row if you record accidental fires only.
- **Not added:** an undated Tuesday evening fire at Karmo. Two ICIR pages (Kubwa, Onitsha) returned only a cookie notice.
- **Replaced links:** Tejuosho, Minna 2010, Balogun 2015 and Nguru 2017 now cite other sources. The Minna replacement was seen only in search results. The Nguru start time and loss came from the earlier PressReader page.
- **Original link:** the Umuahia recurrence column still cites an AllAfrica page that would not open during checking.
- **Held back:** six rows from the 2016 Lagos study on ResearchGate, plus Umuahia 2010 and Jalingo 2011 from AllAfrica. They may open in a browser. Restore them if they do.

## 7. Issues in the original 20 rows (left unchanged)

1. **Amu Plank Market, Mushin** is coded to Alimosho LGA; it should likely be Mushin.
2. **Apongbon Market** cites the same link as Mile 12's recurrence source. Check it.
3. **Atakunmosa Central Market** is marked not recurring, but a fire at "Atakumosa Market, Ilesa" is listed for 9 August 2015. Confirm it is the same market, and check the LGA.
4. **Iso Pako Oke-Omiru** has no source link.
5. **Blank fields:** Mile 12 has no market type; Nsukka Timber is largely blank.
6. **Put-out times** earlier than start times (Amu, Sabo Sagamu, Balogun) probably mean the next day. A put-out date column would help.
7. **Abacha Barracks** has "Abuja" as LGA, which is not an LGA.
8. **Text hygiene:** stray spaces, hidden characters in "Nkanu West", and inconsistent "LGA" suffixes.
9. **Identifier** is empty. A format such as `MF-2007-001` would help.
10. **Recurrence:** other rows marked "No" may also have earlier fires. Recheck once the list is fuller.

## 8. Leads without a usable date (not in the dataset)

- Argungu Central Market (Kebbi).
- GSM Village, Lokoja: a 35-shop fire, year unclear.
- Laranto and Katako markets, Jos; a Terminus fire on a Tuesday evening, probably late 2025.
- Gusau Central Market: one death, probably early 2024.
- Kantin Kwari (Kano), a Saturday evening fire, probably 2024.
- Oja Titun (Ilorin), about 2015 or 2016; Ita-Nma (Ilorin) and Sango (Ibadan).
- Leventis (Yobe), Dosunmu and Mandilas (Lagos), Karu (Abuja), 2024.
- Sokoto Old Market (a July fire) and Central Market (13 September), year not stated.
- Ladipo (about 2022) and Alaba (2025).
- A Port Harcourt market fire reported in March 2014, market not named.
- Ogbe-Ijoh Market, Warri.

## 9. Suggested next steps

1. **Archives for 2007 to 2012:** Vanguard, The Nation, Daily Trust, ThisDay and NAN print or digital archives, searched by month.
2. **Repeat markets:** build a full history for each. Vanguard reports that Sokoto markets have burned every year since 2007, which this list does not reflect.
3. **Official records:** request logs from the Federal and state fire services, NEMA and SEMAs to test what media reports miss.
4. **Extra columns:** date precision, put-out date, shops affected, deaths, injuries, source type and verification status.
