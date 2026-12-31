# How did Italian food begin? (dataset)

Version 1.0, 31 December 2026
Anthony Vondoom, ORCID 0009-0003-4953-1427

55 dated records of food in what is now Italy, from butchered bison about 590,000 years ago to the tomato and chilli in 1544. 54 rows are about foods. One row is about burials that show who the first farmers were.

51 rows are marked dated and 4 are marked debated.

## Files

- early_italian_food_finds.csv: the data, 55 rows and 24 columns
- food_origins.csv: where 10 foods or groups of foods came from, with sources
- dishes.csv: 38 dishes, each with its dated steps, what every step adds, and which steps are missing
- later_records.csv: 31 records from 1475 to 1972 that the dishes need
- original_texts.csv: 15 original recipes and 15 other passages, with English translations
- references.csv: every source, with the finds it supports
- early-italian-food.xlsx: all of the above in one Excel workbook, offered as a separate download
- searches.csv: the 60 logged database searches, word for word
- LICENSE.txt: the licence, the credit line and what is not covered
- METHOD.md: how the records were found, checked, dated and grouped, and how to repeat it

All files are UTF-8. If letters look wrong in Excel, use Data > From Text/CSV and choose UTF-8.

## Credit

The evidence belongs to the authors, editors, translators and institutions in references.csv. Please cite them as well as this list.

## Columns in early_italian_food_finds.csv

- id: Record number.
- find: What was found.
- date: The date as the source gives it.
- sort_year: For sorting only. Negative is BCE. It is the oldest year in the date.
- period: One of the six periods on the map.
- place: The site, or the text and its place.
- region: Present-day region. Empty where a find is wider than one region.
- what_it_shows: A plain summary, with the main caveat.
- description: The full story of the find: what it is, how it is known, and what stays uncertain.
- people: Who the find is tied to.
- food_group: One of nine groups.
- where_it_started: Where it was first farmed or grown, or wild.
- how_it_reached_italy: The route, where a source supports one. Empty for wild foods and routes not known.
- made_in_italy: Yes where a source ties the dish or product to an Italian place, or it is first recorded in Italy in this list.
- evidence_type: The main kind of evidence.
- status: Dated or debated.
- status_note: Whether the date is rounded, and what is debated.
- how_checked: How much of the source was read.
- town: The name shown beside the dot.
- latitude: Decimal degrees, WGS84.
- longitude: Decimal degrees, WGS84.
- position: How exact the coordinates are.
- citation: The full reference.
- url: Opens the source or its record.

## Rows per era

| Era | Rows |
|---|---|
| Before farming (590,000 to 7,800 years ago) | 5 |
| First farmers and Copper Age (6000 to 3300 BCE) | 11 |
| Bronze Age (2000 to 800 BCE) | 10 |
| Etruscans and Romans (6th century BCE to 5th century CE) | 16 |
| Middle Ages (6th century to the 1460s) | 10 |
| After Columbus (c. 1518 to 1544) | 3 |

## Read with care

- Each row is the oldest or clearest record found for this list. It is not the moment a food began.
- A missing food means no record is listed here. It does not mean nobody ate it.
- Nothing here shows how much people ate.
- The places are uneven. Sicily has the most rows, and several regions have only one.
- 15 rows were read in the old text or a translation. Most of the others rest on study abstracts.

## Licence

CC BY-NC 4.0, Creative Commons Attribution-NonCommercial 4.0 International: https://creativecommons.org/licenses/by-nc/4.0/

Free to use, share and adapt for non-commercial purposes, with credit. Selling it or using it commercially is not allowed. If you change something, say so.

The licence covers the selection of records, the descriptions, the dish steps, the English translations made for this list, and the layout of the tables and map.

Credit line:

> Vondoom, A. (2026). How did Italian food begin? Dataset. https://dssm.academy/early-italian-food/. CC BY-NC 4.0.

These parts are not covered and keep their own terms:

- Original texts: the old works are out of copyright, but the wording may come from a modern edition or a digital copy with its own terms.
- Region outlines: ISTAT, via openpolis geojson-italy, CC BY 4.0. Coastlines: Natural Earth, public domain.
- Positions: some come from OpenStreetMap (© OpenStreetMap contributors, ODbL) and Wikipedia (CC BY-SA 4.0).
