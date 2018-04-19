# **The Federal Geospatial Platform Viewer (FGPV) schema V. 2.3**

The schema.json file can be found [here](https://github.com/fgpv-vpgf/fgpv-vpgf/blob/develop/schema.json)

# **Services**

A set of service endpoints used by the viewer.
```js
"services": {
    "proxyUrl": ...,
    "exportMapUrl": ...,
    "geometryUrl": ...,
    "googleAPIKey": ...,
    "search": {
        "disabledSearches": [...],
        "serviceUrls": {
            "geoNames": ...,
            "geoLocation": ...,
            "geoSuggest": ...,
            "provinces": ...,
            "types": ...,
        }
    },
    "export": {
        "title": {
            "isSelected": ...,
            "isSelectable": ...,
            "value": ...
        },
        "map": {
            "isSelected": ...,
            "isSelectable": ...
        },
        "mapElements": {
            "isSelected": ...,
            "isSelectable": ...
        },
        "legend": {
            "isSelected": ...,
            "isSelectable": ...
        },
        "footnote": {
            "isSelected": ...,
            "isSelectable": ...,
            "value": ...
        },
        "timestamp": {
            "isSelected": ...,
            "isSelectable": ...
        }
    }
}
```

>## **services**

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| **services** | *object* | A set of service endpoints used by the viewer. ||| Services | - | - |

>### proxyUrl

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : proxyUrl**_](#services--proxyurl) | *string* | An optional proxy to be used for dealing with same-origin issues. URL must either be a relative path on the same server or an absolute path on a server which sets CORS headers. | `""` | `"http://.../ProxyEndPoint"` | Services/Service End Points | Yes | - |

>### exportMapUrl

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : exportMapUrl**_](#services--exportmapurl) | *string* | An ESRI service endpoint for generating map images.  Should point directly to an endpoint that can be consumed by ESRI PrintTask. NOTE: The PrintTask service has to be asynchronous. | `""` | `"http://.../ExportMapEndPoint"` | Services/Service End Points | Yes | - |

>### geometryUrl

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : geometryUrl**_](#services--geometryurl) | *string* | A URL to an ESRI ArcGIS geometry service REST endpoint. | `""` | `"http://.../GeometryEndPoint"` | Services/Service End Points | Yes | - |

>### googleAPIKey

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : googleAPIKey**_](#services--googleapikey) | *string* | Google API key to enable geo location. | `""` | `"AIzaSyBT6w4TvRdWFhFk35tc"` | Services/Service End Points | Yes | - |

>### search

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : search**_](#services--search) | *object* | Search properties including ability to disable certain types of searches (NTS, FSA, and/or LAT/LNG) and to set service endpoint urls ||| Services/Geo Search | - | - |
| **search : disabledSearches** | *array* | Enable specific types of searches including: National Topographic System, Postal Code/Foward Sorting Area or Latitude/Longitude (e.g. 58.12;-100.67) | `[]` | `["NTS","LAT/LNG"]` | Services/Geo Search | - | - |

>### search : serviceUrls

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [**search : serviceUrls**](#services--search--serviceurls) | *object* | Service endpoint urls ||| Services/Geo Search | Yes | - |
| **serviceUrls : geoLocation** | *string* | Endpoint url for geoLocation service | `""` | `"https://.../en/locate?q="` | Services/Geo Search | Yes | - |
| **serviceUrls : geoNames** | *string* | Endpoint url for geoNames service | `""` | `"https://.../en/geonames.json"` | Services/Geo Search | Yes | - |
| **serviceUrls : geoSuggest** | *string* | Endpoint url for geoSuggest service | `""` | `"https://.../en/suggest?q="` | Services/Geo Search | Yes | - |
| **serviceUrls : provinces** | *string* | Endpoint url for provinces service | `""` | `"https://.../en/codes/province.json"` | Services/Geo Search | Yes | - |
| **serviceUrls : types** | *string* | Endpoint url for types service | `""` | `"https://.../en/codes/concise.json"` | Services/Geo Search | Yes | - |

>### export

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**services : export**_](#services--export) | *object* | Export properties. ||| Services/Export Map | - | - |

>### export : title

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : title**_](#services--export--title) | *object* | Export title's properties. ||| Services/Export Map | - | - |
| **title : isSelectable** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **title : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **title : value** | *string* | Value to appear by default | `""` | `"My map title"` | Services/Export Map | - | - |

>### export : map

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : map**_](#services--export--map) | *object* | Map component. ||| Services/Export Map | Yes | - |
| **map : isSelectable** | *boolean* |  | `true` | `true` | Services/Export Map | Yes | - |
| **map : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | Yes | - |

>### export : mapElements

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : mapElements**_](#services--export--mapelements) | *object* | North arrow and scalebar component. ||| Services/Export Map | - | - |
| **mapElements : isSelectable** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **mapElements : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |

>### export : legend

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : legend**_](#services--export--legend) | *object* | Legend component. ||| Services/Export Map | Yes | - |
| **legend : isSelectable** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **legend : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |

>### export : footnote

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : footnote**_](#services--export--footnote) | *object* | Foot notice to add to exported map. ||| Services/Export Map | Yes | - |
| **footnote : isSelectable** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **footnote : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **footnote : value** | *string* | Footnote value to appear by default | `""` | `"This is a foot notice"` | Services/Export Map | - | - |

>### export : timestamp

| Name | Type | Description | Default value | Example | Author section | Advance | Required |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| [_**export : timestamp**_](#services--export--timestamp) | *object* | Timestamp component. ||| Services/Export Map | - | - |
| **timestamp : isSelectable**| *boolean* |  | `true` | `true` | Services/Export Map | - | - |
| **timestamp : isSelected** | *boolean* |  | `true` | `true` | Services/Export Map | - | - |


[back to Services top](#services)

## **Version**

The schema version used to validate the configuration file.  The schema should enumerate the list of versions accepted by this version of the viewer.

```JSON
"version": "2.2"
```

## **Language**

ISO 639-1 code indicating the language of strings in the schema file.

ISO 639-1 code | Language | Default
----|----|----
"en"| English | Yes
"fr"| French |

```JSON
"language": "en"
```

## **Appendix**

>## **Services : proxyUrl**

You can find more information about **proxy services** [here](https://developers.arcgis.com/documentation/core-concepts/security-and-authentication/working-with-proxies/).

```js
    "services"{
        ...,
        "proxyUrl": "http://.../ProxyEndPoint",
        ...
    }
```


[back to proxyUrl](#proxyurl)

>## **Services : exportMapUrl**

You can find more information about **exporting map to image services** [here](https://developers.arcgis.com/rest/services-reference/export-web-map-task.htm).


```js
    "services"{
        ...,
        "exportMapUrl": "http://.../ExportMapEndPoint",
        ...
    }
```

This service is used when you push the **DOWNLOAD** button of the [export](#services--export) dialog window.

![download](./images/services-export-download.PNG)

[back to exportMapUrl](#exportmapurl)

>## **Services : geometryUrl**

You can find more information about the **geometry services** [here](https://developers.arcgis.com/rest/services-reference/geometry-service.htm).

```js
    "services"{
        ...,
        "geometryUrl": "http://.../GeometryEndPoint",
        ...
    }
```

[back to geometryUrl](#geometryurl)


>## **Services : googleAPIKey**

You can find more information about the **google API Key service** [here](https://developers.google.com/maps/documentation/embed/get-api-key).

```js
    "services"{
        ...,
        "googleAPIKey": "AIzaSyBT6w4TvRdWFhFk35tc",
        ...
    }
```

[back to googleAPIKey](#googleapikey)


>## **Services : search**

```js
    "services"{
        ...,
        "search": {
            "disabledSearches": [...],
            "serviceUrls": {...}
        }
        ...
    }
```
Searches can be done through the search bar.

![search](./images/services-search.PNG)

[back to search](#search)

>## Services : search : disabledSearches

**Be cautious, the types of search identified in the array will be enabled in the viewer.**

```js
        "search": {
            "disabledSearches": ["NTS","LAT/LNG"],
            ...
        }
```

[back to search](#search)

>## Services : search : serviceUrls

Default search services are provided by Natural Resources Canada and cover Canadian territories. You can find more information about thoses services here:

[GeoLocation API](https://www.nrcan.gc.ca/earth-sciences/geography/topographic-information/free-data-geogratis/geogratis-web-services/17216#g3): **"geoLocation"** and **"geoSuggets"**

[GeoNames API](https://www.nrcan.gc.ca/earth-sciences/geography/place-names/tools-applications/9249): **"geoNames"**, **"provinces"** and **"types"**

```js
    "search": {
        "serviceUrls":{
            "geoNames":"https://geogratis.gc.ca/services/geoname/en/geonames.json",
            "geoLocation":"https://geogratis.gc.ca/services/geolocation/en/locate?q=",
            "geoSuggest":"https://geogratis.gc.ca/services/geolocation/en/suggest?q=",
            "provinces":"https://geogratis.gc.ca/services/geoname/en/codes/province.json",
            "types":"https://geogratis.gc.ca/services/geoname/en/codes/concise.json"
        },
        ...
    }
```

[back to serviceUrls](#search--serviceurls)


>## **Services : export**

```js
    "services"{
        ...,
        "export": {
            "title": {...},
            "map": {...},
            "mapElements": {...},
            "legend": {...},
            "footnote": {...},
            "timestamp": {...}
        },
        ...
    }
```

Accessing export dialog window

![Access](./images/services-export-access.gif)

Accessing the export settings can be done through the settings button ![Settings-buttons](./images/services-export-settings-button.PNG). Each element of the settings panel can be selected or not by setting the attribute **"isSelected"** and show or hide in the panel with the use of **"isSelectable"**.

![Settings](./images/services-export-settings.PNG)

[back to export](#export)

>## Services : export : title

```js
    "export": {
      ...,
      "title": {
        "isSelectable": true,
        "isSelected": true,
        "value": "Title"
      },
      ...
    }
```
![title](./images/services-export-title.PNG)

[back to title](#export--title)

>## Services : export : map

```js
    "export": {
      ...,
      "map": {
        "isSelectable": true,
        "isSelected": true
      },
      ...
    }
```
![map](./images/services-export-map.PNG)

[back to map](#export--map)

>## Services : export : mapElements

```js
    "export": {
      ...,
      "mapElements": {
        "isSelectable": true,
        "isSelected": true
      },
      ...
    }
```
![mapElements](./images/services-export-mapElements.PNG)

[back to mapElements](#export--mapelements)

>## Services : export : legend

```js
    "export": {
      ...,
      "legend": {
        "isSelectable": true,
        "isSelected": true
      },
      ...
    }
```
![legend](./images/services-export-legend.PNG)

[back to legend](#export--legend)

>## Services : export : footnote

```js
    "export": {
      ...,
      "footnote": {
        "isSelectable": true,
        "isSelected": true
      },
      ...
    }
```
![footnote](./images/services-export-footnote.PNG)

[back to footnote](#export--footnote)

>## Services : export : timestamp

```js
    "export": {
      ...,
      "timestamp": {
        "isSelectable": true,
        "isSelected": false
      },
      ...
    }
```
![timestamp](./images/services-export-timestamp.PNG)

[back to timestamp](#export--timestamp)