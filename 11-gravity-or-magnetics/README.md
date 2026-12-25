# Gravity data, magnetic data or both?

English · [Русский](README.ru.md)

**A check for one geological question before a gravity or magnetic survey is ordered: what will each field tell about a sill whose top is known from seismic?**

For geologists who work in basins with dolerite sills. Describe the sill and the surveys you have in mind; the page answers the three questions below.

Why it matters in petroleum work: the strong top reflection of a dolerite sill is easy to pick on seismic; the base (and so the thickness) often is not. Thickness changes the velocity model, the depth of every horizon below and the drilling plan through hard rock.

**[Open the page](https://maxim-balaguroff.github.io/how-sure/11-gravity-or-magnetics/gravity-or-magnetics.html)** · [download the file](https://github.com/maxim-balaguroff/how-sure/releases/latest/download/gravity-or-magnetics.html) (one HTML file, works offline in any browser) · one page to print: [EN](gravity-or-magnetics-one-page.pdf) · [RU](gravity-or-magnetics-one-page.ru.pdf)

Stage: proposed programme.

[![The page on its built-in example: a sill 150 m thick, its top 1,500 m deep, gravity from the ground, magnetics from a UAV](screenshot-page.png)](https://maxim-balaguroff.github.io/how-sure/11-gravity-or-magnetics/gravity-or-magnetics.html)

## What it tells you

1. **What each field sees.** The gravity and magnetic peaks against the noise of one reading, for ground, UAV and fixed-wing surveys side by side. Each noise figure has its source or is marked as my assumption.
2. **What one field alone cannot tell apart.** Gravity measures mass per area, density contrast × thickness: a thicker, lighter sill gives the same profile. Magnetics measures susceptibility × thickness, but the width of its edge anomaly carries the depth to the top and the position of the edges.
3. **Which data pin the thickness.** For eight sets of data (gravity, magnetics, seismic top, a well and their combinations), how far the top, the edges, the mass and the thickness can still move after the data.

## The built-in example

A dolerite sill in carbonates and salt above a clastic section; a different sill from the one in tool 12, which sits in a clastic section. Top 1,500 m below ground from seismic (±40 m), 150 m thick, 6 km across the line. Density contrast 0.25 g/cm³, susceptibility contrast 0.02 SI, Earth's field 58,000 nT. Gravity from the ground, magnetics from a UAV at 30 m. One well through the sill gives the density (±10 %) and the susceptibility (±20 %).

- **Gravity:** 1.09 mGal over the middle of the sill. On the ground that is 36 times the noise of 0.03 mGal: clear. From a fixed-wing aircraft at 2.5 km resolution, 1.03 mGal against 0.5 mGal: marginal. From a small UAV, 1.08 mGal against 2 mGal: lost in noise.
- **Magnetics:** 14.4 nT from the UAV, 29 times the noise of 0.5 nT: clear from every platform.
- **One field alone:** a sill 225 m thick with a contrast of 0.167 g/cm³ differs from the example by 0.0097 mGal, a third of the ground noise: the same gravity data. Magnetics cannot split susceptibility from thickness either (0.27 nT difference), but a top 300 m deeper changes the magnetic edge anomaly by 1.43 nT, 2.9 times the noise.
- **The pair:** gravity alone fixes the mass to ±2.3 % and the thickness only to ±35 %. The seismic top moves the top from ±59 m to ±33 m but leaves the thickness at ±33 %. The density from the well pins the thickness to ±10 %. Magnetics with the core susceptibility gives ±19 % and it places the edges to ±14 m against ±59 m from gravity. Everything together: ±8.8 %.

Switch gravity to the UAV and no set of data pins the thickness: the best is ±17 % with everything together and almost all of it comes from magnetics and the well (±19 % without gravity).

**Try this:** in "Seismic top, ± m", at the end of the form under "Other data", type 10 instead of 40. A top picked four times sharper looks like the way to pin the thickness, but in the row "Gravity + seismic top" of table 3 the thickness moves only from ±33 % to ±32 %. Gravity sees thickness × density contrast. A sharper top does not split the two.

**Your own sill, about an hour:** take the depth to the top and its ± from seismic, the contrasts from a density log and core, the noise from the operator's specification. You leave with one line for the survey request: which data you need and which you do not. The numbers stay on your device. The link from "Copy a link to these inputs" holds them: do not share it if they are confidential.

**Next:** this page tells you which data pin the thickness of the sill. Whether the structure under it is real is a question for [tool 12](../12-is-the-high-real/). For magnetics on its own (line spacing, sensor height, two bodies side by side) use [tool 02](../02-magnetic-survey-check/).

## How it works

The sill is a horizontal slab, long along strike, with a flat top and base. Gravity is the closed form for a 2D rectangle (Blakely, 1995); over the middle of a wide sill it tends to 0.042 mGal per metre of sill per g/cm³ of contrast. Magnetics uses the same slab in a vertical field with induced magnetisation, as in tool 02; the formula is on the page. Gravity from a moving platform is smoothed with a Gaussian filter that keeps half the amplitude at twice the resolution length.

"Which data pin the thickness" is a linearised least-squares analysis with six unknowns: top, thickness, two contrasts, two edges. Before the data: top ±25 % of its depth; thickness and both contrasts ±50 %; edges ±1 km. Seismic replaces the spread of the top, a well replaces the spreads of the two contrasts. The well's own top and thickness hold only at the well and are not carried across the sill.

Rules, all of them my conventions. A peak of at least 5 × the noise of one reading is clear, 2 to 5 × marginal, under 2 × lost. Two sills that differ by less than 2 × that noise are the same data on one reading. Thickness to ±15 % (one standard deviation) is pinned, to ±30 % loose. Gravity counts one reading per spacing or resolution length, whichever is longer; magnetics one per 100 m.

Noise presets and their sources. Gravity resolution is the half-wavelength of the final filter.

| Platform | Gravity | Magnetics |
|---|---|---|
| Ground, 2 m | 0.03 mGal, stations 250 m apart: the level when GNSS gives station heights to ±10 cm (Seigel, 1995) | 1 nT: my assumption |
| UAV, 30 m | 2 mGal at 1 km resolution: my assumption for a small, low, slow UAV. A quadcopter reached 2–3 mGal RMS along repeated lines (Dale et al., 2026; resolution not given in the abstract); a large helicopter-type UAV at 25 m/s, flown at 340–420 m above the ellipsoid, gave a repeat-line scatter of 0.61 mGal at 1.25 km (Vyazmin and Golovan, 2023) | 0.5 nT: my assumption, the value in the example of tool 02. For comparison: a noise envelope of about ±0.05 nT in one fixed-wing UAV survey (reviewed by Zheng et al., 2021); limits of < 1 to < 10 nT in earlier UAV studies (listed by Tuck et al., 2021) |
| Fixed-wing, 80 m | 0.5 mGal at 2.5 km resolution. One airborne system quotes 0.2 mGal at 2.2 to 4 km from fixed-wing aircraft (Sander Geophysics, AIRGrav); strapdown systems sub-mGal to 2 mGal (Vyazmin and Golovan, 2023) | 0.5 nT: my assumption |

The presets are typical starting values, not a record of surveys flown. In a project, the geologist sets the geological question and interprets the data; a licensed operator designs and runs the survey.

## Where the question comes up on the Arabian Plate

There the bodies are the basement and the salt, not a sill, but the question is the same: where one field cannot separate two bodies, a second field with constraints may. In the United Arab Emirates the basement is "not imaged by seismic data anywhere within the UAE"; west of the UAE–Oman Mountains, regional gravity and aeromagnetic data put it from 5 km to more than 15 km deep; most UAE oilfields lie within basement highs (Ali et al., 2017). Offshore Abu Dhabi, the gravity inversion alone "does not delineate very well the basement morphology"; a constrained 3D inversion of both fields puts the magnetic basement at 8 to 10 km and the top of the Hormuz salt at 5.5 to 8.5 km (Geng et al., 2020). In Saudi Arabia, Saudi Aramco geoscientists combined both fields with seismic images and wells for the basement along the Red Sea coast (Dosari and Ion, 2023, conference abstract) and with seismic interpretation of the Rub' al-Khali Basin (Stewart, Hofmann and Kharouf, 2015).

The page assumes a vertical magnetic field; over the UAE it is inclined, about 34° to 41° from the horizontal. Limits says what still holds there and how to use the page.

## Checked against known answers

The page carries 39 checks and shows the result at the bottom: **ALL 39 PASS** (checked in Microsoft Edge). Each check compares the page with an answer worked out another way:

- **by hand**, from textbook relations: the Bouguer slab, half the slab over the edge of a half-plane sill, the thin-sheet limits, the magnetic extreme at √(h(h + t)), the filter and the spreads the analysis must give when the data fix only the mass (35.4 %, 9.8 % with the well density, 18.6 % with the well susceptibility);
- **by an independent calculation** ([`physics_ref.py`](physics_ref.py)): it sums 2D line masses and line dipoles over the sill, smooths by another quadrature and builds its own Jacobian. It shares the model and the rules, not the code. `python physics_ref.py` prints each value against the page and ends with **ALL 24 PASS**.

Change the code and break a formula: a row turns FAIL.

## Limits

- A 2D sill with flat top and base, uniform rock, flat ground. Real sills step between levels, thin out and have feeders; the page shows the trade-offs, not a model of a real sill.
- Vertical field and induced magnetisation only. At lower magnetic latitudes the magnetic anomaly of a long sill changes shape and keeps only a share of its strength, sin²I + cos²I·sin²β (I inclination, β strike from magnetic north), the same rule as in tool 02. The magnetic peaks are then a guide only, but the table of data sets still works: divide the magnetic noise by this share and type the field of the site. Over the UAE the inclination is about 34° to 41° and the field 43,000 to 45,000 nT (Ali et al., 2017; [IGRF-14](https://geomag.bgs.ac.uk/data_service/models_compass/igrf_calc.html), December 2026). The weakest case there is a sill striking north at 34°, share 0.31: type 1.6 instead of 0.5 as the UAV magnetic noise and 43000 instead of 58000 as the Earth's field. In the example the edges from magnetics go from ±14 to ±58 m, no thickness moves by more than 1.3 % and the gravity rows do not change.
- Dolerites often carry strong remanence, which can change the sign of the magnetic anomaly.
- The magnetic noise is instrument and survey noise only. In trap provinces, shallow lavas, tuffs and other sills add geological magnetic noise, which can be much larger. The UAV itself makes interference near the sensor, with peaks of 21.4 to 574.2 nT on four mapped UAVs (Tuck et al., 2021); the sensor is moved away from it or the interference is compensated.
- The regional field and other density contrasts (salt, basement) are not modelled. The noise figures do not include the error of separating the sill from the regional trend; in a real survey that error adds to the noise.
- Noise is independent between readings; levelling errors and other correlated noise make things worse.
- Linearised: the spreads hold for small changes around the sill you describe. A real design and inversion run in 3D with all wells and horizons. The page frames the question; it does not replace the operator's design.

## Files

| File | What it is |
|---|---|
| [`gravity-or-magnetics.html`](gravity-or-magnetics.html) | The page: one file, no internet needed, no data leaves the browser |
| [English](gravity-or-magnetics-one-page.pdf), [Russian](gravity-or-magnetics-one-page.ru.pdf) | One page to print |
| [`physics_ref.py`](physics_ref.py) | Independent sums behind the checks (Python, numpy) |
| `screenshot-page.png` | The page on its example |

The check is based on my experience integrating potential-field and field data in Arctic and East Siberian regional projects. A UAV survey is one possible next step.

Related work: Balagurov et al., 2026, [Integrated Geophysical Interpretation for Geological Modeling of a Structurally Complex Region Influenced by Salt Tectonics and Magmatism (Eastern Siberia, Russia)](https://doi.org/10.1007/978-981-95-9869-4_83), Proceedings of IFEDC 2025, Springer. That work combines seismic with gravity and magnetic anomaly mapping in a section with salt and intrusive magmatic bodies. It names scattering caused by intrusions as a residual uncertainty. The example here is synthetic and is not taken from that paper.

References: Blakely, R. J. (1995). *Potential Theory in Gravity and Magnetic Applications*. Cambridge University Press. Seigel, H. O. (1995). *A Guide to High Precision Land Gravimeter Surveys*. Scintrex. Sander Geophysics. AIRGrav airborne gravity, [sgl.com/gravity.html](https://www.sgl.com/gravity.html). Vyazmin, V. S., Golovan, A. A. (2023). Strapdown airborne gravimetry based on aircrafts and UAVs: postprocessing algorithms and new results. *IAG Symposia* 156. [doi:10.1007/1345_2023_219](https://doi.org/10.1007/1345_2023_219). Dale, B., Becker, D., Enzlberger Jensen, T., Forsberg, R. (2026). DroneSOM—Towards a Drone-Based Gravity Observation System. *IAG Symposia* 158 (GGHS 2024), open access. [doi:10.1007/1345_2025_303](https://doi.org/10.1007/1345_2025_303). Zheng, Li, Xing, Zhang (2021). Unmanned aerial vehicles for magnetic surveys: a review on platform selection and interference suppression. *Drones*, 5(3), 93, open access. [mdpi.com/2504-446X/5/3/93](https://www.mdpi.com/2504-446X/5/3/93). Tuck, L. E., Samson, C., Laliberté, J., Cunningham, M. (2021). Magnetic interference mapping of four types of unmanned aircraft systems intended for aeromagnetic surveying. *Geoscientific Instrumentation, Methods and Data Systems*, 10, 101–112. [doi:10.5194/gi-10-101-2021](https://doi.org/10.5194/gi-10-101-2021). Ali, M. Y., Fairhead, Green, Noufal (2017). Basement structure of the United Arab Emirates derived from an analysis of regional gravity and aeromagnetic database. *Tectonophysics*, 712–713, 503–522. [doi:10.1016/j.tecto.2017.06.006](https://doi.org/10.1016/j.tecto.2017.06.006). Geng, Ali, Fairhead, Bouzidi, Barkat (2020). Morphology of the basement and Hormuz salt distribution in offshore Abu Dhabi from constrained 3-D inversion of gravity and magnetic data. *Tectonophysics*, 791, 228563. [doi:10.1016/j.tecto.2020.228563](https://doi.org/10.1016/j.tecto.2020.228563). Dosari and Ion (2023). Basement architecture within coastal area of the Red Sea, Saudi Arabia. *Search and Discovery* 91204. Stewart, Hofmann, Kharouf (2015). Structural evolution of the Rub' Al-Khali Basin, Saudi Arabia. ICE 2015, *Search and Discovery* 90217.

Send me a short summary of your result. Please do not send confidential or client data. If I can help, I may offer brief feedback. [balaguroff.com/contact](https://balaguroff.com/contact?topic=result&from=11)

Example: synthetic numbers; no survey data.

Built with AI assistance; the geology and the checks are mine.

Licence: [CC BY 4.0](../LICENSE). Maxim Balagurov, Senior Geologist · v1.9 · DOI [10.5281/zenodo.24242389](https://doi.org/10.5281/zenodo.24242389)
