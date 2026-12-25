# Geological brief for a UAV magnetic survey

English · [Русский](README.ru.md)

**What must the survey answer and what will you do with each result? Agree on both before the flight.**

For the geologist who orders a magnetic survey and the licensed operator who flies it. The brief gives the geological question and the decision, the target and its expected response, the survey requirements, the accepted data, the stop points and who is responsible for what. Each field answers one question the operator would otherwise have to ask.

**In the filled example** a well is planned and a dolerite dyke may run within 500 m of it. Can the survey show the dyke? Yes, if the dolerite is fresh: 10.6 nT, 21 times the noise. The decision for each result, from no anomaly to a strong one, is written before the flight.

**[Open the filled example, page 3](https://maxim-balaguroff.github.io/how-sure/09-uav-survey-brief/uav-survey-brief.pdf#page=3)** · [the decisions, page 5](https://maxim-balaguroff.github.io/how-sure/09-uav-survey-brief/uav-survey-brief.pdf#page=5) · Word template [EN](uav-survey-brief.docx) [RU](uav-survey-brief.ru.docx) · PDF [EN](uav-survey-brief.pdf) [RU](uav-survey-brief.ru.pdf)

- **Try this:** section 1 of the example takes the dyke as vertical. Give it a dip of 80°, only 10° off vertical. How far does it move between its top at 300 m and the reservoir at 1,800 m? About 265 m, five times the 50 m accuracy of the map. Why: the map shows the top of the dyke and magnetic data do not fix the dip. Look for the dip on seismic data before you use the distance rule.
- **Your own survey:** in the first hour fill in sections 1 and 5 of the Word template: the decision, the accepted distance and what you will do after each result. For section 5 copy the rows of the example and write your own decisions. Have ready the depth and size of the target, the magnetic susceptibility of the rock and the Earth's field at the site. You leave with rules that can be signed before the flight. The file stays on your computer.
- **Next:** before you send the brief, check in [tool 02](../02-magnetic-survey-check/) that the target can be seen from this height and with this line spacing. If the question is the thickness of a sill, use [tool 11](../11-gravity-or-magnetics/).
- **At low latitudes:** in the example the Earth's field is almost vertical. Over Abu Dhabi (44,055 nT, inclination 38.5°) the same north-south dyke gives 3.3 nT: 6.6 times the noise instead of 21.

Stage: proposed programme. A licensed operator carries out the survey. My role is the geological problem statement and the interpretation.

Send me a short summary of your result. Please do not send confidential or client data. If I can help, I may offer brief feedback. [balaguroff.com/contact](https://balaguroff.com/contact?topic=result&from=09)

Example: synthetic numbers; no survey, area or well data. The dyke is the one from tool 02. `check_numbers.py` recomputes every computed number in the example (ALL 58 PASS), not the numbers of a brief you fill in.

Built with AI assistance; the geology and the checks are mine.

Licence: [CC BY 4.0](../LICENSE). Maxim Balagurov, Senior Geologist · v1.9 · DOI [10.5281/zenodo.24242389](https://doi.org/10.5281/zenodo.24242389)
