# Conducted EMI Filter Design for a Buck Converter

This repository documents a course final project for **ESE 559: EMI in Power Electronics**. The project models conducted EMI in a buck converter and designs an EMI filter to reduce common-mode (CM) and differential-mode (DM) noise below a MIL-STD-461 conducted-emissions limit.

## Project Summary

The converter was simulated in LTspice at two switching frequencies: **50 kHz** and **200 kHz**. CM and DM noise spectra were extracted from transient simulation data, converted to dBµV, and compared against the MIL-STD-461 limit.

The design flow was:

1. Simulate the original unfiltered converter.
2. Extract CM and DM noise spectra using FFT post-processing.
3. Design an ideal EMI filter using CM and DM attenuation requirements.
4. Verify the ideal filter using both 50 Ω insertion-gain analysis and full in-circuit FFT simulation.
5. Add practical parasitics such as choke equivalent parallel capacitance (EPC) and capacitor equivalent series inductance (ESL).
6. Redesign the filter with low-frequency and high-frequency stages to recover high-frequency attenuation.

## Key Results

The original converter exceeded the conducted EMI limit in all tested cases. The worst observed margins were approximately:

| Case | Worst Margin | Frequency |
|---|---:|---:|
| 50 kHz CM | +20.26 dB | 450 kHz |
| 50 kHz DM | +13.55 dB | 19.58 MHz |
| 200 kHz CM | +31.51 dB | 1.00 MHz |
| 200 kHz DM | +28.34 dB | 19.43 MHz |

The ideal filter passed the limit in the full converter simulation. After non-ideal parasitics were added, high-frequency attenuation degraded, so the filter was redesigned using separate low-frequency and high-frequency stages. The final non-ideal redesign passed the limit for all four tested cases, with the tightest CM margins around **-3 dB to -4 dB**.

## Repository Structure

```text
.
├── ltspice/              # LTspice schematics and symbols
│   ├── lib/              # Device/model libraries
│   └── symbols/          # Custom LTspice symbols
├── notebooks/            # FFT plotting and post-processing notebook
├── report/               # Final technical report and report images
│   └── images/
└── data/                 # Notes about excluded raw FFT data
```

## Main Files

- `report/ESE559_EMI_Final_Project_Report.pdf` — final project report.
- `ltspice/Buck_converter.asc` — original buck converter model.
- `ltspice/Buck_converter_f.asc` — filtered converter model.
- `ltspice/Buck_converter_fcp.asc` — filtered converter with parasitic capacitance effects.
- `ltspice/EMI_filter.asc` — EMI filter insertion-gain model.
- `notebooks/plot.ipynb` — Python/Jupyter post-processing for FFT plots and MIL-STD-461 overlays.

## Notes on Reproducibility

The original raw FFT text exports were large generated files, so they are not included in this cleaned GitHub package. To fully reproduce every plot, place the LTspice export text files locally under `data/FFT/`, or track them with Git LFS.

## Academic Integrity Note

This repository contains my own implementation, simulation files, analysis, and final report. It does not include the original assignment handout or instructor-provided course materials.
