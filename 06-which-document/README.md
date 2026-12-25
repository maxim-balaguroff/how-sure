# Which document is right?

English · [Русский](README.ru.md)

**Six wells with three documents each: the values do not agree. The page compares them, sorts every difference by its cause and leaves to the geologist the ones that need a choice. The accepted values export as CSV, a GeoPackage layer and a map of each column to its OSDU or WITSML field where one exists.**

For geologists and data specialists who load old wells into a database. The same value has to be read from several documents: the well file, the drilling report, a summary table compiled years later. They disagree. Most of the disagreements have a plain cause: another coordinate system, depths from ground level, feet, a magnetic survey, tops written as elevations. A few need a decision. This page shows the logic of the check on a built-in set of documents.

It does not read scans and runs no agents or language models: the values are typed in.

**[Open the page](https://maxim-balaguroff.github.io/how-sure/06-which-document/which-document.html)** · [download the file](https://github.com/maxim-balaguroff/how-sure/releases/latest/download/which-document.html) (one HTML file, works offline) · one page to print: [PDF](which-document-one-page.pdf) · [Watch 40 seconds →](https://balaguroff.com/collaboration#k4)

[![The three findings on the built-in set: a table of wells by fields with the discrepancies marked, the discrepancies by type and the 18 documents as a check of each one alone sees them](screenshot-page.png)](https://maxim-balaguroff.github.io/how-sure/06-which-document/which-document.html)

## Three findings

**A. How many values disagree and why.** In the built-in set 64 values differ between the documents of the six wells. They come from 17 discrepancies of 12 types. The errors were planted, so the answer is known: the page finds 17 of 17, with no false ones. Five smaller differences, such as 14 862.0 against 14 862.4, are inside the tolerance and are left alone.

**B. A rule names the cause of most; the rest need a choice.** For 11 of the 17 the cause is systematic: two coordinate systems, one swap of X and Y, one easting with the zone number in front, two sets of depths from ground level, one set of depths in feet, two magnetic surveys, one survey written 180° off and one set of tops written as elevations. Convert them and the documents agree; a geologist signs the conversion off. Six need a choice: two typing errors to confirm against the original page, two versions of a pick to choose between, one core interval below TD (either the core depth or the TD is wrong) and one survey that parts from the others below 1200 m, which may be a second bore under the same number or a re-survey of the same hole; its drilling report gives the KB of the rig that drilled it, 1.7 m lower than the first.

**C. What a check of one document would miss.** Each of the 18 documents checked on its own (depths in order, tops and core above TD, angles in range) shows 2 of the 17: the core below TD and a TD typed as 1652 instead of 1952. Even there it cannot say which value is wrong. The other 15 raise no flag in that check (13 of them are in documents that pass it) and show only when the documents are compared.

## The types

<details><summary>The 14 types and how the page knows each</summary>

| Type | Class | How the page knows it |
|---|---|---|
| Different coordinate system | systematic | once converted, the points agree |
| X and Y swapped | systematic | X of one document is Y of the other |
| Zone number in front of the easting | systematic | the northing (X) agrees and the easting (Y) differs by a whole number of millions of metres (the zone, 1 to 60) |
| Depths from GL or another rig's KB | systematic | the document's depths are shallower by KB − GL, or it says GL; or it gives its own KB and its depths differ by just that much |
| Feet instead of metres | systematic | depths × 0.3048 equal those of another document, so one of them has to be in metres; KB and GL go with them when they too agree once converted |
| Magnetic azimuth, not true | systematic | azimuths at 3° inclination or more differ from true by the declination (magnetic = true − declination, east positive), or the document says magnetic |
| Azimuth off by 180° | systematic | azimuths at 3° inclination or more differ by 180°: back bearings, or bearings measured from south |
| Elevation or TVD, not measured depth | systematic | the value equals KB − TVD, TVD − KB (TVDSS), TVD, or an elevation worked out from measured depth or from GL |
| Typing error in one digit | needs a choice | one digit differs, two neighbouring digits are swapped, or one is missing; for depths and coordinates, by 10 m or more |
| Another version of the pick | needs a choice | a top differs within the pick window (reinterpretation), 15 m by default |
| Core below total depth | needs a choice | the core interval lies below the agreed TD |
| Second bore under the same number | needs a choice | surveys, lined up by depth, agree at the top and part below; TDs differ (a sidetrack, or a re-survey of the same hole) |
| Constant depth shift, datum unknown | needs a choice | the depths are off by one amount that is not KB − GL |
| Constant azimuth offset | needs a choice | azimuths at 3° inclination or more are off by one angle that is not the declination (grid north, another declination) |

A rule on depths or azimuths holds when at least 80 % of the values compared fit it and three or more are compared.

The last two types are not in the built-in set; the page's checks test them on small wells built for one type each. Two more outcomes go to the geologist without a rule: a difference that no rule fits and coordinate systems that differ with no transformation given.

</details>

## Using it

1. Open the page and read the three findings on the built-in set, then the register of the six wells below: each discrepancy with the values of the three documents, the type, what to check and a field for the decision. The register downloads as CSV, one line per value; the accepted values download as a ZIP (see below).
2. Look at the checks at the bottom: **ALL 137 PASS**, against answers worked out by hand, the list of planted errors and an independent calculation ([`sverka_ref.py`](sverka_ref.py)) that finds the discrepancies and works out the accepted values with its own code.
3. **Try this:** under "Try your own well" choose "W-05 of the example" in the list "Start from". Then set Declination to 0, as if nobody had looked it up: the field is below the documents, under "Tolerances and conversions". The page still finds three discrepancies, but now two need a choice, not one. The azimuths in the well file are 11° off as before, but the page cannot name the cause and asks you to find the north reference. A bad survey is the first guess and it is wrong: 11° is the declination you have just removed. The register of the six wells further down does not change, it keeps 11°.
4. Then an hour with your own well: two or three documents and at least three depths from each, with the tolerances, the declination and the transformation between your coordinate systems. You take away the register and the accepted values; what you type stays in the browser.
5. Or paste a table of many wells under "Many wells at once", one line per document, or open it as a CSV file. The page matches well names written differently (W-04, w04, W 4) or with Cyrillic and Latin letters that look alike (С-12 and C-12) and gives a summary per well and one register for all of them. "Put the example wells here" shows the format; columns named `northing` and `easting` are read by their names; a `uwi` column goes into the export of accepted values.

Survey stations are lined up by depth, not by their order: where a document has no station at a depth, its value is interpolated between its own stations; a sidetrack survey is compared from its tie-in down. Where two documents agree, they set the reference. Where none agree, the document first in the order of priority does: the one you give, or else a drilling report, then the well file, then a summary table. A summary table copied from the well file repeats its errors and can outvote the original, so where the record is the one that differs, the hint says so.

What matters most: values are typed in, nothing is read from scans. The page shows a difference and its likely cause; which value is right is decided against the original pages. With every document in feet it finds no feet: convert first, because the export calls every depth metres. If a total correction to grid north is entered instead of the declination, `AZI_REF` still says `TrueNorth`: correct that label before loading. The page lists the rest.

## Accepted values for a database or a GIS

Each register has a second button, "Accepted values, ZIP". It gives what goes next into a project database:

- `wellheads.csv`, `trajectory.csv`, `tops.csv`: plain CSV with the unit in the name of every measured column (`KB_M`, `MD_M`, `INC_DEG`). Depths are measured depths from the KB of the reference document, azimuths to true north where `AZI_REF` says so. The trajectory adds TVD, DX (east) and DY (north) by minimum curvature from a vertical start at the KB; the tops add TVD and TVDSS. `UWI` joins the files.
- `wellheads.gpkg`: a GeoPackage layer of the wellheads.
- `documents.csv`: the documents of each well and their order of priority; `*.csvt`: the column types, for QGIS; `osdu-fields.csv`: the OSDU or WITSML field of each column, with the schema version and a link, or "not mapped"; `README.txt`: how to read and import the files.

<details><summary>Which value is taken, its status, the coordinates and what was checked</summary>

**Which value.** The one two documents agree on, preferably from a document that needed no conversion, then from the first in the order of priority. Where no two agree, the document first in the order of priority. The trajectory is one document's whole survey, even at a station where the others outvote it. A survey that may be a second bore is left out: add it by hand once the geologist decides. A top written as an elevation is never taken.

**Status.** Each row is agreed, one document, converted (a rule names the cause), needs a choice, or tie point (the trajectory row at MD 0). It stays pending until every discrepancy on it has a decision in the register, a conversion too. A decision clears the mark and does not change the value: to keep another document's value, change it by hand. A top also waits for the KB and the survey stations it is worked out from. In the example, 44 rows are pending and none decided.

**Coordinates.** All wellheads go into the system most wells use. One with no transformation to it keeps its own values, says so and has no point in the GeoPackage. A GIS takes `EASTING_M` as x and `NORTHING_M` as y: they are the page's Y and X. A system written as `EPSG:code`, or given a code in the form, gets that code. For 28408 and 2498, 4647 and 25832, which differ only by the zone number in front of the easting, the file says when the easting and the code disagree. The codes and definitions were checked on epsg.io (EPSG Dataset 13.102); the WKT text of the five projected definitions and their TOWGS84 numbers are as epsg.io writes them, not the EPSG Dataset verbatim. The EPSG Dataset is owned by IOGP (International Association of Oil & Gas Producers); [terms of use](https://epsg.org/terms-of-use.html). The CC BY 4.0 licence below does not cover them. The example's own systems have no code.

**What was checked**, on the built-in example and on a table of open data from the Sodir FactPages (three bores of one well and the hole they share, ED50 / UTM zone 31N, EPSG 23031): the export against `sverka_ref.py`, value by value and status by status; every file the page writes, read back by a separate script of the build (not in this folder): the ZIP, each CSV against its `.csvt`, the GeoPackage against GeoPackage 1.3 with SQLite's integrity check; every OSDU property and code in `osdu-fields.csv`, read on 22 to 24 November 2026 in the schema files of the OSDU data-definitions repository. No record was loaded into an OSDU platform.

The sample GeoPackages were not opened in GDAL, QGIS or ArcGIS; the import steps for QGIS and ArcGIS Pro follow their open documentation. The import windows of Petrel, Kingdom and DecisionSpace were not checked, because their documentation is not open: map the columns by hand there.

</details>

## How it fits with the other tools

- **Next:** this page compares documents. It does not check a search system that answers from them: [tool 07](../07-library-acceptance/README.md) does.
- **Tool 01** looks back at past predictions. Its table is only as good as the well data under it: depths, tops and coordinates checked here first.
- **Tool 03** plans shallow wells with core. Their core intervals and tops are the values that end up in three documents with three different numbers.

## Files

| File | What it is |
|---|---|
| [`which-document.html`](which-document.html) | The page: one file, no internet needed, no data leaves the browser |
| [`which-document-one-page.pdf`](which-document-one-page.pdf) · [`.ru.pdf`](which-document-one-page.ru.pdf) | One page to print and discuss, in English and Russian |
| [`sverka_ref.py`](sverka_ref.py) | The independent check behind the page's checks (Python, numpy) |
| [`example.json`](example.json) | The built-in set: six wells, three documents each |
| [`answer_key.json`](answer_key.json) | The planted discrepancies, the answer the checks compare against |
| [`example_clean.json`](example_clean.json) | The same set without the planted errors |
| `screenshot-page.png` | The page on its built-in set |
| `cover.png` | The picture shown when the page is shared as a link |

Send me a short summary of your result. Please do not send confidential or client data. If I can help, I may offer brief feedback. [balaguroff.com/contact](https://balaguroff.com/contact?topic=result&from=06)

Example: synthetic numbers; no data of real wells or fields.

Built with AI assistance; the geology and the checks are mine.

Licence: [CC BY 4.0](../LICENSE). Maxim Balagurov, Senior Geologist · v1.9 · DOI [10.5281/zenodo.24242389](https://doi.org/10.5281/zenodo.24242389)
