Camera survey products of 20261120_1125_M4.2_EEW1795173930 (eqcam 2026-12-02 22:45 UTC)

1 km NW of Commerce, CA (East Los Angeles)

index.html          the products for people: a map of the camera intensities and impacts, and the tables
eqcam_dat.xml       ShakeMap 4 station data: the camera intensity estimates as macroseismic observations (network
                    INTENSITY, intensity and intensity_stddev), one per 1 km cell: 0 cells from 0 cameras.
                    For a ShakeMap operator: copy it into the event's current/ folder (files ending in _dat.xml
                    are read as station data).
intensity.csv       every camera's intensity (6 cameras): the kind (estimate, upper bound, not constrained),
intensity.geojson   the value and standard deviation of an estimate, whether it went to ShakeMap and why not. Upper
                    bounds (3) are checks: ShakeMap's intensity at the camera should not exceed them by
                    much more than the standard deviations.
impacts.geojson     the cameras that saw damage, fire, smoke, landslides, ground failure, water or people responding,
                    or that went dark, froze or had no video (0 cameras): what, where, the severity (0-3) and
                    the confidence, for responders and impact products.

Caveats
- The findings are automated (a vision-language model on four frames per camera) and unverified: look at the
  tiles (survey map) before acting on them.
- An intensity comes only from visible effects, never from the camera's own vibration (its mount).
- The standard deviations are provisional (base 1 MMI, at least 0.6; a range adds its width; cameras in
  a cell are not averaged down), until the camera intensities are validated against ShakeMap and DYFI.
- Estimates with a confidence below 20 are left out of eqcam_dat.xml.
