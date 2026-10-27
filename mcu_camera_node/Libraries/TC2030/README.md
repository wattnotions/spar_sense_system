# Tag-Connect TC2030 Altium footprint

`TC2030.PcbLib` is the Altium PCB library supplied in Tag-Connect's official
footprint archive. It contains both footprints:

- `TC2030-IDC` — legged footprint; use this for the project's
  `TC2030-CTX-STDC14` cable.
- `TC2030-IDC-NL` — smaller no-legs footprint; this requires the
  `TC2030-CTX-NL-STDC14` cable (or a no-legs cable used against the larger
  legged footprint).

## SWD pin mapping

| Pin | Signal |
| --- | --- |
| 1 | VREF / target VCC |
| 2 | SWDIO |
| 3 | nRESET |
| 4 | SWCLK |
| 5 | GND |
| 6 | SWO |

## Fabrication checks

Before fabrication, compare the footprint with Tag-Connect's current
`TC2030-IDC-FP` Rev B drawing. The six contact pads must have **no paste-mask
opening**. The nominal finished dimensions are:

- contact pads: 0.787 mm diameter;
- alignment holes: 0.991 mm diameter, non-plated;
- leg latch holes: 2.375 mm diameter, non-plated.

Source: <https://www.tag-connect.com/info/footprint-downloads>

The vendor distributes these community-supplied CAD files as-is and requires
users to verify hole sizes, pin numbering, dimensions, and paste-mask setup.
