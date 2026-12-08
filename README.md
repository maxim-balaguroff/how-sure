# how-sure

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24242389.svg)](https://doi.org/10.5281/zenodo.24242389)

English · [Русский](README.ru.md)

**Ten small tools for a question every geologist meets: how sure is the answer, and what would make it surer?**

Each one opens in the browser in a few seconds, starts on a worked example and checks its own arithmetic.

**[Try one in the browser →](https://maxim-balaguroff.github.io/how-sure/01-prediction-vs-result/prediction-vs-result.html)** · [How the self-checks work](#using-a-tool) · [balaguroff.com](https://balaguroff.com)

<a href="02-magnetic-survey-check/"><img src="02-magnetic-survey-check/cover.png" width="49%" alt="What must the survey detect?"></a> <a href="04-volume-range/"><img src="04-volume-range/cover.png" width="49%" alt="How much, and how sure?"></a> <a href="06-which-document/"><img src="06-which-document/cover.png" width="49%" alt="Which document is right?"></a> <a href="12-is-the-high-real/"><img src="12-is-the-high-real/cover.png" width="49%" alt="Is the high real?"></a>

## Tools

### Before the money is spent

- **[What must the survey detect?](02-magnetic-survey-check/)** A magnetic survey checked on paper: does the body stand above the noise, and do two bodies show as two? [Open →](https://maxim-balaguroff.github.io/how-sure/02-magnetic-survey-check/magnetic-survey-check.html)
- **[What must the survey answer?](09-uav-survey-brief/)** The page the survey operator gets before the flight: the question, the target and what each result will mean. [PDF →](09-uav-survey-brief/uav-survey-brief.pdf)
- **[Gravity, magnetics or both?](11-gravity-or-magnetics/)** A sill from the ground, a UAV or an aircraft: what each field sees, and which pair pins the thickness. [Open →](https://maxim-balaguroff.github.io/how-sure/11-gravity-or-magnetics/gravity-or-magnetics.html)
- **[Five wells: which five?](03-shallow-wells-plan/)** Only a few wells are allowed. Which sites first, and how the first cores change the rest of the plan. [Open →](https://maxim-balaguroff.github.io/how-sure/03-shallow-wells-plan/shallow-wells-plan.html)
- **[How much, and how sure?](04-volume-range/)** Oil in place as a range instead of one number, and the input that moves it most. [Open →](https://maxim-balaguroff.github.io/how-sure/04-volume-range/volume-range.html)
- **[When did the fault move?](05-fault-timing/)** One fault checked before it goes into the fault model: when it grew, and what the reservoir faces across it. [Open →](https://maxim-balaguroff.github.io/how-sure/05-fault-timing/fault-timing.html)
- **[Is the high real?](12-is-the-high-real/)** A high under a sill may be real, or it may be the sill's fast rock lifting the picture. [Open →](https://maxim-balaguroff.github.io/how-sure/12-is-the-high-real/is-the-high-real.html)

### After the well

- **[Did the prediction hold?](01-prediction-vs-result/)** Each prediction next to what the bit found: the difference, its cause and what changes in the next well. [Open →](https://maxim-balaguroff.github.io/how-sure/01-prediction-vs-result/prediction-vs-result.html)

### Before the data go into the database

- **[Which document is right?](06-which-document/)** Three documents give three depths for the same well. The tool finds which one is right, and why. [Open →](https://maxim-balaguroff.github.io/how-sure/06-which-document/which-document.html)
- **[Is the answer on the page it cites?](07-library-acceptance/)** Before trusting a document search: about forty questions, one grade each, and the share answered from the right page. [Open →](https://maxim-balaguroff.github.io/how-sure/07-library-acceptance/library-acceptance.html)

Files, one-page PDFs and the Excel versions are in each tool's folder. The numbers are synthetic or come from open sources; nothing here comes from a client or an employer. Numbers 08 and 10 are not in this set; the numbering is kept so the links stay stable.

## Using a tool

1. Open the page in the browser, or download the file from its folder.
2. Each tool checks itself: with the example in place, the bottom of the page reads ALL PASS. The count for each tool is in the table below.
3. Then put in your own numbers.

Done the first step on your own question? Send me the result, without confidential or client data. If brief feedback can help, I reply with one page: what the result shows, what it does not show, and which data would change it. [Send the result →](https://balaguroff.com/contact?topic=result&from=github)

For a team or a class: [a one- or two-day workshop on these tools](https://balaguroff.com/collaboration#k6).

If a number looks wrong, please [open an issue](https://github.com/maxim-balaguroff/how-sure/issues).

<details>
<summary>Self-checks with the example in place</summary>

| Tool | Page | Workbook or script |
|---|---|---|
| 01 | ALL 32 PASS | Test sheet: ALL 32 PASS |
| 02 | ALL 24 PASS | |
| 03 | ALL 49 PASS | |
| 04 | ALL 74 PASS | Test sheet: ALL 38 PASS |
| 05 | ALL 58 PASS | |
| 06 | ALL 130 PASS | |
| 07 | ALL 112 PASS | Test sheet: ALL 38 PASS |
| 09 | | `check_numbers.py`: ALL 44 PASS |
| 11 | ALL 38 PASS | |
| 12 | ALL 27 PASS | |

</details>

## Licence and citation

Text and templates: [CC BY 4.0](LICENSE). Use them, change them, credit the source. To credit the author: Maxim Balagurov, how-sure (2026), doi:10.5281/zenodo.24242389, github.com/maxim-balaguroff/how-sure.

To cite: Balagurov, M. (2026). *how-sure: small tools and notes from a petroleum geologist's work* (v1.8). Zenodo. [https://doi.org/10.5281/zenodo.24242389](https://doi.org/10.5281/zenodo.24242389). The DOI always points to the latest version; the *Cite this repository* button gives other formats.

Maxim Balagurov · [balaguroff.com](https://balaguroff.com) · [LinkedIn](https://www.linkedin.com/in/balagurov)
