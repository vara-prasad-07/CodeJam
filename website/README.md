# CodeJam Website

The product website for **CodeJam Workspace**, a VS Code extension for team chat, shared code, and project decisions. Built with React and Vite, it includes real screenshots, demo videos, installation instructions, and Marketplace activity charts in a responsive layout.

For extension setup and backend configuration, see the [main project README](../README.md).

## Requirements

- Node.js 22.22.2+ (22.x), 24.15.0+ (24.x), or 26+, plus npm. These versions satisfy the locked development dependencies.
- Python 3.9 or later for the optional Marketplace data scripts. Running the website does not require Python or extension backend credentials.

## Run Locally

From the repository root:

```powershell
cd website
npm ci
npm run dev
```

Open <http://127.0.0.1:5173>. The development server updates as you edit source files. `npm ci` installs the dependency versions recorded in `package-lock.json`.

## Available Commands

Run these commands from `website/`:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server at `http://127.0.0.1:5173`. |
| `npm run build` | Create the production website in `dist/`. |
| `npm run preview` | Serve an existing production build at `http://127.0.0.1:4173`. |
| `npm test` | Run the Vitest suite once using jsdom. |
| `npm run metrics` | Refresh the public Marketplace install-count snapshot using Python and an internet connection. |

Both servers use strict ports. If a port is occupied, stop the other process or pass a different port, such as `npm run dev -- --port 5174`.

## Project Structure

```text
website/
  src/
    App.jsx             Page sections and interactive components
    App.test.jsx        Data, asset, and interaction checks
    content.js          Product copy, links, FAQs, screenshots, and media definitions
    styles.css          Layout, typography, and responsive styles
    metrics.js          Metrics normalization and chart geometry
    OfficeArt.jsx       Hero artwork renderer
    heroPreset.js       Hero artwork settings
    main.jsx            React entry point
  public/
    assets/             Images, logos, fonts, and font licenses
    videos/             Product demo and installation recordings
    data/               Publisher workbook and metrics snapshot
  import_metrics.py     Import daily metrics from a publisher workbook
  refresh_metrics.py    Refresh the public listing install count
  vite.config.js        Development, preview, and test configuration
```

## Update Content and Media

Edit `src/content.js` to update product tabs, external links, FAQs, the six use-case cards, and video definitions. Page sections and NexConn service details are in `src/App.jsx`; visual styling is in `src/styles.css`.

| Media | Video File | Poster Image | Where It Appears |
| --- | --- | --- | --- |
| Product demo | `public/videos/demo.mp4` | `public/assets/demo-poster.jpg` | Demo section and **Watch the demo** buttons |
| Installation guide | `public/videos/how-to-install.mp4` | `public/assets/install-poster.jpg` | Installation section |

Replace existing files to keep their URLs, or update the paths in `src/content.js` when renaming them. Files in `public/` are served from the site root: `public/videos/demo.mp4` is referenced as `/videos/demo.mp4`.

Keep screenshot descriptions and video metadata in sync with replacement assets. The use-case carousel describes workflows rather than customer testimonials.

## Update Marketplace Metrics

The website fetches `public/data/marketplace.json` as a static snapshot. It contains two separate sources:

- **Publisher report:** `public/data/CodeJam.codejam-workspace-report.xlsx` covers November 19-22, 2026 (UTC), with 15 page views and 5 installs from VS Code. The chart supports cumulative installs within that period, daily installs, and daily page views.
- **Public listing:** `installs` and `asOf` record a dated Marketplace total, independently of the daily report.

### Import a Publisher Report

Replace the workbook at its existing path, then run:

```powershell
python import_metrics.py
```

Alternatively, supply another workbook path:

```powershell
python import_metrics.py "path/to/report.xlsx"
```

The importer expects `Date(UTC)`, `Page Views`, and `Install from VSCode` columns on the first worksheet, with ISO-formatted dates. It checks for nonnegative counts and unique dates, updates the daily data, cumulative history, and report summary in `marketplace.json`, and leaves the workbook unchanged. An alternate workbook is not copied into `public/data/`; place it there if it should ship with the site.

When the reporting period changes, also update the source label in `src/App.jsx` and report expectations in `src/App.test.jsx`.

### Refresh the Public Listing Total

```powershell
npm run metrics
```

This updates `installs` and `asOf` from the listing URL in `marketplace.json` and preserves the daily report. If the listing count cannot be found, the script exits without overwriting the snapshot. On systems without the `Asia/Kolkata` time zone database, install it with `python -m pip install tzdata` before running the refresh.

Review data changes before committing and rebuild after updating data or assets. Neither script creates a live analytics connection.

## Validate and Build

```powershell
npm test
npm run build
npm run preview
```

Tests cover report values, metric validation, asset paths, keyboard tabs, service selection, media dialogs, focus restoration, clipboard actions, mobile navigation, and the six use-case cards. They run in jsdom; also review the preview in a browser at desktop and mobile widths, including video playback and keyboard navigation.

The production output is `dist/`. Building and previewing do not publish the site. Asset and data URLs currently assume hosting at the domain root; review those paths before hosting under a subdirectory.

## Asset Credits

Screenshots and recordings come from the CodeJam project. NexConn uses its official wordmark; provider latency and availability figures link to NexConn and are distinguished from CodeJam benchmarks. Manrope and Instrument Serif are served locally with their included SIL Open Font License files in `public/assets/`.
