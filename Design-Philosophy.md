# Design Philosophy

In producing the visual, we have taken a number of design decisions regarding its functionality, interaction, and styling. This page documents a selection of those decisions and the reasoning behind them. The page is intended to be of interest to any users of the visual who might be wondering why we chose to do things in a particular way. It's very likely that we could have done things differently or better, and of course since the visual is open source you are welcome to use the code as a starting point to create your own visual that works differently.

## Background

As with any mapping application there is a balance to be struck between simplicity - in terms of controls, learning curve, and effort to use - versus flexibility sufficient to cover a wide range of user needs.

In creating a custom mapping visual such as this, we are effectively giving users the tools to author maps containing their data: a role that would traditionally require knowledge of complicated desktop GIS applications. At the same time, the maps we are creating are essentially web maps, running within a browser environment and powered by JavaScript, but unlike most web map creators we have no foreknowledge of what data the map will be showing.

Effectively, the visual is a **web map authoring tool**, which may be used by people with little or no knowledge either of how to make an aesthetically good map, or of what is feasible to display on a web map.

The challenge we therefore face as developers of the visual is to maximise the chance of users being able to create a map that looks good, in as many situations as possible, without requiring them to make too many decisions and, importantly, without our having any foreknowledge of the data they will be mapping. To do this we have made various design decisions in the hope that they will produce an attractive result in the majority of cases. It is inevitable that sometimes users will want to do things differently, and this is to be expected. 

The sections below document some of these decisions and the reasoning behind them.

## Tooltips and popups

Power BI provides a native tooltip functionality for visuals, allowing display of a data value when the mouse moves or hovers over a feature. Many mapping visuals implement this; however we currently do not. We require clicking on a feature (rather than hovering) to display a value, and we use our own popup functionality for this rather than a Power BI native tooltip.

This is a deliberate decision for several reasons:

- We do not use click for selection (see [Selection method](#selection-method)), so we can use it for "identify" functionality without needing a toggle switch.
- Our own popup class enables a richer text environment and, specifically, allows us to handle the case of multiple overlapping features: for example when two points are coincident, when points overlap polygons, or when multiple polygons overlap or are identical. In these cases we produce a paginated popup so the user can see all features at the clicked location. The native Power BI tooltip system does not provide a satisfactory way to do this.
- With many points or polygons on the map, having a tooltip constantly following the pointer was not felt to be a good experience.
- The workflow of clicking to interrogate a value is familiar to GIS users and Google Maps users alike, even if it is not the Power BI norm.

This approach has been somewhat divisive in user testing, and it may be appropriate to have an option to use standard Power BI tooltips instead if the user desires.

## Selection method

In many visuals, clicking a data value selects it: other visuals in the report cross-filter, and the active visual highlights the clicked value by dimming all others.

We do not use this approach. Instead, we provide a **lasso selection tool** which can be used to select one or many features across one or both map layers.

Our reasons are as follows:

- **Technical constraint**: the method we use to receive data from Power BI (a table data view mapping - see [Data view mapping type](#data-view-mapping-type-table-vs-categorical)) does not support data highlighting, only filtering. Therefore clicking cannot "highlight"; it can only remove all but the clicked feature. We felt this was not a desirable result.
- **Click is used for popups**: as described above, click is used to trigger the identify popup.
- **Performance**: selection and cross-filtering in a complex report can be a slow operation. Having a slightly higher barrier to triggering it reduces the chance of accidental repeated selections causing a poor experience.
- **Multi-feature selection is common**: selecting multiple features will always require some kind of modifier or separate tool. This is well understood from many other UIs and we felt it was as common a need as single-feature selection.

If click-selection were to be revisited, we would also need to enable hover popups (or provide a toggle), and would need to revisit the approach taken to receiving data from Power BI (see [Technical Decisions](Technical-Decisions)), which would have wider implications for how the visual's field wells behave.

## Number of data layers

A key decision was that the visual should primarily illustrate data from the user's Power BI data model against OS backdrop mapping.

Other custom mapping visuals allow the addition of many external data layers via complex settings fields, optionally joined to Power BI data. We deliberately did not want to replicate this approach: whilst extremely flexible, it steepens the learning curve for report authors and potentially becomes confusing and difficult to use. We wanted to keep clear water between our visual and others by only visualising data that comes from Power BI itself, and by providing an experience that allows a good result in a large proportion of use cases. There will be cases where our visual is not the best solution, particularly where a user's mapping needs are more complex, and in these cases another 
visual is likely to be more appropriate.

Nevertheless, there is a strong case for supporting more than **one** layer of user data. Being able to compare and contrast different datasets is a key enabler for geographic understanding, as opposed to merely viewing a single dataset. The existing core Power BI visuals at the time allowed either points (Bubble Map) or polygons (Shape Map); not both - and there was no intermediate step between these and the much more complicated visuals available in the marketplace. We saw this as a key niche to fill.

However, adding more than one layer from the Power BI data model imposes an important limitation (common to all visuals): Power BI will only pass a single "data view" (effectively a table) to a visual at any one time. In order to have separate layers, both must be encoded within a single table of data. We found it feasible to support two layers this way (by creating appropriate queries within the data model (such as appending one table to another)) but that more than two layers would have required too much complexity in how the user sets up and links their data.

## Point symbology

Leaflet offers two core approaches for adding markers to a map: a **Marker layer** (where each marker is a separate DOM element and can be any shape, icon, or image) and a **Circle Marker layer** (where each point is a simple circle with controllable colour, size, outline, and opacity, rendered via SVG or Canvas).

The great advantage of the Circle Marker layer is substantially increased performance. This is true even with SVG rendering, but on a Canvas renderer in a modern browser the performance advantage is very large. In order to maintain acceptable performance when users add large numbers of data points, we felt this outweighed the visual flexibility of the Marker layer. Image-based or custom-shaped markers, however attractive, would also require a complex UI to configure - not appropriate in the Power BI visual environment.

Note that other mapping libraries such as MapLibre derive much of their performance advantage over basic Leaflet from their use of canvas renderers; by using a canvas renderer in Leaflet we capture many of the same benefits.

## Categorical data symbology

For categorical data (on either layer), a linear colour ramp (as used for continuous-valued data) is often not appropriate. Individual values need to be mapped to individual, easily-distinguished colours.

The obvious approach would be to provide a UI dialog for the user to choose colours for individual data values - either within the visual itself (as the ESRI Maps Visual does) or within the Power BI settings pane (as Icon Map Pro does). We have not implemented either of these, and instead use **pre-determined colour palettes**. The reasoning is as follows:

- During visual setup the data fields used for colouring are likely to change frequently. If a user laboriously configures colour rules for "max of price paid" and then switches to "count of price paid", all the value ranges change and the rules need rebuilding from scratch. This is unlike a GIS where you could copy a layer, edit it, and switch back. Such a workflow is fiddly and fragile, which goes against our philosophy of being easy to use.
- There are not many colour palettes that simultaneously allow many classes to be distinguished, are appropriate across a range of colour vision deficiencies, and look good to the majority of users. There is also a fairly low upper bound to the number of colours that is sensible on a map at once, so enforcing a maximum of 12 feels appropriate - and setting up 12 unique rules in a visual's UI would be extremely fiddly.
- We want to encourage and enable authors to use the visual to create good-looking maps. One aspect of this is guiding them to colour schemes that look good and are not controversial (for example in terms of accessibility). If the visual is used to author reports that are then seen by a wide audience, those viewers are likely to associate the quality of the maps with OS due to the branding of the visual. Put simply, we want report viewers to come away with the impression that OS Maps look good.
- Practically, implementing a colour-choice UI would require considerable additional development effort! This isn't something we have had time to do. 
- Despite all this, there are certainly great reasons for allowing more flexibility in the colour schemes and this is a perfectly legitimate thing to want to do. Feel free to do it!

Meanwhile, we currently have two pre-determined palettes, each of 12 colours. When the "Use Recommended Colours for Categorical Data" toggle is on, the visual uses [ColorBrewer "Paired"](https://colorbrewer2.org/#type=qualitative&scheme=Paired&n=12) for the first layer and [ColorBrewer "Set3"](https://colorbrewer2.org/#type=qualitative&scheme=Set3&n=12) for the second, ensuring that points and polygons shown together cannot share a colour so that the points do not disappear.

> **[IMAGE PLACEHOLDER]**
> _A screenshot comparing maps using the "Paired" and "Set3" palettes will be inserted here._
> _(Original reference: `/.attachments/image-1fd26487-2158-4866-baa3-bfc4c781ee9d.png`)_

We used these ColorBrewer palettes rather than those published in the [OS Geodatavis Toolkit](https://github.com/OrdnanceSurvey/GeoDataViz-Toolkit/tree/master/Colours) because the OS qualitative palettes have a maximum of 6 colours, which we felt was insufficient. The two ColorBrewer palettes used are not fully CVD-safe, but we were unable to find CVD-safe qualitative palettes with enough colours.

These palettes produce pleasant-looking maps in the vast majority of cases. The most common user objection has been the desire to set specific colours for a small number of unique values (e.g. yes/no, or good/neutral/bad). This can be achieved within the current visual by turning off the recommended colours toggle, at which point the visual uses its colour ramping algorithm (against the values in alphabetical sort order) and the endpoint colours can then be set to achieve the desired result.

## Behaviour of the reference layer

An exception to the rule of only displaying data from the Power BI data model is the **reference layer**. This accepts a list of GSS codes entered into a text box, retrieves the corresponding polygons, and adds them to the map.

This supports use cases such as ensuring all wards of a local authority remain visible on a choropleth wards map even when the data layer is filtered to show only a subset. When the data layer is based on the same type of GSS code as the reference layer, the reference layer automatically suppresses any feature that is also currently displayed in the data layer, to avoid duplication. As the map is cross-filtered to add or remove features from display in the data layer, the reference layer will update to "fill in the gaps".

It would be possible in future to retrieve other attribution for reference layer features that may be present in the source ONS services (such as ward names). This is something we may implement in future.

## Map auto-zoom / auto-pan behaviour

As with any custom visual, every time any change is made to the visual's configuration,
or the visual is resized, or data changes due to filtering from another visual, Power BI
calls the update method and re-passes the entire data view to our code. There is no
"incremental" update; the update is called afresh every time with the whole current
dataset. In order to maintain good performance, we must then determine whether to
re-render the map. More importantly for the user experience, we also need to decide on
each update cycle whether to zoom/pan to the extent of the data.

This is harder than it sounds, because the update carries almost no information about
*why* it happened. Our earlier approach tried to infer the user's intent from the update
itself - in particular by detecting whether the visual had just become filtered or
unfiltered, and treating that transition as a signal that a slicer had been operated.
That proved unreliable in practice: the signal cannot distinguish one slicer selection
from another, and it was easily lost when an update was superseded before it finished
rendering. The result was a map that sometimes jumped to the full data extent for no
reason the user could discern.

We have replaced it (at version 1.0.2.0) with a rule that depends only on things we can observe directly at
the moment of decision: where the map is now, where the data is now, and whether anybody
has deliberately positioned the map.

### The principle

**The map extent belongs to whoever last touched it.** Once the map has been deliberately
positioned - by the report author, by a viewer panning or zooming, or by the visual
framing the data for the first time - it is not moved again unless leaving it alone would
be unhelpful. "Unhelpful" has exactly two meanings:

- the data would be entirely off-screen, so the user would be looking at an empty map; or
- the data has become a small cluster within a much wider view, which usually means the
  user has filtered geographically and would like the map to follow.

Note what is deliberately absent: the map never zooms *out* on its own to accommodate data
that has grown beyond the current view. Removing a slicer, for example, does not fling the
map back out to the whole dataset. Zooming in to follow a narrowing selection is helpful;
zooming out to chase a widening one mostly just discards the user's position. The
**Zoom to data** button on the map covers that case in a single click, and its presence is
what makes the conservative default acceptable.

A useful consequence of this model is that the saved map extent is only ever written when a
person actually moves the map; programmatic movements are not saved. The mere existence of
a saved extent is therefore evidence that it was chosen deliberately, which is what allows a
reloading visual to restore it with confidence.

### The rules

| Situation | Map moves to | Rationale |
| --- | --- | --- |
| Map built, saved extent exists | The saved extent | The visual is reloading on a pre-existing report page: continue where we left off. |
| Map built, no saved extent, no user data | Ambleside | Nothing else to go on geographically. A central GB location that does not pollute analytics heatmaps by showing the whole country. |
| Map built, no saved extent, user data present | The data | The map is being created for the first time with data already in the field wells: frame it. |
| Map rebuilt after a CRS change | Unchanged | The user is changing projection, not location; keep them in the same place. |
| First render of data onto a restored extent | Unchanged | On reload the data looks brand new to us, but the restored extent is a view the user already chose. It takes priority over every other rule. |
| Data geometries unchanged | Unchanged | Some other aspect of the data or visual changed (e.g. popup attributes, or a resize): no reason to re-zoom. |
| Data geometries changed, data still in view at a similar scale | Unchanged | Includes removing a slicer, adding features adjacent to those already shown, or filtering a large dataset by some attribute that results in a minor change to the extent. The user can still see some of their data; moving the map would cost them their position and give a "jumpy" behaviour, for little gain. |
| Data geometries changed, data now entirely outside the view | The data | The user would otherwise see an empty map. Typically caused by slicing to a different geographic area. |
| Data geometries changed, data now occupy a small part of the view | The data | Reads as the user having narrowed the selection geographically, so the map follows them in. |
| User pans or zooms the map | n/a | The extent becomes theirs, and is saved for next time. |

"A small part of the view" is judged by how much zoom would be gained by fitting the data:
if fitting would gain 1.5 zoom levels or more (i.e. the data occupies less than roughly a
third of the view in each direction), we treat the selection as having narrowed. One zoom
level is a factor of two in both of the projections we support, so this threshold means the
same thing on a British National Grid map as on a Web Mercator one.

### The setting

The report author can override this with the **Zoom map to fit data** setting:

- **Only when data is off-screen** (default): the behaviour is as described above.
- **Whenever the data changes**: refit on every change to the data's geometries. Closest to
  a conventional "follow the data" map.
- **Never**: the extent never moves on its own.

Reports authored before this setting existed carry the older on/off *Auto-zoom to data*
toggle; these are read once and mapped onto the new setting, with "on" becoming
*Only when data is off-screen* and "off" becoming *Never*.

### Why we no longer try to detect filtering

The fundamental difficulty we described previously has not gone away: when a filtered
dataset changes, we cannot know whether the user is paging between geographic areas (and
probably wants the map to follow) or choosing between non-geographic subsets (and probably
does not).

What has changed is that we no longer try to answer that question by asking Power BI about
the filter state. Instead we infer it from the data's own footprint. Slicing by a
non-geographic attribute - a crime type, a product category, a year - generally leaves the
data spread across the same area, so the zoom-gain test does not fire and the map stays
put. Slicing by geography collapses the footprint, the test fires, and the map follows.
This is not a perfect proxy for user intent, but it is at least *correlated* with it, which
the filter-state signal never was.

### Known limitations

- The off-screen and zoom-gain tests both work from the bounding box of the data, which is
  determined by outliers rather than by where the bulk of the features are. A single distant
  feature will keep the bounding box wide and suppress the narrowing test. If this proves
  troublesome we may move to a distribution-aware measure, such as the proportion of
  features actually within the view.
- Because "off-screen" means the bounding box does not intersect the view at all, data can
  be mostly off-screen without triggering a move. This is deliberate - partially visible is
  not broken - but it can leave newly added features clipped at the edge.
- An attribute filter that happens to leave a geographically clustered set of features will
  be read as a geographic filter and the map will follow it. We think this is usually the
  more helpful behaviour, but it is a guess.
- The 1.5 zoom level threshold is a judgement call rather than a derived value, and may want
  adjusting as we see it used against more datasets.

## Colour scaling methods

Continuous-value data used for feature colour is displayed using a colour ramp that interpolates between two user-chosen endpoint colours.

We wanted to give users an appropriate degree of control over how values are mapped to colours, without requiring knowledge of the many classification algorithms available in GIS software.

We have therefore implemented:

- **Min–max stretch**: colours are linearly interpolated between the minimum and maximum data values.
- **Percent-clip stretch**: a user-defined percentage of the most extreme high/low values are excluded from determining the colour endpoints; values outside these limits all plot in the same endpoint colour.

The code is structured to make adding further algorithms (standard deviation, histogram equalise, quantile, equal interval, etc.) straightforward, but we hope this will not be necessary; complicating the UI for power users who need unusual stretch methods is not desirable, and within the context of there potentially being multiple visuals on a report page displaying the same data, we feel this is likely to lead to confusing representations. Instead, we would point out that data can be transformed **within the Power BI query** (e.g. by adding a column with log-normalised values) and the transformed column used for symbology. More generally, formatting and transforming the data once within the Power BI query, before passing it to the visual, is generally the correct thing to do rather than having to configure this via complex UIs for every visual in the report.

## Legend

The map legend is generated automatically. The only user controls are to show or hide it, and to collapse or expand it.

Some users have requested the ability to edit legend text. Whilst possible to implement, it is not clear where such a UI would sit or how entered text would be persisted when the legend regenerates on data changes. We recommend instead that users remap their data values in their Power BI query to control what the legend displays.

Other users have requested the ability to reposition the legend. This is something we should consider enabling in future - either to a set of fixed positions, or as a freely draggable element.

## Maximum number of features

The current limit is **30,000 features**. This is fundamentally a Power BI constraint: the platform imposes a 30,000-row limit on data passed to custom visuals, presumably to keep data model computation and network traffic manageable.

Strategies exist (such as the Fetch More Data API) that may offer a workaround, but we have not pursued these because we do not believe the limit should often be exceeded in practice. It is hard to envisage situations where a map can meaningfully display more than 30,000 data points, and certainly not 30,000 polygons. Mapping library performance would fall substantially, and overall browser performance would be affected.

Many web maps do display much larger datasets, but those are situations where the map can be designed in detail with targeted optimisation strategies. Here we must remember what we are trying to do: enable the creation of *good* web maps *without* foreknowledge of the data and with minimal user expertise. We cannot simply accept a million points and expect the result to perform well or be a useful map; we have to make good mapping decisions on the user's behalf.

We strongly encourage users to think carefully about what they are mapping and to achieve appropriate summaries through Power BI queries, rather than expecting the visual to handle large raw datasets. **This is a visualisation tool, not an analysis tool.**

## Maximum number of selectable features

In testing, selection and cross-filtering performance has been very poor for large selections (thousands of features or more). As far as we have been able to determine, the delays originate in the Power BI online service: when a selection is made, the selected IDs are sent over the network to the service, other visuals in the data model are recomputed, and the results are sent back to the client. We do not control this process.

For the time being, we have limited maximum selection size to **500 features**. This has proven satisfactory for performance whilst covering the large majority of practical use cases.

## Geocoding data sources

We deliberately avoided any geocoding data that requires authentication beyond a fixed API key. The visual is effectively a web map authoring tool that enables report authors to publish map-enabled reports to the web, potentially visible to anyone. There is no clean mechanism within a Power BI custom visual to run an authorisation flow, set cookies, or manage user-level tokens - and nor would we want to. Authors and report viewers are different people, and any authorisation must be consistent for both.

Therefore any API used by the visual to look up location data must be open-access or accessible via a fixed API key (as the OS Maps API is). This is why we use Codepoint Open (postcodes) and OpenUPRN (UPRNs) - both are openly licensed datasets that require no per-user authorisation.

It's also a requirement that geocoding should be unambiguous. Each code from the data needs to map to exactly one (or zero!) points / boundaries, otherwise we would need to develop UI to select results and persist those choices. Therefore we don't intend to implement placename-based geocoding, for example. Again, the correct place to do this would be earlier within the Power BI data transformation process.

## Data security

In common with all Power BI custom visuals, our code only has access to whatever data the user places in its field wells. Power BI custom visuals run within a strict sandbox and cannot reach the internet except where explicitly permitted, to pre-determined URLs.

Our visual, in common with other mapping visuals, does reach external APIs - to retrieve map tiles, and to geocode postcodes, UPRNs, and GSS codes. This means that user data of those types is sent from the visual to external APIs, which has been a concern for some users.

The key safeguard is that we take every precaution to ensure **only** data of those specific types can leave the visual:

- Anything not placed into a field well is invisible to the visual.
- Only content placed into geocoding field wells can ever leave the visual.
- All content in those field wells is validated locally by regular expression checks before being sent, to ensure it appears to be a postcode, UPRN, or GSS code and not any other potentially sensitive information.

This validation approach is another key reason we do not intend to support free-text address geocoding: it would be very difficult to pre-validate free-text input such as a street address with equivalent confidence.

## Data view mapping type (table vs categorical)

Power BI visuals declare a "data view mapping" that determines what field wells appear in the settings pane, what summarisation options are available, and what Power BI passes to the visual's code. The available mapping types are described in the [Microsoft documentation on data view mappings](https://learn.microsoft.com/en-us/power-bi/developer/visuals/dataview-mappings#mapping-tables).

We chose a **table** data view mapping. This most naturally represents the tabular structure of spatial datasets, where each feature is a row and each attribute is a column. A table mapping allows columns to be passed through unsummarised (e.g. postcode, lat/lon, WKT) alongside columns that the user does want to summarise (e.g. count of incidents per GSS code).

The main viable alternative within the Custom Visuals API is a **categorical** data view mapping, used by many built-in and third-party mapping visuals. This is primarily designed for aggregated data with a single "category" field. We felt this was not a natural fit for spatial data: if a user has latitude and longitude columns they want to map, with a Categorical data view mapping they also have to add a dummy unique-ID "category" column and then specify aggregations like "average latitude": a concept that is not meaningful for point mapping and which feels unnatural when building the visual.

> **[IMAGE PLACEHOLDER]**
> _A screenshot showing the Power BI field wells with a categorical data view mapping (illustrating the unintuitive workflow described above) will be inserted here._
> _(Original reference: `/.attachments/image-47db1a9f-7d08-4883-9e59-5b07129f36b3.png`)_

The table mapping becomes more important when considering two-layer support: we need multiple unsummarised columns (e.g. postcode and lat/lon for points, GSS code or WKT for polygons) alongside summarised values, and we felt a table mapping represented this more clearly in the UI.

However the _significant_ disadvantage of a table data view mapping is that it currently **does not support [data highlighting](https://learn.microsoft.com/en-us/power-bi/developer/visuals/highlight?tabs=Standard)**. Data highlighting is the mechanism by which other mapping visuals dim unselected features when cross-filtering from another visual. We cannot do this, and this is why our visual shows only the selected features during a cross-filter selection, rather than dimming the rest.

In future we will need to weigh whether enabling highlighting is more important than the simpler field well UI (and potentially the two-layer capability). If highlighting becomes essential and Microsoft do not extend the highlighting API to table mappings, we may need to switch to a categorical data view mapping and reconsider the approach to multi-layer support.
