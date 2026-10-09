# Technical Decisions

This page documents implementation-level decisions made in developing the visual. For higher-level product design decisions - what the visual does and deliberately doesn't do - see [Design Philosophy](Design-Philosophy).

## Coordinate precision in geocoding

When loading Codepoint Open and OpenUPRN datasets to the ArcGIS Online feature services that provide our geocoding API, we pre-processed the data to reduce size and improve API performance:

- Extraneous columns were removed, leaving only the postcode/UPRN and the latitude/longitude columns.
- Data is published as plain tables rather than spatial feature layers, as these APIs are not used for spatial analysis or filtering.
- Postcode/UPRN columns are clustered and indexed.
- Latitude and longitude values are stored as 32-bit floats and rounded to **6 decimal places**, giving precision of approximately 10 cm; far in excess of what is required at any map zoom level served by the visual.

Together, these measures reduce storage size, increase query speed, and minimise data transfer overhead, given that the visual may query up to 30,000 points in a single request.

## Geocoding API evolution

The backend used by the visual for geocoding postcodes and UPRNs has iterated through three phases. Note that we do not use existing OS Datahub APIs, because at the present time these are not optimised to support batch/bulk querying. Instead, we tried the following approaches:

1. **SQLite bundled with the visual**: Codepoint Open data was formatted as above and packed into a SQLite database distributed directly within the visual, enabling postcodes to be geocoded locally within Power BI. This worked well but was not extensible to OpenUPRN due to its much larger data size (~2 GB vs ~30 MB for postcodes).

2. **Python/FastAPI with SQLite**: A basic API was created within Azure App Service, querying the data from a locally-hosted SQLite database. This was extremely performant in single-user testing (thousands of points resolved in a fraction of a second) but did not scale cheaply. After internal discussions with OS Architects regarding scalability this was determined not to be a financially sensible route to scale.

3. **ArcGIS Online (AGOL) hosted tables**: The current approach. For the data volumes involved (thanks to the pre-processing described above), the total hosting cost is small, and the services scale automatically at no additional cost. See [Use of AGOL services](#use-of-agol-services) for further rationale.

## Coordinate precision of polygon geocoding

> **[PLACEHOLDER]**
> _This section is to be completed. It will cover precision handling for ONS boundary geometries retrieved for the features and reference layers._

## Map extent persistence

The visual is essentially stateless, like a web page. In fact, more so than a web page, because within the sandbox we are unable to set cookies or use local storage APIs. Every time the report tab containing the visual is navigated away from, Power BI destroys the visual instance and recreates it when the tab is reopened. Field well content and settings pane values (including any hidden settings fields) are preserved by Power BI and passed back on recreation, but the visual's internal interaction state, including map extent and active layer, is not.

To preserve the map extent between viewings, we must use the only persistence mechanism available to sandboxed custom visuals: the settings fields that appear in the settings pane. We create hidden (invisible) text settings fields and encode the map extent and active layer as text within them.

This mechanism works but has two drawbacks:

- Calling the Power BI method to persist settings triggers a new run of the update function. Without care this creates an update loop.
- Zooming and panning generate many rapid events. Persisting after every event would trigger the full update process too frequently.

We therefore use a **3-second debounce timeout**: the map extent and active layer are persisted 3 seconds after the last zoom, pan, or layer-change event. The same timeout is used to trigger logging of map bounds and tile counts (counted during a session, then logged and reset). This interval was chosen empirically and could be adjusted.

Note the implication: if a user changes the map extent or layer and then navigates away from the tab within 3 seconds, the most recent state will not be saved, and the previously-persisted values will be used when the visual next renders.

## OSTN decimated grid

We transform between WGS84 latitude/longitude and British National Grid (OSGB36 / EPSG:27700) using the OSTN15 transformation, applied locally within the visual rather than via an API call.

To do this, we include a copy of the OSTN15 grid shift file as a base-64-encoded string constant within the visual code. Including the full OSTN15 grid would result in a very large constant that would significantly increase the size of the visual distributable and would represent unnecessary precision for the map scales used.

OS publish an "OSTN Lite" at 20 km resolution, but only as raw parameters rather than a usable file format (e.g. `.gsb`). We therefore created our own decimated version from the core dataset at **10 km resolution** (twice the resolution of OSTN Lite) which results in a file that is small enough to include in the distributable whilst maintaining more than adequate transformation precision for the intended use.

## Choice of mapping library (Leaflet)

We chose [Leaflet](https://leafletjs.com/) as the mapping library early in development. Our reasons included:

- **Multi-CRS support**: We wanted to offer OSGB (EPSG:27700) as the default map projection. More fashionable libraries such as MapLibre do not make this straightforward.
- **Performance**: When appropriate renderers (canvas) and symbologies (circle markers) are used, Leaflet provides good performance and has so far been more than adequate.
- **Plugin ecosystem**: A good range of plugins with simple extensibility.
- **Lightweight**: Minimises package size and load time.

Switching to a different mapping library would be a significant undertaking and should not be considered without careful evaluation of the implications for CRS support, performance, and the existing plugin integrations (particularly esri-leaflet).

## Use of AGOL services for geocoding

Postcode and UPRN geocoding APIs are hosted as ESRI ArcGIS Online (AGOL) hosted feature tables, and we interact with them via the esri-leaflet library.

The rationale is discussed in [Geocoding API evolution](#geocoding-api-evolution), but to summarise: for publicly accessible open-data services, AGOL is scalable with fixed, low costs dependent only on data volume. Self-hosting alternatives - such as the OS Data Hub, Geoserver, or a custom API - would require services accessible without per-user tokens (since the visual must work for report viewers, not just authors) and would cost far more to operate securely. The total AGOL hosting cost for both datasets is currently less than £100/month, versus at least £10,000 for penetration testing alone of a self-hosted API.

For polygon (GSS code) geocoding we simply use services provided by ONS (including for OS-related Boundary-Line data such as wards), because ONS hosts these as AGOL feature services and OS does not host the data in an equivalently accessible way. Therefore at present our ability to provide this functionality is entirely reliant on ONS continuing to publish these services.

AGOL has an additional significant advantage for polygon services: it provides **on-the-fly geometry generalisation** appropriate to the current zoom level. This makes it viable to browse a dataset of ward boundaries (detailed, large data) while zoomed out to a national scale: something that would not be possible with a WFS or OGC service returning all features at full resolution. This is a strong reason to prefer AGOL-hosted polygon services for the foreseeable future.

## Use of the esri-leaflet library

In addition to their main ArcGIS JavaScript API, Esri provide [esri-leaflet](https://esri.github.io/esri-leaflet/), a Leaflet plugin for accessing ArcGIS web services. We use it in two distinct ways:

### 1. Query object (point and polygon geocoding)

For both point and polygon geocoding, our code determines the identifiers of the required features, constructs a `where` clause, and sends a query to the AGOL service. Results are returned as GeoJSON, and our code then combines the geometries with Power BI data to add them to the map with appropriate symbology.

In this pattern, **our code is in full control of the geometries and their attribution** which are added to the Leaflet layer for display on the map. We do not benefit from the advantages of the ESRI client libraries in terms of automatically choosing appropriate generalisation levels to request from the service, or of locally caching retrieved geometries. Therefore where possible, we make guesses as to appropriate generalisation levels based on pre-querying the extent of the currently-added features. For example if Wards are added covering the whole country, we would retrieve a much more generalised version of the ward geometries than if they were added only for a small city. (Currently, however, we then cache those geometries and do not re-request even when the dataset is filtered, meaning that if the user does zoom in from a national scale to more locally, the geometries may appear crude. We should address this.)

### 2. Feature layer object (reference layer)

For the reference layer, we create an esri-leaflet `FeatureLayer` object with an appropriate `where` clause, and update this clause as the content of other layers changes. The layer manages its own geometry retrieval, caching, and rendering - including on-the-fly generalisation at different zoom levels, which is updated (re-requested) as the view changes.

In this pattern, **our code does not directly access or manage the geometries**. This is why the esri-leaflet feature layer approach cannot be used for the visual's main data layers: we cannot combine Power BI–sourced attribution with layers managed internally by the esri-leaflet library - at least not without further investigation.

## Choice of map API (OS Maps API vs alternatives)

The visual uses the **OS Maps API** (raster ZXY tile service). The alternatives considered were the OS Vector Tiles API and the OS NGD Tiles API:

- **NGD Tiles API**: Not used because we wanted the visual to be accessible on an OS OpenData plan to maximise potential reach. The API was also not available for widespread use at the time the decision was made.
- **Vector Tiles API**: Not used because it requires additional Leaflet plugins, and it is unclear whether the Vector Tiles API can be used in EPSG:27700 projection with Leaflet at all.

The raster Maps API provides the map styles we need (including the Leisure map), works with BNG coordinates, performs well, and is widely compatible. We did not see any need to use anything else at this stage. One potential avenue for future development is to switch to the vector tiles API to support a wider range of backdrop map styling and customisation.

## Reference layer behaviour with matching features

A common use case for the reference layer is to contain GSS-coded polygons from the same dataset as the main features layer. In this situation we assume it is not appropriate to display a feature in both layers simultaneously.

Because the subset of features in the main features layer can change at any time (due to cross-filtering), the reference layer must update itself to match. The reference layer therefore always displays only those features from its GSS code list that are **not currently displayed in the features layer**.

This logic is attribution-based, not spatial. If the reference layer contains features that spatially overlap the features layer but are not the same features (different GSS codes, for example a reference layer containing MSOAs and a data layer based on LSOAs), overlaps will occur on the map. In theory it would be possible to make this code more sophisticated to give a nice behaviour in these situations.

## Point size range

> **[PLACEHOLDER]**
> _This section is to be completed. It will document the chosen minimum and maximum point sizes, the reasoning behind those values, and how size is scaled across the range._

## Feature opacity

Feature opacity is adjustable between **10% and 100%**. We do not allow reduction to 0% to prevent the confusion of a layer appearing to be absent.

Opacity control applies to the feature (and point) fill only. Feature / point borders have 100% opacity.  

We have implemented logic around the symbology of hovered and selected features that is responsive to the base opacity level, ensuring that the appropriate degree of visual highlighting is achievable at any opacity setting.

## Feature colours

The endpoint colours for continuous-value colour scaling (or for categorical data when the "default colours" toggle is off) are user-selectable. The colour palette from which selections are made is governed by the user's Power BI report theme, meaning the available colours will be appropriate to the report's design and consistent with other visuals.

This does not apply to categorical data when the "default colours" toggle is on - see [Design Philosophy: Categorical data symbology](Design-Philosophy#categorical-data-symbology).

Currently, polygon feature borders are always rendered in a mid-grey colour, whereas point borders are always rendered with the same colour as their fill. This was done because we felt the border of points was more dominant to the overall map appearance than the border of features, so it was important for the point border to be the same as the fill, whereas for polygons it was more important to clearly emphasise the edge of the features. We may change this to allow either behaviour for each layer. 

## User-supplied spatial data

Users can plot spatial data on the features layer based on WKT or GeoJSON geometries held within their Power BI data model.

We chose these two formats as they are the most common ways spatial data appears in a tabular data source such as a Power BI query.

A significant constraint is Power BI's **30 KB character limit** for individual query field values. Workarounds exist (concatenating multiple fields within a Power BI query) which power users can use to support more complex geometries; the visual handles concatenated values correctly.

We also allow the upload of spatial data files directly into the visual. These files can be in GeoJSON, TopoJSON, or shapefile format. We wanted to allow TopoJSON as this is a format used by other built-in mapping visuals, so many beta users expressed a desire to have the possibility of using the data in this format which they have already gathered. Shapefiles, despite their many disadvantages, are an extremely widely-used format and one that is well understood. They are also well-supported by various Javascript libraries meaning that adding support for interpreting these was straightforward. Even if it might be philosophically desirable to do so, adding formats such as OGC Geopackage which can contain multiple layers would require further UI construction to support choosing which layer to load.

Implementation of the ability to upload spatial data into the visual was added late on in the development. Technically the interaction with PowerBI data to get the uploaded data onto the map required very little addition to the existing code, because it is implemented as a geocoding operation. The uploaded data is stored in its entirety, and then when the user adds a matching field to the relevant field well this is used to extract the matching geometries from the uploaded data in the same way as if it was being retrieved from an ONS GSS polygons service. This approach us allows us to optionally display "unmatched" data (which could be all the uploaded data) as a separate set of features on the map. Currently these are displayed with a single symbol.

## Zoom limits

Due to the bounds within which the Maps API contains data (and within which the OSGB CRS is defined), it is very difficult to create a map that can zoom out to show all of Great Britain - which is often the first thing users attempt - especially within a landscape-format visual viewport. Great Britain is a portrait-format country! The default zoom bounds can also make it difficult to scroll comfortably to the easternmost or westernmost extents of the data.

We have addressed this by modifying the map's zoom limits so that it can be "over-zoomed" out further than the API is designed for. Areas for which the API holds no data will show as missing tiles. We found that leaving tiles missing was the best compromise: monkey-patching in alternative tile data on the fly would be technically very difficult and unlikely to achieve a satisfactory appearance (bearing in mind that we are working in the OSGB CRS, which is not defined far outside the limits of Great Britain).

Following user feedback, we have also enabled **fractional zoom levels**. At non-integer zoom levels, the library automatically scales the nearest integer-zoom tiles up or down as appropriate.

## Notifications logic

We have built a logic model for when the notifications icon is triggered, re-triggered, and cleared within the visual. The conditions that trigger a notification can recur on every run of the update function, which may run very frequently. We assume users do not want to be shown the same notification repeatedly, or re-notified for a recurrence of something they have already acknowledged. However it is sometimes difficult to determine whether a recurrence constitutes a new notification (e.g. a geocoding success/failure message where the number of successfully geocoded features changes between runs).

Note that only report **authors** see the notification icon and dialog - not report viewers.

## Authentication

Before we took the decision to open-source the visual, it was developed in-house and released as part of a private beta programme. To support this we added authentication code to the visual which, upon load, reaches out to an API, querying it with an ID tag that's built into the visual at compilation time. The API returns a flag indicating whether that visual is permitted to run and if so when that permission will expire. To support this, a python build script was created to build multiple copies of the visual (each with a different ID tag) for each of the private beta testers, and the backend API was also created. All of this code is still in place, but does not function when the visual is built with an ID of "OPEN_SOURCE". Should anyone wish to use this codebase as a basis for building a new visual with authentication in place, they can do so.

## Analytics and Logging

As part of the private beta programme, we sought to collect basic data on how the visual was being used by our testers. This includes such things as the numbers and zoom levels of the map tiles being requested and the numbers of points or other features being added to the map. The data are logged using a Microsoft Application Insights service. This code is still present in the visual and can be checked if you need to satisfy yourself as to what data are being collected. Our primary reason for collecting the data is simply to understand how much traffic the visual generates to the OS Maps API. 

The logging is only active when the visual is built to include the necessary information to connect to our Application Insights instance. This is the case when the visual is built within Github, so the releases that are downloaded from this repository do have this logging enabled. Should you wish to use the visual as-is but without the logging, you can clone the code and build it yourself locally, and then the resultant visual will not perform any logging.