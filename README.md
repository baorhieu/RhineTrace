# RhineTrace

## Project Summary

RhineTrace simulates the spread of an accidental pollutant spill along the Lower Rhine between Köln (km 688) and Emmerich (km 852). Water level (W) and discharge (Q) data from six PEGELONLINE gauging stations are used to derive the river's flow velocity, depth, slope and dispersion coefficient. These parameters drive a 1D advection-diffusion model solved with the finite difference method and verified against the analytical solution. The model is then extended with lateral mixing (2D), a Monte Carlo uncertainty analysis and an inverse approach to locate an unknown spill source. Results are presented in Jupyter notebooks and later in an interactive Streamlit dashboard.

## Tasks

### Setup (done)
- [x] Create GitHub repository, folder structure and `.gitignore`
- [x] Set up virtual environment and install packages
- [x] Download W data for 6 stations (2018 to today)

### 01 Data
- [ ] Load and plot W for all stations
- [ ] Download Q data and plot it
- [ ] Clean data: find gaps, outliers and invalid values
- [ ] Compute daily means and save to `data/processed/`
- [ ] Plausibility check: Q increases from Köln to Emmerich
- [ ] Plot Q against W for one station and fit a rating curve
- [ ] Get station metadata: Rhine-km, gauge datum (PNP), MNQ / MQ / MHQ
- [ ] Calculate water surface slope S between neighbouring stations
- [ ] Measure river width B at each station (OpenStreetMap)
- [ ] Move data functions into `rhinetrace/data.py`

### 02 River Parameters
- [ ] Calculate depth h with the Manning equation
- [ ] Calculate velocity u, shear velocity u* and dispersion coefficient K (Fischer)
- [ ] Build parameter table for low, mean and high flow
- [ ] Compare K and travel times with literature (Rheinalarmmodell)

### 03 1D Model and Verification
- [ ] Implement 1D advection-diffusion solver (FDM)
- [ ] Compare with analytical solution
- [ ] Stability analysis (Courant, diffusion number, Péclet)
- [ ] Compare numerical schemes and numerical diffusion

### 04 Calibration
- [ ] Run model with real parameters for each flow scenario
- [ ] Calculate travel time and peak concentration at downstream stations

### 05 2D Mixing
- [ ] Implement depth-averaged 2D model
- [ ] Calculate mixing length for a side discharge
- [ ] Create animation of the pollutant plume

### 06 Monte Carlo
- [ ] Define probability distributions for u, K and spill mass
- [ ] Run Monte Carlo simulation and plot uncertainty bands
- [ ] Calculate probability of exceeding a concentration threshold
- [ ] Sensitivity analysis

### 07 Source Detection
- [ ] Generate synthetic measurements at downstream stations
- [ ] Estimate spill location, time and mass (inverse problem)

### 08 Dashboard and Finish
- [ ] Build Streamlit dashboard on top of the `rhinetrace` module
- [ ] Write README with project description and how to run it
- [ ] Clean up code and rerun all notebooks
