# Lightcurve Correction


## Ensemble Fit Corrections

An initial, coarse correction lightcurve will be produced and provided alongside each lightcurve extracted from the raw photometry. The ensemble correction method used is detailed [here](https://tasoc.dk/download_conference.php?file=TASC4/posters/P53.pdf) 

The resulting ensemble fit curve for each target will also be provided for reference. The lightcurve correction code is available on [github](https://github.com/tasoc/LightcurveCorrections)

An overview of the ensemble fitting is illustrated in the flowchart on the TASOC wiki page. Results of initial testing on simulated data are available at the TASOC wiki page.

## Area and CCD Cotrending Basis Vectors
In keeping with the Kepler lightcurve correction methods, CBVs will be provided for each CCD after the raw photometry targets have been processed. Additional area-defined CBVs will be provided for each CCD to reduce unintended fitting biases across the larger detector and attempt to capture localized focus effects.

## Classification-Driven and "Final" Corrections
Additional lightcurve corrections and data products may be provided based on working group feedback and requirements for automatic stellar classification.
