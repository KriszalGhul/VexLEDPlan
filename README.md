# VexLEDPlan

<p align="center">
  <img src="assets/images/vextek-logo.png" alt="VexTek" width="96">
</p>

<h1 align="center">VexLEDPlan</h1>
<p align="center">Plan LED walls, map signal and power routes, and prepare cabling and rigging details.</p>
<p align="center"><a href="https://kriszalghul.github.io/VexLEDPlan/"><strong>Open the live app →</strong></a> · Version 1.0</p>

## What it does

- Build a wall from compatible LED cabinet models and dimensions.
- Draw and assign signal and power routes across one or multiple walls.
- Review processor port use, power requirements, cable counts, racks, and rigging.
- Export a cabling plan as SVG or PNG, or download a filled English or Hungarian spreadsheet.
- Save and reopen project files in the browser.

## Run locally

Serve the repository root with any static file server. For example, with Python installed:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Repository layout

```text
.
├── .github/workflows/       GitHub Pages deployment
├── assets/
│   ├── css/                 App styles
│   ├── images/              Brand assets
│   └── js/                  App modules, loaded in index.html order
├── data/
│   ├── cabinet-catalog.xlsx Cabinet model source data
│   └── export-templates/    English and Hungarian sheet templates
├── index.html               App entry point
├── README.md
└── VERSION
```

The app stores projects in the current browser. Use **Save project** to download a portable project file.

## Deployment

Every push to `main` runs the workflow in `.github/workflows/pages.yml` and publishes the app to [GitHub Pages](https://kriszalghul.github.io/VexLEDPlan/).
