# Adhesive damage in a bonded steel and aluminium assembly

Steel and aluminium contract at different rates as they cool. When an adhesive joins the parts, that mismatch loads the bond line. This study uses sequential thermal and mechanical simulations in Abaqus to investigate how the production process affects an adhesively bonded vehicle body structure.

## Study materials

| Stage | Model | Setup and assumptions |
| --- | --- | --- |
| Transient cooling | `Thermal_Apr12.cae` | [Thermal input slides](Thermalanalysis_Inputdeck.pptx) and [thermal journal](Thermal_Apr12.jnl) |
| Mechanical response | `Mechanicalanalysis.cae` | [Mechanical input slides](Mechanicalanalysis_Inputdeck.pptx) and [mechanical journal](Mechanicalanalysis.jnl) |

The study report is the PDF in the repository root. Start there for the research question and interpretation of the results. The two slide decks give a shorter overview of the model inputs.

## How the analyses connect

1. **Calculate the temperature history.** The thermal model defines an initial temperature, material properties and heat exchange at exposed surfaces. The transient heat transfer step calculates how the assembly cools.
2. **Transfer the temperature field.** The mechanical model reads nodal temperatures from a thermal output database and applies them as a predefined field.
3. **Inspect the bond line.** The structural model includes cohesive elements for the adhesive. Review their response alongside the thermal expansion properties and mechanical constraints.

## Reproducing the setup

Open working copies of the `.cae` files in a compatible Abaqus/CAE release. The journals record Abaqus 2017 sessions. They refer to an external input deck and a local thermal results file that are absent from this repository.

For a new analysis, check the thermal output requests, run the thermal job and point the mechanical temperature field to the resulting `.odb`. Verify node correspondence and the selected time interval before starting the mechanical job.
