# Changelog

## v1.0.0 – 2026-12-10

First public release.

- **Page 1 – Lattice:** FCC lattice of spheres inside the target (search over all orientations and positions, safety margins from the target edge and from critical organs, selection by number of spheres and then by OVH or Hausdorff distance), 2D and 3D review with quality check, export of the DICOM RTSTRUCT and `lattice.json`.
- **Page 2 – VPDR:** directional valley-to-peak dose ratio from the plan RTDOSE for every pair of neighbouring spheres, grouped by direction, with charts, dose profiles, 3D view with optional CT anatomy, and CSV/JSON reports.
- Default parameters of Page 1: D = 15 mm, d_cc = 42 mm, m_in = 5 mm, d_OAR = R.
- User manual (`manual.pdf`) and synthetic test phantoms (`phantoms.zip`).
