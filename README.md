<a className="gh-badge" href="https://datahub.io/core/datapackage-factory-openMV"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

42 small datasets for teaching statistics and process improvement, most of them measurements from factories: a distillation column over two and a half years, plastic film thickness, pulp quality, the taste of cheddar. Collected by Kevin Dunn at OpenMV.net for the book Process Improvement using Data.

## Data

Each dataset is one CSV file, as collected from [OpenMV.net](https://openmv.net/), which has a page about each with its source. One change: in Class grades, three rows where the final grade is missing had an extra comma at the end, which is removed so every row has six cells.

| Dataset | What it holds |
|---|---|
| [Aeration rate](aeration-rate/data/aeration-rate.csv) | The total airflow added to an aeration tank, in litres, during a 1 minute period |
| [Ammonia concentration](ammonia-concentration/data/ammonia-concentration.csv) | The ammonia concentration in a liquid stream, measured every 6 hours, from a waste water treatment unit |
| [Batch yield and purity](batch-yield-purity/data/batch-yield-purity.csv) | The percentage yield from a batch reactor, and the purity of the feedstock |
| [Batch yields](batch-yields/data/batch-yields.csv) | The historical percentage yields from a batch reactor for 300 sequential batches |
| [Bioreactor yields](bioreactor-yields/data/bioreactor-yields.csv) | The percentage yield from a bioreactor given the temperature, impeller speed, duration, and whether or not the reactor has baffles |
| [Blender efficiency](blender-efficiency/data/blender-efficiency.csv) | The effect of 4 factors on blending efficiency |
| [Brittleness index](brittleness-index/data/brittleness-index.csv) | A plastic product is produced in three parallel reactors (TK104, TK105, or TK107) |
| [Certificates of analysis](certificates-of-analysis/data/certificates-of-analysis.csv) | Four properties of an important powder raw material were transcribed from the supplier's certificates of analysis |
| [Cheddar cheese](cheddar-cheese/data/cheddar-cheese.csv) | Concentrations of acetic acid, H2S, and lactic acid in 30 samples of mature cheddar cheese |
| [Class grades](class-grades/data/class-grades.csv) | Grades from a Chemical Engineering course at McMaster University |
| [Distillate flowrate](distillate-flowrate/data/distillate-flowrate.csv) | The flow rate of distillate from the top of a distillation column |
| [Distillation tower](distillation-tower/data/distillation-tower.csv) | Snapshot measurements on 27 variables from a distillation column |
| [Electricity usage](electricity-usage/data/electricity-usage.csv) | Number of kilowatt-hours used in a residential home over a 3.5 month period, 25 November 2011 to 17 March 2012 |
| [Film thickness](film-thickness/data/film-thickness.csv) | The thickness of a plastic film is measured in 4 positions after being cut |
| [Flotation cell](flotation-cell/data/flotation-cell.csv) | Data from a zinc-lead flotation cell measured on 5 variables |
| [Food consumption](food-consumption/data/food-consumption.csv) | The relative consumption of certain food items in European and Scandinavian countries |
| [Food texture](food-texture/data/food-texture.csv) | Texture measurements of a pastry-type food |
| [Gas furnace](gas-furnace/data/gas-furnace.csv) | The gas furnace data set from Box and Jenkins' book on Time Series Analysis (series J) |
| [Kamyr digester](kamyr-digester/data/kamyr-digester.csv) | Pulp quality is measured by the lignin content remaining in the pulp: the Kappa number |
| [Kappa number](kappa-number/data/kappa-number.csv) | The Kappa number from a pulp mill |
| [LDPE](LDPE/data/LDPE.csv) | Data from a low-density polyethylene production process |
| [Oil company DOE](oil-company-doe/data/oil-company-doe.csv) | Experimental data |
| [Paper basis weight](paper-basis-weight/data/paper-basis-weight.csv) | The dry basis weight of paper is a measure of its density |
| [Peas](peas/data/peas.csv) | The taste of 27 pea varieties as measured by judges |
| [Raw material height in a container](raw-material-height/data/raw-material-height.csv) | The height of plastic pellets in a tall narrow container, measured over a period of 3 months |
| [Raw material outcome](raw-material-outcome/data/raw-material-outcome.csv) | Six characterizing measurements for batches of plastic pellets |
| [Raw material properties](raw-material-properties/data/raw-material-properties.csv) | Measured characteristics of several batches (lots) of plastic pellets |
| [Room temperatures](room-temperatures/data/room-temperatures.csv) | Temperature measurements, in Kelvin, taken from 4 corners of a room |
| [Rubber colour](rubber-colour/data/rubber-colour.csv) | The colour of a rubber product |
| [Sawdust](sawdust/data/sawdust.csv) | Sawdust from birch, pine a spruce were blended in specific ratios |
| [Silicon wafer thickness](silicon-wafer-thickness/data/Silicon%20wafer%20thickness.csv) | Thickness of a single wafer, measured at 9 locations for 184 consecutive batches |
| [Six-point board thickness](six-point-board-thickness/data/six-point-board-thickness.csv) | Thickness of 2x6 SPF boards from a saw mill |
| [Solvents](solvents/data/solvents.csv) | Physical properties of various chemical solvents, such as melting point, boiling point, dipole moment, refractive index, density, solubility |
| [Systematic method](systematic-method/data/systematic-method.csv) | Data are from an open-ended question on a final exam |
| [Tablet NIR spectral data](tablet-spectral/data/tablet-spectral.csv) | Spectra, measured in the transmittance mode, of 460 pharmaceutical tablets |
| [Travel times](travel-times/data/travel-times.csv) | A driver uses an app to track GPS coordinates as he drives to work and back each day |
| [Unlimited time test 2](unlimited-time-test-2/data/unlimited-time-test-2.csv) | The grades from a midterm exam, as well as the time taken by the student to write the exam |
| [Unlimited time test 3](unlimited-time-test-3/data/unlimited-time-test-3.csv) | The grades from a midterm exam, as well as the time taken by the student to write the exam |
| [Unlimited time test](unlimited-time-test/data/unlimited-time-test.csv) | The grades from a midterm exam, as well as the time taken by the student to write the exam |
| [Website traffic](website-traffic/data/website-traffic.csv) | The number of visits to a small website on each day |
| [Wine DOE](wine-doe/data/wine-doe.csv) | Data from a fractional factorial for profiling a new wine |
| [Wood fibres](wood-fibres/data/wood-fibres.csv) | A sample of aspen tree fibre as characterized by a fibre quality analyzer (FQA) |

## License

OpenMV.net says: "You are generally free to use these datasets in any way you like." Our packaging is under the [Public Domain Dedication and License](https://opendatacommons.org/licenses/pddl/1-0/).
