# Input data for the hydropower production function granularity benchmark

This repository provides the input data used in the study comparing hydropower production function (HPF) formulations across 32 Brazilian hydropower plants. It contains plant characteristics and 320 operating scenarios, with 10 scenarios per plant.

## Plant data

| File | Contents |
| --- | --- |
| [`plants.csv`](inputs/data_dir/plants.csv) | Plant names and codes (indentifiation in `HIDR.dat` - HIDR.dat is the binary input file containing the master registry (cadastro) of physical and operational characteristics for all hydroelectric power plants in the system), generating unit groups and counts, maximum power and discharge, reservoir volume limits, and regulation type. |
| [`hidr.csv`](inputs/data_dir/hidr.csv) | Extract of  `HIDR.dat` records for the 32 benchmark plants. It includes reservoir characteristics, hydraulic losses, specific productivity, forebay and tailrace polynomial coefficients, and rated flow and power by unit group. |
| [`Pmin_Pmax.xlsx`](inputs/data_dir/Pmin_Pmax.xlsx) | Minimum and maximum power and unit counts by generating unit group, gathered from Brazil NSO (National Electric System Operator) open source data |
| [`hidros_vert_lim.xlsx`](inputs/data_dir/hidros_vert_lim.xlsx) | Long-term mean inflows. |

## Operating scenarios

The [scenario directory](inputs/scenario_db/) contains one subdirectory per plant, named as in the `plant` column of `plants.csv`. Each plant has scenarios `C017`, `C020`, `C023`, `C026`, `C029`, `C032`, `C035`, `C038`, `C041`, and `C044`.

Each scenario has a `.parquet` data file and a `.json` file with the same scenario ID. The JSON records the 48-stage demand and inflow series, scenario settings, and feasibility metadata. 