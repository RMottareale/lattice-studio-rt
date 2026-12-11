# Lattice Studio RT

**Lattice radiotherapy vertex placement and directional VPDR analysis.**

Lattice Studio RT places the largest possible number of high-dose spheres (vertices) in a face-centred cubic (FCC) lattice inside the gross tumour volume, exports them as a DICOM RTSTRUCT for treatment planning, and then measures the directional valley-to-peak dose ratio (VPDR) of the optimised plan.

- **Page 1 – Lattice** (`page1.html`): reads the planning CT and its RTSTRUCT, searches all orientations and positions of the FCC lattice inside the target while keeping the spheres away from the critical organs, shows the result in 2D and 3D, and exports the RTSTRUCT and a `lattice.json` file.
- **Page 2 – VPDR** (`page2.html`): reads the RTDOSE of the optimised plan with `lattice.json` (or with the RTSTRUCT exported from the planning system) and computes the VPDR for every pair of neighbouring spheres, grouped by direction. It works with any lattice geometry, not only with the FCC lattice of Page 1.

The user manual (`manual.pdf`, in the download) describes every step, the recommended parameters and the definitions.

> **Research use only – not a medical device.** Every result must be checked independently before clinical use.

## How to use

Lattice Studio RT is used offline. Download the zip from Zenodo (<https://doi.org/10.5281/zenodo.25048475>), unzip it anywhere on the computer and double-click `index.html`, `page1.html` or `page2.html`. No installation and no internet connection are needed. Keep all the files of the zip together: the *User manual* link of the pages opens `manual.pdf` from the same folder.

This repository holds the presentation page of <https://latticestudiort.org> and the project information; the program itself is in the zip on Zenodo.

Synthetic test data (CT, RTSTRUCT, RTDOSE and `lattice.json`, no patient data) are in `phantoms.zip`, in the download, with a README that gives the expected result of each phantom.

## Browsers

A recent desktop version of **Chrome** or **Edge** is recommended. The pages need JavaScript, Web Workers and WebGL (for the 3D views). A computer with 4 or more processor cores is recommended for large targets.

## Privacy

- Lattice Studio RT runs locally, on the user's computer, not on a server.
- The DICOM files stay where the user keeps them: the browser reads them only while the tool is in use, and nothing is uploaded or stored.
- The pages block all network requests while they run; no external resources are loaded.
- No cookies, no analytics and no tracking.
- No patient name, ID or date is shown on screen or written in the exported reports.

## How to cite

If you use Lattice Studio RT in your work, please cite the tool and the related article:

- Mottareale R. *Lattice Studio RT*, version v1.0.0 (2026). doi:[10.5281/zenodo.25048476](https://doi.org/10.5281/zenodo.25048476)
- Mottareale R., Serra M., Pezzulla D., et al. *Dosimetric feasibility of lattice radiotherapy for bulky tumors: a paired VMAT vs. helical tomotherapy comparison – the STRYKE trial.* Frontiers in Oncology 16 (2026) 1986573. doi:[10.3389/fonc.2026.1986573](https://doi.org/10.3389/fonc.2026.1986573)

Citation metadata are in `CITATION.cff`.

## License

Copyright 2026 Rocco Mottareale. Licensed under the [PolyForm Strict License 1.0.0](https://polyformproject.org/licenses/strict/1.0.0): see `LICENSE`. The licenses of the third-party libraries included in the pages are in `THIRD_PARTY_LICENSES.txt`, in the download.

## Feedback

Report problems and suggestions in the [Issues](https://github.com/RMottareale/lattice-studio-rt/issues) of this repository. **Never attach patient data or patient DICOM files**: use screenshots without identifying information, or the synthetic phantoms.

## Author

Rocco Mottareale (ORCID [0009-0003-0793-0470](https://orcid.org/0009-0003-0793-0470)) – <https://latticestudiort.org>
