# Architecture

> **This page is a work in progress.** A more detailed architecture guide — covering component interactions, data flow, and the geocoding pipeline — will be added in a future update.

## Source code structure

The visual is written in TypeScript and built with the `pbiviz` toolchain. The `src/` directory is organised as follows:

| Directory / File | Contents |
|---|---|
| `visual.ts` | Main Power BI visual class — entry point for `constructor()`, `update()`, and `destroy()` |
| `handlers.ts` | Event handlers wired up between the Leaflet map and Power BI |
| `maps/` | Map initialisation, tile layer configuration, CRS setup, zoom/pan logic, extent persistence |
| `carto/` | Cartographic logic — symbology computation, colour ramps, categorical palettes, feature styling |
| `dataconversion/` | Transformation of Power BI data views into internal structures ready for the map |
| `datamodels/` | TypeScript interfaces and type definitions for internal data structures |
| `ui/` | UI components — toolbar, popup/identify panel, legend, notifications |
| `settings/` | Power BI formatting/settings pane property definitions |
| `utils/` | Shared utility functions |
| `logging/` | Telemetry and map interaction logging utilities |
| `types/` | Additional TypeScript type declarations |
| `resources.ts` | External service URL configuration (reads from `service_urls.json`) |
| `ostn_lite.ts` | Decimated OSTN15 grid shift constants for WGS84 ↔ OSGB36 coordinate conversion |
| `service_urls.json` | API endpoint configuration for geocoding and ONS boundary services |

## UML diagrams

Architecture diagrams are available in the [`docs/`](https://github.com/OrdnanceSurvey/os-powerbi-map/tree/main/docs) directory of the repository, in SVG format with PlantUML (`.uml`) source:

| File | Contents |
|---|---|
| [`docs/mainvisual.svg`](https://github.com/OrdnanceSurvey/os-powerbi-map/blob/main/docs/mainvisual.svg) | Overview of the main visual class and its principal dependencies |
| [`docs/carto.svg`](https://github.com/OrdnanceSurvey/os-powerbi-map/blob/main/docs/carto.svg) | Cartographic rendering component structure |
| [`docs/dataconversion.svg`](https://github.com/OrdnanceSurvey/os-powerbi-map/blob/main/docs/dataconversion.svg) | Data conversion pipeline from Power BI data view to map features |
| [`docs/datamodels.svg`](https://github.com/OrdnanceSurvey/os-powerbi-map/blob/main/docs/datamodels.svg) | Internal data model type relationships |

## Key dependencies

| Library | Purpose |
|---|---|
| [Leaflet](https://leafletjs.com/) | Core mapping library |
| [esri-leaflet](https://esri.github.io/esri-leaflet/) | ArcGIS Online service integration — geocoding queries and reference layer management |
| [powerbi-visuals-api](https://www.npmjs.com/package/powerbi-visuals-api) | Power BI custom visuals API types |

## Further reading

- [Design Philosophy](Design-Philosophy) — product-level decisions that have shaped the architecture
- [Technical Decisions](Technical-Decisions) — implementation-level rationale for key choices (library selection, API design, data handling)
- [Developer Setup](Developer-Setup) — how to build and run the visual locally
