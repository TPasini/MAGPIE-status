# MAGPIE – status

*Last update: 2026-12-14 09:30 CET (lofar10 session).*

- **MAGPIE LP (SCI-20261101-TP-01):** all 31 blocks (16 L + 15 UHF) submitted in the OPT. First block observed: MAGPIE_L_01 (2026-12-14), raw download running on lofar10 since 2026-12-16. 267 groups, all "Not observed".
- **Survey domain:** 280 groups = 267 MAGPIE + 13 pilot.
  - J103007.9-35 and J134905.3-30 are excluded from the sample (PI, 2026-11-29). The 2024 OPT pointed them at Dec +35°19′ and +30°17′; the raw MS phase centres confirm this. There are no data on these groups.
  - J092007.9+33 is processed but excluded from the statistics (Dec +33.8°).
  - Reference list on lofar10: `MAGPIE/config/sample_exclusions.csv`.
- **Pilot (SCI-20241101-TP-01):** re-processing from raw visibilities with MEPI has started.
  - 5/6 blocks downloaded to lofar10 as raw MSs (mvftoms, no applycal) and checked: 4 correlations, 4096 channels, no calibration applied. The median |phase| on the bandpass calibrator is 90–96°; calibrated data would give < 1°.
  - First MEPI pass (crosscal + splittgt) done on all 5 blocks (rc=0). Polcal QA: leakage good (fraction within 0.1–0.6%); EVPA rotated by the unmodelled ionospheric RM of the polcal scan, and UHF_RA10 Xf had a 180° jump above 0.87 GHz (MEPI xyamb wrap bug).
  - Fix tested on UHF_RA10 (re-run from pol_cal, 2026-11-30): polcal RM fitted = −0.77 rad/m², residual after the 2nd pass 0.00 ± 0.04; Xf continuous; polcal EVPA = model + iono within ±2° (median −0.6°), fraction within 0.2%, V/I < 0.03%. UHF_RA10 calibrated.
  - L_RA04, L_RA15, UHF_RA04, UHF_RA15 re-run from pol_cal in fit mode (2026-11-30, rc=0). Fitted polcal RM: −0.96, −3.09, −0.78, −3.10 rad/m²; residual after the 2nd pass ≤ 0.02. Polcal EVPA = model + iono: median −2.6° (L_RA04, 3C138, constant offset), −0.8°, −0.9°, −1.0°; max 5° (UHF_RA15 at 0.59 GHz). Fraction within 0.6%, V/I < 0.05%. **All 5 pilot blocks calibrated.** Old per-target MS copies deleted after QA.
  - UHF_RA15 re-run (2026-12-01) with Xf outlier handling (MEPI 88cd0f9): the RFI-corrupted Xf chunks at 0.626–0.666 GHz are replaced by interpolation from the neighbouring channels (not flagged, so the target data are kept). Xf smooth over the band; polcal EVPA median −1.0°, max 5.4° (0.59 GHz); target flags unchanged (12–25% at 621–671 MHz).
  - UHF_RA15 and RA10 use 3C286, and RA04 uses 3C138 (J0521+1638). In both cases MEPI picks the polcal by name.
  - L_RA10 (1743882499): restage job 43954 still pending. Download and MEPI start as soon as the link is available.
- **MEPI** (revoltek/mepi, branch `magpie`, HEAD `156bd2f`; container `tpasini/mepi:20261214`):
  - several gaincals per block;
  - 3C286/3C138 polcal models from Perley et al. 2026;
  - a polcal that is also a gaincal keeps its setjy model;
  - `exclude_targets`;
  - automatic refant: central, least-flagged antenna;
  - xyamb: X-Y phase 180° ambiguity resolved by continuity in frequency, anchored to the polcal model;
  - `polcal_iono_rm = 'fit'` (default in the MAGPIE template): the polcal ionospheric RM is measured on the data and put in the polcal model (two-pass Xf).
  - xyamb: Xf channels more than 20° off their neighbours (RFI) are replaced by interpolation.
  - WSClean 3.8 bug: imaging or predicting one field with `-reorder` sets MODEL_DATA = 0 in all other fields, so the secondary solves on all phase cals but the last one failed silently (0 solutions). Fix (3d7e0b8): image with `-no-update-model-required`, then a separate `wsclean -predict -no-reorder` per field. Validated on UHF_RA10 (2026-12-13): all solves good, no duplicate rows, tables equal to the pilot within ~1e-4 / 0.06°, targets equal within 0.02% on common unflagged data; secondary step 5.8 h.
  - Upstream `main` (8b0910f) merged into `magpie` (2026-12-13): S3/S4 bands, '/' in target names, `iono_rm_target` (off), polcal image check (adapted to the magpie polcal models, also 3C138). Kept the magpie polcal model and `polcal_iono_rm`; dropped upstream per-scan spinifex RM in the polcal model.
  - Polcal image check: UHF 3C286 Stokes I peak 4–9% below the model above 0.75 GHz (L band 3C138 within 1.6%): to check (flux scale vs resolved/decorrelated calibrator).
  - Changes stay on `magpie` for now; the merge into `main` will be discussed later with fdg.

## Open items
- Pilot L_RA10: download and calibrate once the restage completes.
- Pilot images (lofar10): make the `overlay` PNG (radio on DESI Legacy Survey optical) for each of the 14 other pilot groups as soon as their MEPI images are ready, and upload it to the group's Notion page under "## Images" (see protocol, section Figures). Also upload the 4 PNGs already in `figures/` for NGC 3411 and NGC 5903.
- spinifex predicts polcal RMs 1–1.4 rad/m² larger (in absolute value) than measured on the data: to check with another IONEX product / RMextract (matters for absolute target EVPAs / RM, not for Xf).
- facetselfcal: pinned to 23.1.0 in the new MEPI container `mepi.simg` (since 2026-12-01; first real run still to check).
- MEPI merge `magpie` → `main`: postponed (Thomas + fdg, later). Tell fdg/Henrik about the WSClean 3.8 `-reorder` bug (it affects `main`). Already fixed upstream in WSClean master (MR !1098, commit 72284030, 2026-12-10), not yet in a release; only v3.8 is affected (bug introduced after v3.7). Since 2026-12-14 the container `tpasini/mepi:20261214` (= `latest`) has WSClean v3.8 + this fix, so MEPI `main` built from `latest` is no longer affected.
- UHF Stokes I deficit of 3C286 (4–9%) in the polcal image check: investigate.
- First LP block with J1939-6342 as bandpass/flux cal (never used in the pilot): check by hand.
