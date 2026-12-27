# Psychrometric calculator

Online psychrometric calculator and chart in SI units, for HVAC work.

**Open it: https://guiks-zero.github.io**

## What it does

- **Any two inputs.** Fill in any two of ten properties plus the altitude, and the page works out the rest. There are no drop-downs and no fixed input pair: 39 of the 45 possible pairs are accepted. The other six are refused because the two properties say the same thing, or are too sensitive to rounding.
- **Live chart.** The chart is redrawn for the altitude you enter. Click it to add a point, or drag a point to change it. The Delete key removes the selected point. Zoom with the mouse wheel and drag the background to pan.
- **Values at the cursor.** A small window follows the mouse with the seven main properties and highlights the lines that cross at that point. Hover over a point to read its values. Hover over a process to see its sensible, latent and total heat, with the two parts drawn on the chart. Chart lines and cursor lines are switched on and off separately.
- **Protractor.** Drag the dot, or type a sensible heat ratio, and the page draws that line through the selected point and gives the apparatus dew point. The page explains how to use it.
- **Processes.** Press *Draw processes* and click the points in order, or pick them in the table. You get total, sensible and latent heat in kW, the sensible heat ratio and the water added or condensed, in kg/h and also in litres and cubic metres per second, minute, hour or day.
- **End point calculator.** Works out the state after mixing, sensible heating or cooling, a cooling coil, heat recovery, or water or steam humidification. It also gives the supply air flow for a room from its sensible and latent loads. Calculated points stay linked to the points they come from: change the outdoor air or the room and the rest of the cycle follows.
- **Heat recovery.** The effectiveness is yours to set, with presets for the EU minimum for non-residential units (73%, or 68% for run-around coils) and for bypass. The page reports condensation and frost risk on the extract side.
- **Air flow.** Enter m³/h at one point. The page converts it to the mass of dry air and rescales every process, and it warns you when the flows at a point do not balance. It also warns you when a cooling coil appears to add water to the air.
- **Export and share.** Save the chart as PNG and the tables as CSV, or copy a link that opens your points and processes. The data sits after the `#` in the link, which browsers do not send to the server.
- **Six languages.** English, Portuguese (Portugal and Brazil), Spanish, French and German.
- **One file.** `index.html` holds everything. There are no libraries and no trackers, and what you type stays in your browser.

The ten properties are dry bulb, wet bulb, dew point, relative humidity, humidity ratio, enthalpy, specific volume, density, partial vapour pressure and saturated vapour pressure.

## How it was checked

- The core calculation was compared with [PsychroLib](https://github.com/psychrometrics/psychrolib) 2.5.0 in 28,500 cases. The largest temperature difference was 0.027 °C, in the dew point, and it comes from PsychroLib's default stopping tolerance.
- Density and the two vapour pressures were added later as inputs. They were checked by recalculating 3,000 known states from every new pair.
- The end point calculator was checked with about 140,000 random results across its eight calculations, by closing the water and energy balances with separate code.
- PsychroLib uses the same equations, so this confirms the programming, not the physical accuracy.

## Limitations

- Moist air is treated as an ideal gas.
- Pressure comes from altitude through the standard atmosphere, not from a local measurement.
- A process is only a start and an end state. The page does not model a coil or select equipment.
- Near 0 °C the wet bulb can have two solutions, one over water and one over ice. The page shows one and warns you.

This is a free tool, provided as is and without warranty. Check the results before using them in a design.

## Credits

- **Concept, requirements and user testing:** guiks-zero.
- **Code:** written with Claude, Anthropic's AI assistant.
- **Method:** not original. The equations and coefficients are those published by ASHRAE and by Hyland and Wexler.
- **Starting point:** [Jacob Knight's psychrometric calculator](https://www.kwangu.com/work/psychrometric.htm) and [FlyCarpet's Online Interactive Psychrometric Chart](http://www.flycarpet.net/en/psyonline), which helped a great deal.

Not affiliated with ASHRAE or the authors cited, who have not reviewed this page.

## References

- ASHRAE (2021). *ASHRAE Handbook: Fundamentals*, SI ed., ch. 1. Atlanta: ASHRAE.
- European Commission (2014). Commission Regulation (EU) No 1253/2014 with regard to ecodesign requirements for ventilation units. *Official Journal of the European Union*, L 337, 8. https://eur-lex.europa.eu/eli/reg/2014/1253/oj
- FlyCarpet Inc. (2026). *Online Interactive Psychrometric Chart*. http://www.flycarpet.net/en/psyonline
- Hyland, R. W., Wexler, A. (1983). Formulations for the thermodynamic properties of the saturated phases of H₂O from 173.15 K to 473.15 K. *ASHRAE Transactions*, 89(2A), 500–519.
- Knight, J. (2020). *Psychrometric Calculator*. https://www.kwangu.com/work/psychrometric.htm
- Meyer, D., Thevenard, D. (2019). PsychroLib: a library of psychrometric functions to calculate thermodynamic properties of air. *Journal of Open Source Software*, 4(33), 1137. https://doi.org/10.21105/joss.01137
- Romps, D. M. (2026). Wet-bulb temperature from pressure, relative humidity, and air temperature. *Journal of Applied Meteorology and Climatology*, 65(2), 285–298. https://doi.org/10.1175/JAMC-D-25-0130.1
