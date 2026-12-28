Gaia DR4 microlensing events — GaiaDR4-ULENS-0059
Source ID: 5842035376687579904
Citation: Wyrzykowski et al. (2026) in prep.
Catalogue: Gaia DR4 microlensing events
Packaged: 2026-11-13T15:15:18+01:00

The event designation identifies this object in the Gaia DR4 microlensing catalogue.
Unofficial lens name: not assigned

PRODUCT INVENTORY
- epoch_photometry: available (98 rows); data/events/GaiaDR4-ULENS-0059/raw/epoch_photometry.csv
- epoch_astrometry: available (105 rows); data/events/GaiaDR4-ULENS-0059/raw/epoch_astrometry.xml
- epoch_bp_rp: available (98 rows); data/events/GaiaDR4-ULENS-0059/raw/epoch_bp_rp.xml
- mean_bp_rp: available (1 rows); data/events/GaiaDR4-ULENS-0059/raw/mean_bp_rp.xml
- epoch_photometry_ccd: available (98 rows); data/events/GaiaDR4-ULENS-0059/raw/epoch_photometry_ccd.xml
- epoch_images: available (105 rows); data/events/GaiaDR4-ULENS-0059/raw/epoch_images.xml
Missing cached products are not evidence that the archive has no data.

FILES
parameters.csv: complete single-event catalogue row, including all available
source, microlensing, posterior-mass, distance and kinematic quantities.
catalogue_model_parameters.ecsv: original joined source/model row after the
established astrometry supplement, preserving native units and metadata.
column_metadata.csv: catalogue field units and supplied descriptions.
raw/: original cached downloads, byte-for-byte, with original flags and arrays.
photometry_with_selection.csv: every photometry row, exact identifiers, original
flags, derived magnitude errors, model values and explicit display masks.
astrometry_transits_with_selection.csv: every original transit with selection
flags, counts, weighted data and model-minus-data residuals.
astrometry_ccds_with_selection.csv: every CCD slot with original supplied fields,
used_by_agis_al, finite-value averaging mask, and its parent transit's clip flag.
selection.svg: full-range photometry and astrometry; clipped astrometric transits
are red crosses. Amber crosses are retained photometric rows outside the old
plot window. No finite plotted observations are hidden by model-based limits.
diagnostic_original.png: original multi-panel figure (including epoch BP/RP).
mean_bp_rp.png / trajectory_2d.png: original figures when cached.
manifest.json: product row counts, release, selection statistics and checksums.

SELECTION / CLIPPING
The masks reproduce the existing viewer's choices, not internal CU7 fit cuts.
No photometric statistical clip or photometric-flag cut exists in that viewer.
g/bp/rp_statistically_clipped is therefore False. finite_for_plot records finite
time, magnitude and finite positive magnitude error. g_outside_legacy_display_window
marks retained G points outside the original model-defined display range.
Astrometry uses finite time, scan angle, AL centroid/error and AL/AC parallax
factors, even for CCDs not used by AGIS. The legacy weight is 1/error^2 for
positive errors, otherwise 1; such nonpositive errors are separately counted.
Data transit means are weighted; model CCD means are arithmetic.
Reject a transit once when |model_lens - AL - median residual| > 5s,
s = 1.4826 MAD (fallback: RMS about median). This uses residuals in mas, not
error-normalised residuals. Both astrometric panels use that same transit mask.
If no transits survive, the legacy finite-time/positive-error fallback is flagged.
No fit is rerun. CCD transit_five_sigma_clipped marks the parent transit, not
an independent CCD-level sigma clipping operation.
Astrometric clips: 1; photometric statistical clips: 0.

UNITS AND TIMES
Photometry and epoch BP/RP observation times: days from JD(TCB) 2455197.5.
Raw astrometry obs_time_tcb: nanoseconds from that epoch; barycentric correction
is supplied separately and left unchanged. Derived astrometry times use TCB
Julian year; photometry plot times use TCB decimal year, matching the old viewer.
Photometry fluxes/errors: electrons/s; magnitudes/errors: mag. Raw astrometry
centroids/errors: mas; scan angles: deg. Preserve raw VOTable unit metadata.
Epoch BP/RP arrays use pseudo-wavelength, not calibrated wavelength in nm.
Mean BP/RP VOTables contain the continuous BP and RP coefficients and their
uncertainties/correlations, not a sampled physical-wavelength spectrum.
Physical posteriors: mass in solar masses, D_L/D_S in kpc, proper motion in
mas/yr, heliocentric transverse speed in km/s. Quantiles are 16/50/84 percentiles.
mu_L is the magnitude of lens proper motion; relative/source components are
also included. Kinematic resampling did not have fit covariance matrices.
Mass-selected dark-lens classifications are candidates, not confirmations.
Import all *_id and sourceid fields as strings or exact 64-bit integers.

The complete-set download includes methods/selection_methods.py and METHODS.txt
with the model/selection conventions. README.txt and manifest.json accompany
each event; no network or authentication is needed to use the cached products.
