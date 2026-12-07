# Description of the data

This folder contains the raw data from the four experiments.

* `data_zebrafish_TDT.xlsx`: Data recorded during the experiments, and daily temperature records from the fish facility (seven sheets, described below).
* `pico_data/`: Temperatures recorded by the loggers during each trial (88 `.csv` files, described at the end of this document).

Please note the following for all sheets:

* Life stages are coded as `young_embryos` (early embryos, exposed from 2 hours post-fertilisation), `old_embryos` (late embryos, 26 hours post-fertilisation) and `larvae` (4 days post-fertilisation).
* Missing values are written as `NA`.
* Clock times are local times in Gothenburg, Sweden. When read in R, they are given the date 1899-12-31, which should be ignored.
* Times in videos are written as hours:minutes:seconds:hundredths of a second.
* All temperatures are in °C.
* `Exclude` indicates whether an observation was excluded (`yes`, `no` or `maybe`). We only analysed observations marked `no`. The reason for each exclusion is in `Notes`.

## **data_zebrafish_TDT.xlsx**

### `LT50` (Experiment 1: chronic exposure)

Survival to hatching of embryos held at constant temperatures from fertilisation to hatching. One row per beaker (40 rows).

* `Date_egg_collection`: Date on which eggs were collected.
* `Date_experiment`: Date on which the exposure started.
* `Time_start_experiment`: Time at which the first beakers were placed on the heating table.
* `Time_end_transfer`: Time at which the last beakers were placed on the heating table.
* `Order_sample_transfer`: Order in which the rows of beakers were placed on the heating table.
* `Order_temp_gradient`: Direction of the temperature gradient across the ten columns of the heating table.
* `Row`: Row of the heating table (A, B, D or E).
* `Sample`: Identity of the beaker: the row (letter) followed by the column of the heating table (1 to 10). Beakers in the same column share a temperature.
* `Temperature_assay`: Target temperature of the beaker. The analysis uses the temperature measured by the logger of each column, not this value.
* `Duration_exposure`: Duration of the exposure (`fertilisation_to_hatching` for all beakers).
* `N_total`: Number of embryos placed in the beaker.
* `Mortality_day_X_morning`, `_midday`, `_afternoon`: Number of embryos found dead at each check since the previous check. Day 1 is the day of fertilisation. Checks were made at about 10:00, 13:00 and 16:00.
* `Hatching_day_X_morning`, `_midday`, `_afternoon`: Number of embryos that hatched since the previous check, at the same checks.
* `N_malformed`: Number of hatchlings with visible deformities.
* `Notes`: Comments. One beaker was left out of the heating table for 30 minutes and was excluded.

### `CTMAX_embryos` (Experiment 2: dynamic assays, late embryos)

Time at which each embryo stopped moving while temperature increased at a constant rate. Embryos were filmed, and the videos were scored afterwards in reverse (i.e., from the end of the trial). One row per embryo (640 rows).

* `Date_egg_collection`: Date on which eggs were collected.
* `Date_experiment`: Date of the trial.
* `Ramping`: Target ramping rate (0.06, 0.25, 0.33 or 0.66 °C/min). The analysis uses the rate measured by the logger in each trial.
* `Starting_temperature`: Water temperature at the start of the trial.
* `Time_start_video`: Clock time at which the video started.
* `Duration_video`: Total duration of the video.
* `Time_CTmax_in_reverse_video`: Time of the last movement of the embryo, measured from the start of the reversed video. The time to endpoint is `Duration_video` minus this value.
* `Egg_ID`: Number given to each egg within a trial.
* `Notes`: Comments.

The temperature at the endpoint (CTmax) is not in this sheet. It is calculated in the analysis from the time of the endpoint and the logger record of the trial.

### `CTMAX_larvae` (Experiment 2: dynamic assays, larvae)

Temperature at which each larva stopped responding, scored live during the trial. One row per larva (222 rows).

* `Date_egg_collection`: Date on which eggs were collected.
* `Date_experiment`: Date of the trial.
* `Ramping`: Target ramping rate (0.06, 0.25, 0.33 or 0.66 °C/min).
* `Life_stage`: `larvae` for all rows.
* `Observer`: Initials of the person who scored the endpoint.
* `Helper`: Initials of the person who assisted during the trial.
* `Time_start_experiment`: Clock time at which the ramp started.
* `Starting_temperature`: Water temperature at the start of the trial.
* `Time_CTmax`: Clock time at which the larva reached the endpoint.
* `CTmax`: Temperature recorded when the larva reached the endpoint.
* `Exclude`, `Notes`: See above.

### `LETHAL_TDT` (Experiment 3: static assays, lethal endpoint)

Survival of early embryos, late embryos and larvae after an exposure to a constant temperature for a fixed duration. One row per beaker (355 rows).

* `Date_egg_collection`: Date on which eggs were collected.
* `Date_experiment`: Date of the trial.
* `Life_stage`: Life stage at the time of the exposure.
* `Time_start_experiment`: Clock time at which the exposure started.
* `Order_sample_transfer`: Order in which the rows of beakers (A to E) were placed on the heating table.
* `Order_temp_gradient`: Direction of the temperature gradient across the ten columns of the heating table.
* `Sample`: Identity of the beaker: the row (letter) followed by the column of the heating table (1 to 10). Z1, Z2 and Z3 are procedural controls, which were handled like the other beakers but kept outside the heating table.
* `Temperature_assay`: Target temperature of the beaker (`NA` for procedural controls). The analysis uses the temperature measured by the logger of each column.
* `Duration_exposure_hours`: Duration of the heat exposure, in hours (0 for procedural controls).
* `N_total`: Number of animals placed in the beaker.
* `Mortality_day_X_morning`, `_afternoon`: Number of animals found dead at each check since the previous check. Day 1 is the day of the exposure.
* `Hatching_day_X_morning`, `_afternoon`: Number of embryos that hatched since the previous check.
* `N_malformed`: Number of animals with visible deformities at the end of monitoring.
* `N_unhatched`: Number of embryos that had not hatched at the end of monitoring.
* `Exclude`, `Notes`: See above.

### `SUBLETHAL_TDT_embryos` (Experiment 4: static assays, sublethal endpoint, late embryos)

Time at which each embryo stopped moving at a constant temperature. As in Experiment 2, embryos were filmed and the videos were scored in reverse. One row per embryo (593 rows).

* `Date_egg_collection`: Date on which eggs were collected.
* `Date_experiment`: Date of the trial.
* `Life_stage`: `old_embryos` for all rows.
* `Time_start_experiment`: Clock time at which the exposure and the video started.
* `Bath_temperature`: Temperature set on the heating bath.
* `Target_temperature`: Target temperature in the chamber holding the embryos (38.5 to 40.5 °C). The analysis uses the mean temperature measured by the logger during each trial.
* `Duration_video`: Total duration of the video.
* `Time_CTmax_in_reverse_video`: Time of the last movement of the embryo, measured from the start of the reversed video. The time to endpoint is `Duration_video` minus this value.
* `Egg_ID`: Number given to each egg within a trial.
* `Setup`: Experimental setup: `Bath` (a single heated bath, used in the earlier trials) or `Sump` (a sump supplied by a second bath regulated by a temperature controller, used in the later trials).
* `Exclude`, `Notes`: See above.

### `SUBLETHAL_TDT` (Experiment 4: static assays, sublethal endpoint, larvae)

Time at which each larva stopped responding at a constant temperature, scored live. One row per larva (234 rows).

* `Date_egg_collection`: Date on which eggs were collected.
* `Date_experiment`: Date of the trial.
* `Life_stage`: `larvae` for all rows.
* `Observer`: Initials of the person who scored the endpoint.
* `Helper`: Initials of the person who assisted during the trial.
* `Time_start_experiment`: Clock time at which the exposure started.
* `Bath_temperature`: Temperature set on the heating bath.
* `Target_temperature`: Target temperature in the chamber holding the larvae (39 to 40.5 °C).
* `Time_at_endpoint`: Clock time at which the larva reached the endpoint. The time to endpoint is this value minus `Time_start_experiment`.
* `Setup`: Experimental setup (`Bath` or `Sump`, as above).
* `Exclude`, `Notes`: See above. In three trials, the notes report that the logger read 0.1 °C above the reference thermometer. The analysis corrects the temperatures of these trials.

### `Temperature_data` (husbandry records)

Temperatures recorded daily in the fish facility. One row per day (78 rows, from 2025-09-22).

* `Date`: Date of the record.
* `Room_temperature`: Air temperature of the room.
* `Holding_tank_temp_low`, `Holding_tank_temp_high`: Lowest and highest water temperature of the holding tanks on that day.
* `Breeding_tank_temp_low_tecniplast`, `Breeding_tank_temp_high_tecniplast`: Lowest and highest water temperature of the Tecniplast breeding tanks.
* `Breeding_tank_temp_low_homemade`, `Breeding_tank_temp_high_homemade`: Lowest and highest water temperature of the homemade breeding tanks.
* `Number_breeding_tanks_tecniplast`, `Number_breeding_tanks_homemade`: Number of breeding tanks of each type used on that day.
* `Notes`: Empty.

## **pico_data/**

Each file is the export of one logger recording. All files have the same structure:

- The first column (no name) is the time of the reading, with its offset from UTC (e.g., `2025-10-01T11:14:11+02:00`). Readings were taken every second.
- Each other column is one temperature probe. Its name ends with `Ave. (C)`, and its values are in °C.

The name of a file gives the experiment, the life stage, the treatment and the date of the trial (year_month_day).

* `embryos_lethal_chronic_assay_<date>.csv`: Experiment 1. Probes are named `C1` to `C10` (one per column of the heating table).
* `embryos_CTmax_<rate>_ramping_<date>.csv`, `larvae_CTmax_<rate>_ramping_<date>.csv`, `larvae_and_embryos_CTmax_<rate>_ramping_<date>.csv`: Experiment 2. The rate is `very_slow` (0.06 °C/min), `slow` (0.25), `mid` (0.33) or `fast` (0.66). Probes are named `CTmax` and `CTmax second probe` for embryos, and `CTmax larvae` for larvae. Some files only have one probe.
* `lethal_TDT_<life stage>_<date>.csv`: Experiment 3. Probes are named `C1` to `C10` (one per column of the heating table).
* `embryos_sublethal_TDT_<temperature>_<date>.csv`, `larvae_sublethal_TDT_<temperature>_<date>.csv`, `larvae_and_embryos_sublethal_TDT_<temperature>_<date>.csv`: Experiment 4. The temperature is the target temperature, with an underscore as decimal separator (e.g., `39_5` is 39.5 °C). We used two probes for embryos (`CTmax` and `CTmax second probe`) and one for larvae (`CTmax larvae`).
* `cooling_bath_<date>.csv`: Water bath in which beakers were held outside the heating table in Experiment 3. Some files span several days. The probe is named `Cooling bath`.
* `row_<i>_<j>.csv`: Test of the uniformity of the heating table, run without animals. Each file records two columns of the table (e.g., `row_2_9` holds columns 2 and 9). Probes are named after the position of each beaker (e.g., `A2` is row A, column 2).

Files named `larvae_and_embryos` come from days on which both life stages were recorded with the same logger. One file ends with `_EXCLUDED` and is not used in the analysis.
