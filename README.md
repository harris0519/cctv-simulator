# CCTV system simulator

A single-page planner for CCTV systems built on a catalog of Hikvision recorders and cameras.

Pick an NVR or Turbo HD DVR, add cameras, hard drives and switches, and choose the wiring
(RG59 coax with BNC, UTP with video baluns, or Cat5e/Cat6 with RJ45 and PoE). The page shows:

- recording retention in days, and how many drives of each size reach a target
- design checks against each device's limits (channels, bandwidth, drive bays, PoE budget, cable distance, 12 V drop)
- a wiring diagram
- a materials summary that can be copied into Excel

## Run it

Open `index.html` in a browser. There is no build step and no dependencies; fonts load from Google Fonts.

It is hosted on GitHub Pages: every push to `main` runs `.github/workflows/deploy.yml`, which publishes `index.html`.
In the repository settings, Pages must have GitHub Actions as its source.

## Data

Recorder and camera specs were read from hikvision.com product pages in December 2026.
Bitrates follow Hikvision's recommended bit rate table. Switch, monitor and accessory specs come from the
same site; hard drives and most connectors are generic. Confirm the datasheet of the exact model before buying.

The catalog lives in the `CAT` object near the top of the script in `index.html`.
