# Alpha-Gamma Coincidence Experiment

This repository contains the experimental reports, ROOT/C++ analysis codes, and plots from the **Alpha-Gamma Coincidence Experiment**, performed as part of the P445 Integrated Physics Open Lab (2026–2027 Odd Semester).

The experiment investigates two aspects of nuclear radiation using an $\(^{241}\mathrm{Am}\)$ radioactive source:

1. The energy loss and range of alpha particles travelling through air.
2. The time correlation between alpha particles and gamma photons emitted during the decay of \(^{241}\mathrm{Am}\), to estimate the lifetime of an excited nuclear state of \(^{237}\mathrm{Np}\).

---

## 1. Overview of the Experiment

### 1.1 Measurement of Alpha-Particle Range

Alpha particles are positively charged helium nuclei consisting of two protons and two neutrons. As they travel through a medium such as air, they lose kinetic energy through excitation and ionisation of atoms and molecules.

The energy loss depends on the distance travelled through the medium. By measuring the residual energy of alpha particles reaching a detector at different effective air distances, their range can be estimated.

In this experiment, an \(^{241}\mathrm{Am}\) source and a silicon surface-barrier detector were placed inside a vacuum chamber. Instead of changing the physical separation between the source and detector, the separation was kept fixed at 3 cm and the pressure inside the chamber was varied.

Changing the pressure changes the number of air molecules between the source and detector, and hence the effective distance travelled by the alpha particles.

The effective distance was calculated using the pressure and temperature of the chamber. The residual alpha-particle energy was then plotted against the effective distance. Extrapolating the linear fit to zero residual energy gives an estimate of the alpha-particle range.

### 1.2 Alpha-Gamma Coincidence and Nuclear Lifetime

The second part of the experiment investigates the nuclear decay of \(^{241}\mathrm{Am}\).

When \(^{241}\mathrm{Am}\) undergoes alpha decay, it can populate an excited state of the daughter nucleus \(^{237}\mathrm{Np}\). The excited nucleus subsequently de-excites by emitting a gamma photon. The 59.5 keV excited state of \(^{237}\mathrm{Np}\) has a reference half-life of approximately 67.2 ns.

The basic idea of alpha-gamma coincidence is to detect the alpha particle and the gamma photon associated with the same nuclear decay and measure the time difference between their detection signals.

A silicon surface-barrier detector was used to detect alpha particles, while a 2-inch × 2-inch NaI scintillation detector was used to detect gamma photons.

If the two signals are associated with the same decay sequence, their detection times contain information about the time spent by the daughter nucleus in its excited state.

For an exponentially decaying nuclear state, the number of surviving excited nuclei follows

\[
N(t)=N(0)e^{-t/\tau},
\]

where \(\tau\) is the mean lifetime.

The half-life is related to the mean lifetime by

\[
T_{1/2}=\tau\ln 2.
\]

Therefore, by selecting genuine alpha-gamma coincidence events and fitting their time-difference distribution with an exponential function, the lifetime and half-life of the excited nuclear state can be estimated.

---

## 2. Experimental Setup and Data Acquisition

### Alpha-Particle Range Measurement

The alpha-particle range measurement used:

- \(^{241}\mathrm{Am}\) radioactive source.
- Silicon surface-barrier detector.
- Vacuum chamber and vacuum pump.
- Vacuum gauge for pressure measurement.
- PHYWE preamplifier and MCA electronics.
- CSpark MCA software for pulse-height spectrum acquisition.

The pressure was varied while maintaining a fixed source-to-detector separation. Alpha-particle pulse-height spectra were recorded at different pressures to obtain the residual energy.

### Alpha-Gamma Coincidence Measurement

For the coincidence experiment, the setup consisted of:

- \(^{241}\mathrm{Am}\) radioactive source.
- Silicon surface-barrier alpha detector.
- NaI scintillation gamma detector.
- Detector preamplifier and signal-processing electronics.
- Red Pitaya FPGA-based data-acquisition system and oscilloscope-based signal acquisition.

The FPGA-based acquisition setup was investigated, but communication issues led to the use of a Teledyne LeCroy WaveSurfer oscilloscope for the coincidence measurements.

The alpha and gamma signals were recorded simultaneously. The recorded waveforms were subsequently processed to extract pulse heights and timing information.

---

## 3. Data Analysis

The analysis was performed using ROOT and C++ macros. It involved the following main steps.

### 3.1 Alpha-Particle Range Estimation

The residual energy of the alpha particles was determined from the pulse-height spectra recorded at different chamber pressures.

The effective air distance was calculated from the chamber pressure, temperature, and fixed source-to-detector separation.

A plot of residual energy against effective distance was constructed. A linear fit was extrapolated to zero residual energy to estimate the range of alpha particles in air at standard temperature and pressure.

### 3.2 Energy Calibration

The alpha and gamma detector signals were calibrated separately using their known reference energies:

- Alpha particles: 5.486 MeV.
- Gamma photons: 59.5 keV.

Gaussian fits to the pulse-height spectra were used to determine the peak positions and obtain the calibration relationships between signal amplitude and energy.

The calibration equations obtained were

\[
E_\alpha = 7.63 V_\alpha \quad \text{MeV},
\]

\[
E_\gamma = 20.05 V_\gamma \quad \text{keV},
\]

where \(V_\alpha\) and \(V_\gamma\) are the corresponding measured pulse heights in volts.

### 3.3 Event Selection and Alpha-Gamma Correlation

The recorded waveforms were processed to extract pulse heights and timing information.

Baseline RMS cuts were applied to reject events with excessive baseline noise. The alpha and gamma pulse-height information was then used to construct two-dimensional energy-correlation heatmaps.

These heatmaps helped identify the energy regions corresponding to the relevant alpha-gamma decay sequence and distinguish the desired correlated events from background and accidental coincidences.

### 3.4 Timing Analysis

The time difference between the gamma and alpha signals was calculated using three different timing methods:

- **Peak timing:** Uses the time at which the pulse reaches its maximum amplitude.
- **Trigger timing:** Uses the time at which the signal crosses a fixed voltage threshold.
- **Constant-fraction timing:** Determines the timing point using a fixed fraction of the pulse amplitude.

Different pulse amplitudes can produce different timing shifts when a fixed threshold is used. This effect is known as *time walk* and can affect the measured time difference.

To reduce this effect, the dependence of the measured time difference on alpha and gamma pulse heights was studied. Polynomial corrections were applied to account for the amplitude-dependent timing shifts.

### 3.5 Lifetime Estimation

After event selection and time-walk correction, the time-difference distributions were constructed for the different timing methods.

The exponential decay region of each distribution was fitted to estimate the mean lifetime \(\tau\). The half-life was then calculated using

\[
T_{1/2}=\tau\ln 2.
\]

The results from the different timing methods were compared to investigate the effect of timing techniques and corrections on the lifetime measurement.

---

## 4. Experimental Results

The main results obtained from the experiment are summarised below.

| Measurement | Result |
|---|---:|
| Range of alpha particles in air at STP | \(2.61 \pm 0.01\) cm |
| Alpha detector energy calibration | \(E_\alpha=7.63V_\alpha\) MeV |
| Gamma detector energy calibration | \(E_\gamma=20.05V_\gamma\) keV |
| Half-life using trigger timing | \(63 \pm 2\) ns |
| Half-life using constant-fraction timing | \(82 \pm 3\) ns |
| Reference half-life of the \(^{237}\mathrm{Np}\) excited state | \(67.2\) ns |

The trigger-timing result is closer to the reference half-life than the constant-fraction result.

The difference between the measured values and the reference value may arise from systematic uncertainties in the timing measurements and the limitations of the timing methods. The comparison highlights the importance of accurate timing extraction, time-walk correction, and further systematic uncertainty analysis in nuclear lifetime measurements.

---

## 5. Repository Structure

```text
Alpha-Gamma-Coincidence-Experiment/
│
├── Code/
│   ├── calibration_v2.C
│   ├── analyse_coincidence_v3.C
│   ├── correlation.C
│   └── lifetime_v3.C
│
├── Plots/
│   ├── Baseline RMS filter/
│   ├── Calibration/
│   ├── Correlation heatmap/
│   ├── Experimental Setup/
│   ├── Half-life estimation/
│   ├── Range estimation/
│   └── Timewalk correction/
│
└── Reports/
```

### `Code/`

Contains ROOT/C++ macros used for the experimental data analysis.

| File | Description |
|---|---|
| `calibration_v2.C` | Performs pulse-height analysis and energy calibration of alpha and gamma signals. |
| `analyse_coincidence_v3.C` | Processes recorded waveforms, extracts pulse heights and timing information, and performs initial event selection. |
| `correlation.C` | Generates alpha-gamma energy-correlation heatmaps and selects correlated events. |
| `lifetime_v3.C` | Performs time-walk correction, constructs time-difference distributions, and estimates nuclear lifetimes using exponential fits. |

### `Plots/`

Contains plots and figures generated during the experiment, organised into folders:

- **`Baseline RMS filter/`** – Alpha and gamma baseline RMS distributions.
- **`Calibration/`** – Alpha and gamma pulse-height spectra used for energy calibration.
- **`Correlation heatmap/`** – Linear and logarithmic alpha-gamma energy-correlation heatmaps.
- **`Experimental Setup/`** – Photographs of the experimental arrangement, oscilloscope, and FPGA.
- **`Half-life estimation/`** – Time-difference distributions and exponential fits for the timing methods.
- **`Range estimation/`** – Plot used to determine the alpha-particle range.
- **`Timewalk correction/`** – Time-walk illustration and timing-correction plots for peak, trigger, and constant-fraction methods.

### `Reports/`

Contains the main project report, supplementary material, and progress reports documenting the experimental work, methodology, analysis, and results.

---

## 6. Running the Analysis

The analysis macros are written in C++ and use the ROOT data-analysis framework.

**Requirements:**
- ROOT installation with C++ support.
- Recorded waveform CSV files.
- Intermediate CSV files required by the analysis macros.

The macros can be executed from a terminal using ROOT. For example:

```bash
root -l -b -q 'calibration_v2.C+'
```

The input and output paths are defined in the macros and should be updated according to the local data directory structure before execution.

The analysis generally follows this sequence:

1. Perform alpha and gamma energy calibration.
2. Process the recorded coincidence waveforms.
3. Apply event-selection cuts and construct energy-correlation heatmaps.
4. Extract time differences using the different timing methods.
5. Apply time-walk correction.
6. Fit the corrected time-difference distributions to estimate the nuclear half-life.

The required input data files must be available at the paths specified in the respective macros.

---

## 7. References

1. M. Vretenar, N. Erceg, and M. Karuza, “Energy-resolved coincidence counting using an FPGA for nuclear lifetime experiments,” *American Journal of Physics*, **87**, 997 (2019). [https://doi.org/10.1119/1.5122744](https://doi.org/10.1119/1.5122744).

2. W. R. Leo, *Techniques for Nuclear and Particle Physics Experiments: A How-to Approach*, 2nd revised ed., Springer-Verlag, 1994.

---

## Acknowledgements

We acknowledge the support and guidance received during the P445 Integrated Physics Open Lab and the contributions of everyone who assisted with the experimental setup, data acquisition, and analysis.
