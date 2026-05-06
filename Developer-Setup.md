# Developer Setup

This page explains how to set up a local development environment for the OS Power BI Map Visual.

## Prerequisites

- **Node.js** — Install the current LTS release from [nodejs.org](https://nodejs.org/).
- **pbiviz CLI** — The Power BI custom visual command-line tool. This is installed as a dev dependency via `npm install` (see below), so no separate global installation is required.
- **Power BI Developer Mode** — You must enable Developer mode in Power BI to load a locally-running custom visual into a report. Follow the [Microsoft environment setup guide](https://learn.microsoft.com/en-us/power-bi/developer/visuals/environment-setup) for full instructions, including generating and trusting a local SSL certificate.
- A Power BI account and a report to test the visual in (Power BI Desktop or Power BI Service).
- An **OS Maps API key** from the [OS Data Hub](https://osdatahub.os.uk/) — required to display the basemap.

## Running a local development build

1. Clone the repository:

   ```bash
   git clone https://github.com/OrdnanceSurvey/os-powerbi-map.git
   cd os-powerbi-map
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the local development server:

   ```bash
   pbiviz start
   ```

   The visual will be served from `https://localhost:8080/`.

4. In Power BI, add a **Developer Visual** to your report canvas (available when Developer mode is enabled). This connects to the locally-running server and displays your development build.

5. If the visual does not appear, navigate to `https://localhost:8080/` in your browser. If the browser warns the connection is unsafe, click through to proceed and then navigate to `/assets`. Return to Power BI and refresh — the visual should now be visible.

Changes to source files are watched automatically; the visual in Power BI will update on refresh.

## Building and packaging

To produce a `.pbiviz` distribution file:

```bash
pbiviz package
```

The output file is written to the `dist/` directory. This file can be imported into Power BI via **Insert → Visuals → Import a visual from a file**.

Separately, python build scripts are provided which support the building of multiple packaged versions of the visual, each with different identifiers. In turn, these identifiers, when present, will prompt the visual to seek authentication from an API on load, in order to establish whether they are allowed to run. This aspect of the code was developed before the decision was taken to open-source the visual, and has been left in place so that any forked projects can re-implement it if desired.

## Project structure

Key files and directories:

| Path | Purpose |
|------|---------|
| `src/visual.ts` | Main visual entry point — `constructor()`, `update()`, `destroy()` |
| `src/handlers.ts` | Event handlers wired up between the map and Power BI |
| `src/maps/` | Map initialisation, tile layer configuration, CRS setup, zoom/pan logic |
| `src/carto/` | Cartographic rendering — symbology computation, colour ramps, feature styling |
| `src/dataconversion/` | Transformation of Power BI data views into map-ready internal structures |
| `src/datamodels/` | TypeScript interfaces and type definitions for internal data structures |
| `src/ui/` | UI components — toolbar, popup/identify panel, legend, notifications |
| `src/settings/` | Power BI formatting/settings pane property definitions |
| `src/utils/` | Shared utility functions |
| `src/logging/` | Telemetry and map interaction logging utilities |
| `src/types/` | Additional TypeScript type declarations |
| `src/resources.ts` | External service URL configuration (reads from `service_urls.json`) |
| `src/ostn_lite.ts` | Decimated OSTN15 grid shift constants for WGS84 ↔ OSGB36 coordinate conversion |
| `src/service_urls.json` | API endpoint configuration for geocoding and ONS boundary services |
| `capabilities.json` | Power BI visual capabilities declaration — field wells, data roles, formatting properties |
| `pbiviz.json` | Visual metadata — name, version, GUID |
| `docs/` | UML architecture diagrams (SVG + PlantUML source) |

## Notes

- The visual is written in TypeScript. Linting is configured via `.eslintrc.js` and `tslint.json`. Ensure there are no lint errors before submitting a pull request.
- **The CHANGELOG must be updated** for any change that affects behaviour. The CI pipeline (GitHub Actions) checks that `CHANGELOG.md` has been updated since the last release and will fail if it has not. See [Contributing](Contributing) for the expected format.
- Service endpoint URLs for geocoding and ONS boundary APIs are configured in `src/service_urls.json`. At runtime, the visual reaches out to retrieve the latest version of this file on Github, meaning that visuals in the field can be reconfigured to use new services when published.
