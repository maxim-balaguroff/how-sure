# how-sure

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24242389.svg)](https://doi.org/10.5281/zenodo.24242389)

English · [Русский](README.ru.md)

**Ten small tools for a question every geologist meets: how sure is the answer and what would make it surer?**

Each one opens in the browser in a few seconds, starts on a worked example and checks its own arithmetic.

**[Try one in the browser →](https://maxim-balaguroff.github.io/how-sure/04-volume-range/volume-range.html)** · [How the self-checks work](#using-a-tool) · [balaguroff.com](https://balaguroff.com)

<a href="04-volume-range/"><img src="04-volume-range/cover.png" width="49%" alt="How much is there and how sure?"></a> <a href="12-is-the-high-real/"><img src="12-is-the-high-real/cover.png" width="49%" alt="Is the structure on the seismic map real?"></a> <a href="02-magnetic-survey-check/"><img src="02-magnetic-survey-check/cover.png" width="49%" alt="What must the magnetic survey detect?"></a> <a href="06-which-document/"><img src="06-which-document/cover.png" width="49%" alt="Which document is right?"></a>

## Tools

### Which drilling target comes first?

- **[How much is there and how sure?](04-volume-range/)** Oil in place as a range instead of one number, what drives it and which data could change the decision. [Open →](https://maxim-balaguroff.github.io/how-sure/04-volume-range/volume-range.html)
- **[Prediction vs. result](01-prediction-vs-result/)** Each prediction next to what the bit found: the difference, its cause and what changes in the next well. [Open →](https://maxim-balaguroff.github.io/how-sure/01-prediction-vs-result/prediction-vs-result.html)
- **[Five wells: which five?](03-shallow-wells-plan/)** Only a few shallow cored wells are allowed. Which sites come first and how the first cores change the rest of the plan. [Open →](https://maxim-balaguroff.github.io/how-sure/03-shallow-wells-plan/shallow-wells-plan.html)

### Can this seismic data be trusted?

- **[Is the structure on the seismic map real?](12-is-the-high-real/)** A high under a sill may be real, or it may be the sill's fast rock lifting the picture. A layer of anhydrite or salt that is thicker over the high can do the same. [Open →](https://maxim-balaguroff.github.io/how-sure/12-is-the-high-real/is-the-high-real.html)
- **[When did the fault move?](05-fault-timing/)** One fault checked before it goes into the fault model: when it grew, which of those calls the picks support and what the reservoir faces across it. [Open →](https://maxim-balaguroff.github.io/how-sure/05-fault-timing/fault-timing.html)
- **[Gravity data, magnetic data or both?](11-gravity-or-magnetics/)** For a sill whose top is known from seismic: what each field sees from the ground, a UAV or an aircraft and which data pin the thickness. [Open →](https://maxim-balaguroff.github.io/how-sure/11-gravity-or-magnetics/gravity-or-magnetics.html)

### What should the next geophysical survey be?

- **[What must the magnetic survey detect?](02-magnetic-survey-check/)** A magnetic survey checked on paper before the flight: does the body stand above the noise, do two bodies show as two and how far apart can the lines be? [Open →](https://maxim-balaguroff.github.io/how-sure/02-magnetic-survey-check/magnetic-survey-check.html)
- **[UAV survey brief](09-uav-survey-brief/)** What the survey operator gets before the flight: the question, the target and the decision for each possible result. [PDF →](09-uav-survey-brief/uav-survey-brief.pdf)

### What is already in the archive?

- **[Which document is right?](06-which-document/)** Three documents give three depths for the same well. The tool names the likely cause of each difference and leaves the choice to the geologist. [Open →](https://maxim-balaguroff.github.io/how-sure/06-which-document/which-document.html)
- **[Is the answer on the page it cites?](07-library-acceptance/)** For teams that have to decide whether to accept an AI search over their documents: about forty questions, one grade each and one verdict. [Open →](https://maxim-balaguroff.github.io/how-sure/07-library-acceptance/library-acceptance.html)

Files, one-page PDFs and the Excel versions are in each tool's folder. The numbers are synthetic or come from open sources; nothing here comes from a client or an employer. Numbers 08 and 10 are not in this set; the numbering is kept so the links stay stable.

Built with AI assistance; the geology and the checks are mine.

## Using a tool

1. Open the page in the browser, or download the file from its folder.
2. Each tool checks itself: with the example in place, the bottom of the page reads ALL PASS. The count for each tool is in the table below.
3. Then put in your own numbers.

Done the first step on your own question? Send me a short summary of your result. Please do not send confidential or client data. If I can help, I may offer brief feedback. [Send the result →](https://balaguroff.com/contact?topic=result&from=github)

For a team or a class: [a workshop on these tools, from one 90-minute module to two days](https://balaguroff.com/collaboration#k6).

If a number looks wrong, please [open an issue](https://github.com/maxim-balaguroff/how-sure/issues).

<details>
<summary>Self-checks with the example in place</summary>

| Tool | Page | Workbook or script |
|---|---|---|
| 01 | ALL 32 PASS | Test sheet: ALL 32 PASS |
| 02 | ALL 24 PASS | |
| 03 | ALL 49 PASS | |
| 04 | ALL 74 PASS | Test sheet: ALL 38 PASS |
| 05 | ALL 60 PASS | |
| 06 | ALL 137 PASS | |
| 07 | ALL 112 PASS | Test sheet: ALL 38 PASS |
| 09 | | `check_numbers.py`: ALL 58 PASS |
| 11 | ALL 39 PASS | |
| 12 | ALL 27 PASS | |

</details>

## Licence and citation

Text and templates: [CC BY 4.0](LICENSE). Use them, change them, credit the source. One file has its own licence: `example-norway.csv` in tool 01 is Norwegian open data under [NLOD 1.0](https://data.norge.no/nlod/en/1.0). To credit the author: Maxim Balagurov, how-sure (2026), doi:10.5281/zenodo.24242389, github.com/maxim-balaguroff/how-sure.

To cite: Balagurov, M. (2026). *how-sure: small tools and notes from a petroleum geologist's work* (v1.9). Zenodo. [https://doi.org/10.5281/zenodo.24242389](https://doi.org/10.5281/zenodo.24242389). The DOI always points to the latest version; the *Cite this repository* button gives other formats.

Maxim Balagurov · [balaguroff.com](https://balaguroff.com) · [LinkedIn](https://www.linkedin.com/in/balagurov)
