# DRM Measurements on SIM Beamline at PSI using XPEEM

## Introduction

As a capstone project in the fifth semester of their Bachelor's degree in Materials Science at ETH Zurich, Moritz Montenbruck, Samuel Sottrovisch and Tim Elsener visited Dr. Armin Kleibert's SIM beamline at PSI in Villigen, Switzerland in September 2026. Joanna Olszówka and Federico Loi (J. Heyrovský Institute of Physical Chemistry, Prague) prepared the samples and performed the measurements.

Nanocatalysts were studied using soft X-ray photo electron emission microscopy (XPEEM), by which the total electron yield from the incident monochromatic soft X-ray beam was measured. This resulted in datacubes (x, y, energy axis) which were further analysed by the three authors. Ni nanoparticles out of suspension were deposited on a silica and silicon substrate coated with a 1 nm thick alumina layer. Half of the sample was covered with small ruthenium clusters.

## Preprocessing

Datacubes recorded at the beamline were sample drift-corrected using Fiji's built-in SIFT drift using default parameters, followed by intensity normalization along the energy axis using the beam Keithley current. Since spectra background was in many cases non-linear, a fifth degree polynomial was fitted through each spectrum of the datacube, excluding the energy ranges of $L_{23}$ (Ni) and $M_{23}$ (Ru) peaks to prevent overfitting. This fit was considered as background and subtracted from experimental data; non-physical negative values in non-peak regions were intentionally preserved since they do not affect least squares error minima assuming background-corrected reference spectra in LCF and integrate to zero in the WLR analysis. Systematic global energy shift caused by the beamline itself were corrected. Sub-eV shift gradients across the image (due to dispersive gratings used in the monochromator) known to be linear in position were accounted for: A two-dimensional linear function was fitted through L3 and M3 peak energies in high-SNR regions, then the energy axis was shifted per pixel based on the difference to a centred particle (Ni) / spot (Ru). Since these sub-eV shifts are significantly lower than the energy difference between L2 and L3 peaks (M2 and M3 respectively) and negative values were preserved, this only affects the LCF analysis.

This github repository contains the following files, which were all developed to perform preprocessing and LCF &  WLR analysis:
- `WLR-pixel-new-moritz.py` computes the WLR maps
- single pixel LCF used for showing how the LCF algorithm works
- `pixelLCF_litSpectra.py` uses the literature spectra in the `activeRefs (joanna)` folder to compute the LCF maps
- videos of maps over reaction conditions
(list not exhaustive)

## Reference Spectra

- LCF used Ni, NiO, Ni(OH)2, Ru, and RuO reference spectra. These can be found in the `activeRefs (joanna)` folder. These were kindly provided by Joanna Olszówka and Federico Loi, and were considered to be the exactest reference spectra. These were used in the final analysis, and are underlying the images listed below.
- `additional reference literature spectra` contains:
  - `corrected_lit_spectra`
  - `ni_ctm4xas_spectra` which were calculated using CTM4XAS software (see https://anorg.chem.uu.nl/CTM4XAS/software.html)
  - Further reference spectra.



## Results
The resulting images can be found in the following folders:
- `LCF_results_L3_energy-shift_correction` contains all LCF Ni maps
- `LCF_results_M3_energy-shift_correction` contains all LCF Ru maps
- `LCF_video_spot4_temp_steps` contains several LCF map snapshots used in the final presentation
- `WLR_results` contains all Ni WLR maps, and most Ru WLR maps


For further information, contact the authors.