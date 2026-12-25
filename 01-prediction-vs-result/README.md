# Prediction vs. result

English · [Русский](README.ru.md)

**A post-drill look-back template for well predictions, in Excel and as a page in the browser.**

A well recommendation is a prediction. After drilling, I go back and check it against what the bit found. A hit can be right for the wrong reason. Misses often share a cause. This workbook keeps that check in one place: one row per target, filled in before drilling and again after.

For geologists who recommend wells and the managers who sign them off.

**[Open the page](https://maxim-balaguroff.github.io/how-sure/01-prediction-vs-result/prediction-vs-result.html)** · [download the page](https://github.com/maxim-balaguroff/how-sure/releases/latest/download/prediction-vs-result.html) (one HTML file, works offline) · **[Download the workbook (.xlsx)](https://github.com/maxim-balaguroff/how-sure/raw/main/01-prediction-vs-result/prediction-vs-result.xlsx)** · [One page, PDF](prediction-vs-result-one-page.pdf) · [Одна страница по-русски, PDF](prediction-vs-result-one-page.ru.pdf) · [Watch 40 seconds →](https://balaguroff.com/collaboration#k1)

![Summary sheet of the built-in example: mean depth error +8.5 m; 7 of 10 tops inside the stated range, where chance allows 6 to 10; carbonate tops +20 m deep on average, clastic tops -3 m](screenshot-summary.png)

**Try this:** on the page, in the row EX-02 Lime B, change the stated range from 20 to 30. Scroll up. Finding B now reads "8 of 10 tops landed inside ranges signed at 80%": the share that was promised. Finding A still shows all five carbonate tops deep, by 20 m on average. A wider range hides the miss. It does not correct the next prediction.

**Next:** the tool checks past predictions. It does not say which target to drill first. If you found a bias, correct it first. Then put the volume of each new target as a range: [How much is there and how sure?](../04-volume-range/) Both steps together: [Which drilling target comes first?](https://balaguroff.com/collaboration#k1)

## What it tells you

- **Bias by group.** Do tops come in deep or shallow and in which group? In the example, all five carbonate tops came in deep and the clastic sands did not.
- **Calibration, with chance allowed for.** A range signed at P10-P90 should hold about eight times in ten. Summary shows how many tops landed inside, how many chance alone would allow and which range multiplier would have held the stated confidence.
- **Hits for the wrong reason.** Right depth, wrong geology. A plain hit rate never shows them.
- **Causes that repeat.** One main cause per target, counted across wells, so the next recommendation fixes the cause rather than widening every range.

## How it works

1. **Before drilling**, fill the blue prediction columns on Look-back: the date, the top with the ± range you are ready to sign, the net reservoir, the fluid and what the prediction rests on. Leave them as they are once the well is spudded.
2. **After drilling**, fill *What the bit found*. The grey columns work out the depth error, the error in units of your range, the net reservoir error, whether the fluid matched and the outcome.
3. **For every target, hits included**, record whether the reasoning was right, the main cause of the difference and what changes in the next recommendation.

![Look-back sheet: prediction, result and the difference for the ten example targets](screenshot-look-back.png)

![Look-back sheet, right-hand side: outcome, whether the reasoning was right, main cause and what changes next time](screenshot-why.png)

## Sheets

| Sheet | What is on it |
|---|---|
| Start | How to use it, conventions, colour key. |
| Look-back | One row per target. Blue columns hold the prediction and the result; grey columns hold the formulas; the last columns hold the cause and the lesson. |
| Summary | Depth bias and spread, overall and for up to four groups (type their names in the yellow cells). Tops inside the stated range against the band chance allows, with a one-line reading. Net reservoir, fluid, outcomes, hits for the wrong reason, causes. |
| Test | 32 results from the example compared with hand-worked answers. |
| Lists | Drop-down lists of causes, fluids and answers. Edit them for your area. |

## Checked against a known answer

The built-in example is ten targets in six wells, carbonate and clastic. I worked the answers out by hand and typed them into the Test sheet, which compares them with the workbook line by line. With the example in place, Test reads **ALL 32 PASS**. The page does the same sums in the browser and shows its own checks at the bottom: **ALL 32 PASS**.

The same 32 numbers were recomputed by separate code and by an independent spreadsheet-formula engine. The workbook was recalculated in Google Sheets. All of them agree. Flip the sign of the depth error in one row (Look-back M8) and four lines turn to FAIL. Change or clear the example and Test reads *checks off: example changed or cleared*. Typing units into a number cell or leaving a range at zero gives a blank, not an error.

Real wells: [`example-norway.csv`](example-norway.csv) holds 50 targets from the open table of the Norwegian Offshore Directorate, under [NLOD 1.0](https://data.norge.no/nlod/en/1.0). Save it and press Open CSV on the page: 38 of 50 tops are inside their P90 to P10 ranges, chance allows 35 to 44. The choice of rows and the changes are written in the file.

## Limits

- It counts and compares. The cause and the lesson stay a geologist's call. It does not replace a post-well report or a velocity study.
- The ± range is treated as symmetric. If your P10 and P90 sit unevenly around the P50, use the wider half.
- The range multiplier pools all groups. If one group is biased, fix the bias before widening anything.
- One main cause per target. If two mattered, pick the one that moved the number most and name the other in the lesson.
- The outcome looks at the top and the fluid. Net reservoir error is shown but does not change the outcome.
- A small sample says little. The chance band on Summary shows how little: with 10 targets at 80%, anything from 6 to 10 inside is ordinary.
- Tops in one well share the errors of the layers above them. Compare the thickness of each layer before you count them as separate results.
- A prediction written down after spud is not a prediction. The date column is there to keep that honest.

## Conventions

- Depths in metres TVDSS, positive down, typed without a comma: 1900, not 1,900. On the page feet work too, if every number is in feet. A positive depth error means the top came in deeper than predicted.
- Net reservoir in metres true vertical thickness, with the same cut-offs before and after drilling.
- The ± range is half of the range you were ready to sign. If you sign P10-P90, set the confidence on Summary to 80%.
- The formulas use only functions Excel has had since 2007. No macros, no add-ins, no external links.

## Files

| File | What it is |
|---|---|
| `prediction-vs-result.xlsx` | The template, with the built-in example in place. |
| [`prediction-vs-result.html`](prediction-vs-result.html) | The same look-back as a page: one file, no internet needed, nothing you type leaves the browser. In English. |
| [`example-norway.csv`](example-norway.csv) | Fifty real targets for Open CSV, from the Norwegian open table. |
| `prediction-vs-result-one-page.pdf` | The idea on one page, with the example chart. Also as `.png`. |
| `prediction-vs-result-one-page.ru.pdf` | The same page in Russian. Also as `.png`. |
| `screenshot-*.png` | The screenshots on this page. |

Send me a short summary of your result. Please do not send confidential or client data. If I can help, I may offer brief feedback. [balaguroff.com/contact](https://balaguroff.com/contact?topic=result&from=01)

Example: synthetic numbers; no company data. Built with AI assistance; the geology and the checks are mine.

Licence: [CC BY 4.0](../LICENSE). Maxim Balagurov, Senior Geologist · v1.9, December 2026 · DOI [10.5281/zenodo.24242389](https://doi.org/10.5281/zenodo.24242389)
