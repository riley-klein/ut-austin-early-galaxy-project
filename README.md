Identifying Extremely Metal-Poor Galaxies (EMPGs) in the Early Universe

Astrophysics research conducted as an REU Scholar at The University of Texas at Austin, analyzing James Webb Space Telescope (JWST) spectroscopic datasets to identify and characterize extremely metal-poor galaxies (EMPGs) across four astronomical fields.

Overview

Metallicity—the abundance of elements heavier than hydrogen and helium—is a key tracer of a galaxy's chemical evolution. Because early-universe galaxies formed from pristine gas, finding rare EMPGs provides direct insight into the earliest stages of galaxy formation.
Using custom Python pipelines and spectral energy distribution (SED) fitting, this project evaluates existing EMPG selection techniques. 11 candidate EMPGs across four galaxy fields have been identified thus far.

Methods & Pipeline

• Emission Line & Gaussian Fitting: Built custom Python algorithms to model JWST spectra, fit emission lines using Gaussian profiles, and derive physical properties.

• Direct Metallicity Measurements: Applied the direct (\(T_{e}\)) metallicity method using temperature- and electron-sensitive emission lines for robust abundance calculations.

• SED Fitting (BAGPIPES): Performed Bayesian spectral energy distribution fitting across four galaxy fields to estimate stellar masses and physical parameters.

Key Results & Presentation

• Identified 11 potential EMPG candidates across four fields and benchmarked the reliability of current selection diagnostics.

• Research Poster: View the full visual summary of methods and results in `poster.pdf`.

• Conference Presentation: Selected to present findings at the 249th Meeting of the American Astronomical Society (AAS) in January 2027 (manuscript in preparation).

Repository Structure

• Metallicity Analysis Scripts (4 files): Emission-line measurements and direct metallicity calculations for each of the four galaxy fields.

• BAGPIPES SED Fitting Scripts (4 files): Scripts for estimating galaxy stellar masses per field.

• Plotting Script (1 file): Generates final diagnostic plots and metallicity comparisons.
• Supporting Files: Transmission curve .txt files, spectral FITS files, and photometric .csv files.

Tech Stack

Python · BAGPIPES · NumPy · SciPy · Astropy · Matplotlib
