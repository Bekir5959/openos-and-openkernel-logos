# OpenOS and OpenKernel logos

The official logos of OpenOS, the operating system, and OpenKernel, its
kernel.

![The OpenOS logo, the OpenKernel logo, the two wordmarks and the three lockups](docs/overview.png)

What the logos mean: [`MEANING.md`](MEANING.md).

- **Copyright:** © 2026 Bekir (https://github.com/Bekir5959).
- **Licence:** every file in this repository, except `LICENSE` (the text of
  the licence itself), is licensed under the Creative Commons
  Attribution-NonCommercial-ShareAlike 4.0 International licence
  (CC BY-NC-SA 4.0). The full text is in [`LICENSE`](LICENSE).
- **Trademarks:** the names and logos are trademarks of Bekir. Their use is
  governed by [`TRADEMARKS.md`](TRADEMARKS.md). The licence does not grant
  trademark rights.
- **Commercial use** needs written permission (see
  [`TRADEMARKS.md`](TRADEMARKS.md), section 9), except for the uses that
  section 3 of the policy allows.

## Files

| Path | What it is |
| --- | --- |
| `logos/openos/openos-mark.svg` | OpenOS logo: a single-line figure whose head is the OpenKernel logo. For 40 px tall and above. |
| `logos/openos/openos-mark-small.svg` | OpenOS logo for 16 to 40 px: heavier line, solid head. |
| `logos/openos/openos-wordmark.svg` | The name "ʘpenOS", the O drawn as the OpenKernel logo. |
| `logos/openos/openos-lockup.svg` | Logo and name together. |
| `logos/openos/openos-lockup-nazar-o.svg` | Logo and name, the O of the name drawn as the OpenKernel logo. |
| `logos/openkernel/openkernel-mark.svg` | OpenKernel logo: the nazar, a tilted ring with an off-centre dot. |
| `logos/openkernel/openkernel-wordmark.svg` | The name "ʘpenKernel". |
| `logos/openkernel/openkernel-lockup.svg` | Logo and name together. |
| `logos/openkernel/openkernel-favicon.svg` | OpenKernel logo for browser tabs. |
| `docs/overview.png` | All the logos on one sheet, as shown above. |
| `web/` | Website icons for OpenOS: `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `site.webmanifest` and `head-snippet.html`, the lines to paste into a page's `<head>`. |

Files without a suffix are drawn in ink for light backgrounds. Files ending
in `-light` are drawn in paper colour for dark backgrounds. `favicon.svg`
switches between the two by itself.

## Using the logos

### Colours

| Name | Value | Use |
| --- | --- | --- |
| Ink | `#1B2559` | The logos on light backgrounds |
| Paper | `#F3F1EA` | The logos on dark backgrounds |
| Night | `#141A33` | Dark background |

Use only these colours for the logos.

### Clear space and size

- Leave empty space on every side of a logo:
  - OpenOS logo and lockups: at least the height of the figure's head
    (5u, about one fifth of the figure's height);
  - wordmarks: at least the height of the nazar O;
  - OpenKernel logo alone: at least half its height.
- Minimum sizes: `openos-mark.svg` 40 px tall, `openos-mark-small.svg`
  16 px tall (use it between 16 and 40 px), wordmarks 14 px cap height.

### Do not

- stretch, squash, rotate or crop a logo;
- change its line, its proportions or its colours;
- add shadows, outlines, gradients or other effects;
- set the names in another typeface or redraw them;
- put a logo on a background where it is hard to see.

### Construction

The unit u is the width of the line.

- The OpenOS figure is 24u tall and 21u wide. The arm starts at half the
  height, and the line crosses itself one fifth of the height from the top.
- The loop of the raised hand has an inner gap of 1u. The head sits 1u from
  the arm and 1u from the body, and its top is level with the top of the
  loop.
- The head is the OpenKernel logo: an ellipse tilted by −28°, with a ring
  1u thick on average and a dot set off the centre.
- In a lockup the letters' stems are as thick as the figure's line, and the
  middle of the capitals sits on the line where the arm starts.

## Credit

When you use a logo, changed or not, credit it like this:

> OpenOS logo by Bekir (https://github.com/Bekir5959/openos-and-openkernel-logos),
> licensed under CC BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/)

Name the logo you used, and add "changed" if you changed it.
[`TRADEMARKS.md`](TRADEMARKS.md), section 2, says where the credit can go.

## The logos inside OpenOS and OpenKernel

OpenOS and OpenKernel carry these logos in their programs. Their source
repository allows this with an additional permission under section 7 of the
GNU General Public License, in its file `LOGO-EXCEPTION.md`. Inside the
programs the logos keep the licence and the rules described here.

## Typeface

The letters of the names are drawn from Instrument Sans, by the Instrument
Sans Project Authors (https://github.com/Instrument/instrument-sans), which
is licensed under the SIL Open Font License 1.1. They are part of the
artwork and are not the font software; no font is distributed here.

## Changes and questions

Only Bekir changes the logo files. Pull requests that change them are not
accepted. For questions and permission requests, open an issue in this
repository or write to Bekir on Discord (bekir.00).
