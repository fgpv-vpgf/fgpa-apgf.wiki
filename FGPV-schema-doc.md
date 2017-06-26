# FGPV V 2.0 Config Schema definition

The schema.json file can be found [here](https://github.com/fgpv-vpgf/fgpv-vpgf/blob/develop/src/content/samples/schema.json)

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| version | string | The schema version used to validate the configuration file.  The schema should enumerate the list of versions accepted by this version of the viewer. |  |
| language | string | ISO 639-1 code indicating the language of strings in the schema file |  |
| [ui](#ui) | object | A set of service endpoints used by the viewer |  |
| [services](#services) | object | A set of service endpoints used by the viewer |  |
| [map](#map) | object | Core map properties (extent sets, levels of detail) |  |
| xmin | number |  |  |
| ymin | number |  |  |
| xmax | number |  |  |
| ymax | number |  |  |
Allowed version: ENUM(2.0)

Allowed language: ENUM(en, fr, es)


*****

## ui

#### Type: object

__A set of service endpoints used by the viewer__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| theme | string | UI theme of the viewer |  |
| logoUrl | string | An optional image to be used in the place of the default viewer logo |  |
| [navBar](#navbar) | object |  |  |
| [sideMenu](#sidemenu) | object | Specifies which options are available in the left side menu. |  |
| restrictNavigation | boolean | Will restrict the user from panning beyond the maximum extent. |  |
| about | undefined | About properties from configuration file or Markdown folder |  |
| [help](#help) | object | Help properties |  |
| [legend](#legend) | object |  |  |
| [filterIsOpen](#filterisopen) | object | Specifies whether the filter panel is opened by default on initial loading of the map for small, medium, and large viewports |  |
| [widgetsWidget](#widgetswidget) | object | FIXME |  |
Allowed theme: ENUM(default)


*****

## navBar

#### Type: object

__add description to json file__

Required: zoom

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| zoom | string |  |  |
| extra | array |  |  |
Allowed zoom: ENUM(all, buttons, slider)

Allowed extra: ENUM(geoLocator, marquee, home, history, basemap, help, fullscreen)


*****

## extra:undefined

#### Type: string

__add description to json file__

Allowed: ENUM(geoLocator, marquee, home, history, basemap, help, fullscreen)


*****

## sideMenu

#### Type: object

__Specifies which options are available in the left side menu.__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| [logo](#logo) | boolean | Indicates if the logo should be shown in the left side menu. |  |
| items | array |  |  |

*****

## items:undefined

#### Type: array

__add description to json file__

Allowed: ENUM(layers, basemap, about, fullscreen, export, share, touch, help, language)


*****

## help

#### Type: object

__Help properties__

Required: folderName

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| folderName | string | Help folder name who contain the help description and images |  |

*****

## legend

#### Type: object

__This is the initial configuration for an export component.__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| reorderable | boolean | Specifies if the items in the legend can be reordered; structured legend ignores this property. |  |
| allowImport | boolean | Specifies if the user-added layers are allowed. |  |
| [isOpen](#isopen) | object | Specifies whether the legend is opened by default on initial loading of the map for small, medium, and large viewports |  |
| isSelected | boolean | Indicates if the component is selected and included in the export graphic. |  |
| isSelectable | boolean | Indicates if the component can be included or excluded from the export graphic by the user. |  |
| value | string | Value to be passed to the generation function of this export component. |  |

*****

## isOpen

#### Type: object

__Specifies whether the legend is opened by default on initial loading of the map for small, medium, and large viewports__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| large | boolean | Whether the legend is opened by default on initial loading of the map for large viewports |  |
| medium | boolean | Whether the legend is opened by default on initial loading of the map for medium viewports |  |
| small | boolean | Whether the legend is opened by default on initial loading of the map for small viewports |  |

*****

## filterIsOpen

#### Type: object

__Specifies whether the filter panel is opened by default on initial loading of the map for small, medium, and large viewports__

Required: id

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| id | string | The id of the layer for referencing within the viewer |  |
| large | boolean | Whether the filter panel is opened by default on initial loading of the map for large viewports |  |
| medium | boolean | Whether the filter panel is opened by default on initial loading of the map for medium viewports |  |
| small | boolean | Whether the filter panel is opened by default on initial loading of the map for small viewports |  |

*****

## widgetsWidget

#### Type: object

__FIXME__


*****

## services

#### Type: object

__A set of service endpoints used by the viewer__

Required: serviceUrls

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| proxyUrl | string | An optional proxy to be used for dealing with same-origin issues.  URL must either be a relative path on the same server or an absolute path on a server which sets CORS headers. |  |
| exportMapUrl | string | An ESRI service endpoint for generating map images.  Should point directly to an endpoint that can be consumed by ESRI PrintTask. |  |
| geometryUrl | string | A URL to an ESRI ArcGIS geometry service REST endpoint. |  |
| googleAPIKey | string | Google API key to enable geo location and share link shortening. |  |
| [geolocation](#geolocation) | object | FIXME |  |
| [coordInfo](#coordinfo) | object | FIXME |  |
| [print](#print) | object | FIXME |  |
| [search](#search) | object | Search properties including ability to disable certain types of searches (NTS, FSA, and/or LAT/LNG) and to set service endpoint urls |  |
| [export](#export) | object | Export properties |  |

*****

## geolocation

#### Type: object

__FIXME__


*****

## coordInfo

#### Type: object

__FIXME__


*****

## print

#### Type: object

__FIXME__


*****

## search

#### Type: object

__Search properties including ability to disable certain types of searches (NTS, FSA, and/or LAT/LNG) and to set service endpoint urls__

Required: serviceUrls

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| disabledSearches | array | Disable specific types of searches including NTS, FSA, or LAT/LNG |  |
| [serviceUrls](#serviceurls) | object | Service endpoint urls |  |
Allowed disabledSearches: ENUM(NTS, FSA, LAT/LNG)


*****

## disabledSearches:undefined

#### Type: string

__add description to json file__

Allowed: ENUM(NTS, FSA, LAT/LNG)


*****

## serviceUrls

#### Type: object

__Service endpoint urls__

Required: geoNames, geoLocation, geoSuggest, provinces, types

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| geoNames | string | Endpoint url for geoNames service |  |
| geoLocation | string | Endpoint url for geoLocation service |  |
| geoSuggest | string | Endpoint url for geoSuggest service |  |
| provinces | string | Endpoint url for provinces service |  |
| types | string | Endpoint url for types service |  |

*****

## export

#### Type: object

__Export properties__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| [title](#title) | object | This is the initial configuration for an export component. |  |
| [map](#map) | object | This is the initial configuration for an export component. |  |
| [mapElements](#mapelements) | object | This is the initial configuration for an export component. |  |
| [legend](#legend) | object | This is the initial configuration for an export component. |  |
| [footnote](#footnote) | object | This is the initial configuration for an export component. |  |
| [timestamp](#timestamp) | object | This is the initial configuration for an export component. |  |

*****

## title

#### Type: object

__This is the initial configuration for an export component.__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| isSelected | boolean | Indicates if the component is selected and included in the export graphic. |  |
| isSelectable | boolean | Indicates if the component can be included or excluded from the export graphic by the user. |  |
| value | string | Value to be passed to the generation function of this export component. |  |

*****

## map

#### Type: object

__This is the initial configuration for an export component.Core map properties (extent sets, levels of detail)__

Required: tileSchemas, baseMaps

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| isSelected | boolean | Indicates if the component is selected and included in the export graphic. |  |
| isSelectable | boolean | Indicates if the component can be included or excluded from the export graphic by the user. |  |
| value | string | Value to be passed to the generation function of this export component. |  |
| extentSets | array | The default, full and maximum extents of the map | Ceci est un exemple |
| lodSets | array | The levels of detail (zoom scales) available for the map |  |
| tileSchemas | array | A unique combination of an LoD and an extent set (each basemap must fit into a tile schema) |  |
| [components](#components) | object |  |  |
| initialBasemapId | string | Initial basemap to load. If not supplied viewer will select any basemap. |  |
| baseMaps | array | A list of basemaps to be made available via the basemap selector. |  |
| layers | array |  |  |
| [legend](#legend) | undefined | A structured or automatically generated legend |  |

*****

## mapElements

#### Type: object

__This is the initial configuration for an export component.__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| isSelected | boolean | Indicates if the component is selected and included in the export graphic. |  |
| isSelectable | boolean | Indicates if the component can be included or excluded from the export graphic by the user. |  |
| value | string | Value to be passed to the generation function of this export component. |  |

*****

## footnote

#### Type: object

__This is the initial configuration for an export component.__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| isSelected | boolean | Indicates if the component is selected and included in the export graphic. |  |
| isSelectable | boolean | Indicates if the component can be included or excluded from the export graphic by the user. |  |
| value | string | Value to be passed to the generation function of this export component. |  |

*****

## timestamp

#### Type: object

__This is the initial configuration for an export component.__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| isSelected | boolean | Indicates if the component is selected and included in the export graphic. |  |
| isSelectable | boolean | Indicates if the component can be included or excluded from the export graphic by the user. |  |
| value | string | Value to be passed to the generation function of this export component. |  |

*****

## extentSets:undefined

#### Type: object

__add description to json file__

Required: id, default, spatialReference

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| id | string |  |  |
| [spatialReference](#spatialreference) | object |  |  |
| [default](#default) | object |  |  |
| [full](#full) | object |  |  |
| [maximum](#maximum) | object |  |  |

*****

## spatialReference

#### Type: object

__add description to json file__

Required any of: wkid, vcsWkid, latestWkid, latestVcsWkid, wkt, wkid, vcsWkid, latestWkid, latestVcsWkid, wkt

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| wkid | number |  |  |
| vcsWkid | number |  |  |
| latestWkid | number |  |  |
| latestVcsWkid | number |  |  |
| wkt | string |  |  |

*****

## full

#### Type: object

__add description to json file__

Required: xmin, ymin, xmax, ymax

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| xmin | number |  |  |
| ymin | number |  |  |
| xmax | number |  |  |
| ymax | number |  |  |

*****

## maximum

#### Type: object

__add description to json file__

Required: xmin, ymin, xmax, ymax

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| xmin | number |  |  |
| ymin | number |  |  |
| xmax | number |  |  |
| ymax | number |  |  |

*****

## lodSets:undefined

#### Type: object

__add description to json file__

Required: id, lods

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| id | string |  |  |
| lods | array | Level of details for a specific tile schema |  |

*****

## lods:undefined

#### Type: object

__add description to json file__

Required: level, resolution, scale

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| level | number |  |  |
| resolution | number |  |  |
| scale | number |  |  |

*****

## tileSchemas:undefined

#### Type: object

__add description to json file__

Required: extentSetId, lodSetId, id, name

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| id | string | A unique id identifying a tile schema (combination of an extent set and a zoom scale) |  |
| name | string | The name to display in the basemap selector for the set of basemaps referencing this schema |  |
| extentSetId | string | The extent set to be used for this basemap (should reference map.extentSets.id) |  |
| lodSetId | string | Optional.  The level of details set to be used for this basemap (should reference map.lod.id) |  |

*****

## components

#### Type: object

__add description to json file__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| [geoSearch](#geosearch) | object |  |  |
| [mouseInfo](#mouseinfo) | object |  |  |
| [northArrow](#northarrow) | object |  |  |
| [overviewMap](#overviewmap) | object |  |  |
| [scaleBar](#scalebar) | object |  |  |
| [basemap](#basemap) | object |  |  |

*****

## geoSearch

#### Type: object

__add description to json file__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| showGraphic | boolean |  |  |
| showInfo | boolean |  |  |

*****

## mouseInfo

#### Type: object

__add description to json file__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| [spatialReference](#spatialreference) | object |  |  |

*****

## northArrow

#### Type: object

__add description to json file__


*****

## overviewMap

#### Type: object

__add description to json file__


*****

## scaleBar

#### Type: object

__add description to json file__


*****

## basemap

#### Type: object

__add description to json file__


*****

## baseMaps:undefined

#### Type: object

__add description to json file__

Required: id, name, description, layers, altText, thumbnailUrl, tileSchemaId

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| id | string | A unique identifier for the basemap |  |
| name | string | Name of the basemap used for labeling |  |
| description | string | Description of the basemap. Will be visible when basemap selector is expanded.Description of the basemap. Will be visible when basemap selector is expanded. |  |
| typeSummary | string | Optional base map type. This is descriptive only, and will be shown in the basemap selector. |  |
| altText | string | Alt text for the basemap thumbnail image.Alt text for the basemap thumbnail image. |  |
| thumbnailUrl | string | Path to image file to display in the basemap selector. |  |
| tileSchemaId | string | The tile schema for this basemap (should reference map.tileSchemas.id) |  |
| layers | array | A set of URLs which should be composited to form a basemap entry |  |
| [attribution](#attribution) | object |  |  |
| [zoomLevels](#zoomlevels) | object |  |  |

*****

## layers:undefined

#### Type: stringundefined

__add description to json file__


*****

## attribution

#### Type: object

__add description to json file__

Required: text, logo

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| [text](#text) | object |  |  |
| [logo](#logo) | object |  |  |

*****

## text

#### Type: object

__add description to json file__

Required: enabled

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| enabled | boolean |  |  |
| value | string | Optional. Contains the attribution value. If empty, it will use copyright text from the server. |  |

*****

## logo

#### Type: object

__add description to json file__

Required: enabled

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| enabled | boolean |  |  |
| value | string | URL for the image. |  |
| link | string | URL to go to when clicked. |  |

*****

## zoomLevels

#### Type: object

__add description to json file__

| Name    | Type    | Description | Example |
| ------- | ------- | ----------- | ------- |
| min | number |  |  |
| max | number |  |  |

*****

This is a work in progress.

Documentation generated by [jsonschema-md](https://github.com/joxoo/jsonschema-md#jsonschema-md) and [@ChrisLatRNCan](https://github.com/ChrisLatRNCan) :open_hands:.

